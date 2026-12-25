# Paiement et remboursement

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Pour un repas payé par carte, la somme est réservée à la commande, puis débitée quand la commande est terminée (remise faite, ou retrait pour l'emporter). En cas d'annulation, rien n'est débité, sauf pour un client non présenté (à emporter). Exception : avec Mercado Pago et Pawapay (Ghana), le client est en pratique débité dès la commande (src/Service/MercadopagoManager.php, src/Controller/PawapayController.php).
Un remboursement se fait depuis un incident, par un régulateur ou un administrateur, sur un paiement déjà débité. Certains moyens de paiement et certaines commandes ne se remboursent pas dans le logiciel (voir « Rembourser »).

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Client | Payer par carte, titres-restaurant (Edenred, Conecs, Swile, Restoflash), carte cadeau (à saisir sur le site : l'application n'a pas de champ pour cela) ou espèces, selon ce qui est proposé. Avec Paygreen, l'application peut aussi proposer Apple Pay et Google Pay (voir « Répartition »). Une carte cadeau et un titre-restaurant ne peuvent pas être utilisés ensemble. Ajouter un pourboire (src/Entity/Sylius/Order.php, src/Sylius/Payment/MealVoucherPaymentMethods.php, src/Sylius/OrderProcessing/OrderPaymentProcessor.php, src/Form/Checkout/CheckoutPaymentType.php, src/Action/Order/PaymentMethods.php ; coopcycle-app : src/navigation/checkout/Summary.tsx). |
| Restaurateur | Aucune action de remboursement. Il voit les commandes remboursées dans ses statistiques (src/Controller/Utils/RestaurantTrait.php). |
| Régulateur, administrateur | Depuis un incident : rembourser un paiement, en tout ou en partie, en indiquant la partie responsable, ou créer un avoir pour un client (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx). Consulter les paiements et remboursements d'une commande (src/Entity/Sylius/Payment.php, src/Entity/Sylius/Order.php). |

## Comment ça marche

1. **Réservation.** À la validation, chaque moyen de paiement est autorisé dans cet ordre : carte cadeau, puis carte bancaire, puis titres-restaurant. Le paiement en espèces n'est pas traité en ligne. Avec Stripe, Paygreen et Pawapay, la somme est en général déjà réservée ou débitée juste avant cette étape. Exception : avec Stripe, si la banque demande au client de confirmer le paiement (3D Secure), la somme n'est réservée que pendant cette étape (src/MessageHandler/Order/Command/CheckoutHandler.php, src/Service/StripeManager.php, src/Payment/Gateway/Stripe.php, src/Action/Order/Pay.php, src/Controller/PaygreenController.php, src/Controller/PawapayController.php).
2. **Échec du paiement.** Si l'un des moyens échoue, ceux déjà réservés sont libérés : carte cadeau recréditée, réservation carte annulée avec Stripe seulement. Avec Mercado Pago, le logiciel n'annule pas le paiement par carte. **Non vérifié :** d'après le code, si le paiement échoue une deuxième fois, la carte cadeau peut ne pas être recréditée. Vérifiez son solde ; si besoin, un administrateur peut émettre une nouvelle carte cadeau (src/Service/GiftCard/GiftCardManager.php, src/Entity/GiftCard/GiftCardTransactionRepository.php, src/Controller/Admin/GiftCardController.php). Si le refus vient de l'absence de créneau, la carte cadeau et Edenred n'ont pas encore été débités : il n'y a rien à leur rendre. Mais une somme déjà réservée ou débitée par Stripe, Paygreen ou Pawapay n'est pas libérée par le logiciel (voir la page Dispatch et créneaux) (src/MessageHandler/Order/Command/CheckoutHandler.php). Le client peut réessayer. Le créneau « dès que possible » retenu est rendu (src/MessageHandler/Order/Command/CheckoutHandler.php).
3. **Commande gratuite.** Si le total est nul, la commande est validée sans paiement (src/MessageHandler/Order/Command/CheckoutHandler.php).
4. **Débit.** La réservation carte (et les autres paiements en ligne réservés) est débitée quand la commande passe à « terminée ». Pour une livraison, cela arrive quand le coursier termine la remise. Pour un repas, le paiement en espèces est alors marqué comme payé. Pour une livraison de store, il reste au statut « Nouveau », sauf si un administrateur termine lui-même la commande depuis sa page : il passe alors à « Terminé », même sans argent reçu. Pour une livraison demandée par un formulaire public et payée en espèces, il passe à « Terminé » dès que la remise est faite (src/Controller/EmbedController.php, src/Form/Checkout/CheckoutPaymentType.php). Exception : avec Mercado Pago ou Pawapay, le client est en pratique débité dès la commande (voir plus bas) (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Task/PickOrDrop.php).
5. **Répartition.** Le restaurant reçoit le total moins les frais de plateforme (voir la page Tarification et frais). **Pour un paiement tout en espèces, le logiciel ne déplace aucun argent** : la part du restaurant et les frais se règlent à la main. **Carte cadeau complétée en espèces :** si le restaurant a un compte Stripe relié, le logiciel lui transfère toute sa part, même celle payée en espèces. La coopérative avance donc cet argent, depuis son solde Stripe. Si ce solde est insuffisant, Stripe peut refuser le transfert, en tout ou en partie. Le logiciel ne réessaie pas et aucun écran ne le signale : réglez alors le reste à la main. Pour une commande à emporter, si le restaurant a encaissé lui-même les espèces et reçu tout le transfert, il touche deux fois cette part : récupérez-la auprès de lui. Si la commande est annulée avec le motif « client non présenté », le transfert complet part quand même, alors que personne n'a reçu les espèces (src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardSettlement.php, src/MessageHandler/Order/CapturePayment.php). Dans les autres cas, le circuit dépend du prestataire. Le choix, dans le contrat, de qui paie les frais de paiement en ligne ne compte qu'avec Stripe :
   - **Stripe, le restaurant paie les frais** de paiement en ligne (réglage par défaut) : le paiement arrive sur le compte du restaurant et la coopérative prélève ses frais de plateforme au passage. Les frais de paiement réduisent donc aussi la part du restaurant. Exception : pour une commande multi-restaurants ou payée en partie par carte cadeau, le paiement arrive toujours sur le compte de la coopérative (voir « Commandes multi-restaurants et cartes cadeaux ») (src/Service/StripeManager.php) ;
   - **Stripe, la coopérative paie les frais** : le paiement arrive sur le compte de la coopérative, qui transfère au restaurant le total moins les frais de plateforme (src/Service/StripeManager.php) ;
   - **Stripe, restaurant sans compte relié** : le paiement reste sur le compte de la coopérative (src/Service/StripeManager.php) ;
   - **Mercado Pago** : le paiement devrait aller au compte relié du restaurant, avec les frais de plateforme prélevés au passage. Mais d'après le code, le logiciel le crée avec la clé de la coopérative, même si le restaurant a un compte relié : l'argent arriverait donc sur le compte de la coopérative. **Non vérifié car nécessitant un test :** regardez dans Mercado Pago quel compte a reçu l'argent. Si c'est celui de la coopérative, reversez sa part au restaurant à la main (src/Service/MercadopagoManager.php). Dans l'application, l'écran de paiement Mercado Pago est désactivé : ce paiement ne passe que par le site. **Attention :** l'application propose quand même « carte ». D'après le code, elle affiche alors un formulaire Stripe et le paiement ne peut pas aboutir : dites au client de payer sur le site (src/Service/MercadopagoManager.php, src/Action/Order/PaymentMethods.php, src/Action/Order/Pay.php ; coopcycle-app : src/navigation/checkout/Payment.tsx, src/navigation/checkout/components/CreditCard.tsx) ;
   - **Pawapay** : le logiciel ne reverse rien au restaurant, sa part se règle à la main (src/Service/PawapayManager.php ; recherche faite dans src/). Ce paiement ne passe que par le site. **Attention :** l'application propose quand même « carte ». D'après le code, elle affiche alors un formulaire Stripe et le paiement ne peut pas aboutir : dites au client de payer sur le site (src/Action/Order/PaymentMethods.php, src/Api/Dto/ConfigurePaymentOutput.php, src/Action/Order/Pay.php ; coopcycle-app : src/navigation/checkout/Payment.tsx, src/navigation/checkout/components/CreditCard.tsx) ;
   - **Paygreen** : le paiement va à la boutique du restaurant. Les frais de plateforme ne sont prélevés au passage que si le client a choisi la carte, Apple Pay ou Google Pay dans le logiciel (src/Service/PaygreenManager.php). **Attention :** s'il choisit Conecs, Swile ou Restoflash, puis paie tout par carte, Apple Pay ou Google Pay sur la page de Paygreen, d'après le code aucun frais n'est prélevé, et la page « Facturation » considère la commande comme réglée. Réclamez alors ces frais au restaurant (src/Service/PaygreenManager.php, src/Api/State/InvoiceLineItemAmountCalculator.php). Si Stripe est aussi configuré, et que le restaurant a un compte Stripe relié ou que l'installation ne l'exige pas, la carte passe par Stripe. Passent alors par Paygreen : Conecs, Swile et Restoflash, ainsi qu'Apple Pay et Google Pay. L'application propose ces deux derniers si la boutique Paygreen du restaurant les a activés ; le site ne les met pas dans sa liste. Pour Conecs, Swile et Restoflash, le client est envoyé sur la page de paiement de Paygreen. Elle montre tous les moyens actifs de la boutique : il peut donc y trouver aussi la carte, Apple Pay ou Google Pay, même depuis le site (js/app/components/Payment/index.js, src/Service/PaygreenManager.php, [doc Paygreen](https://developers.paygreen.fr/docs/payment-payment-orders-create)). **Non vérifié :** pour Apple Pay ou Google Pay choisis dans l'application, le logiciel demande à Paygreen une page limitée à la carte bancaire. Ces deux moyens pourraient donc ne pas s'y afficher (src/Service/PaygreenManager.php). Une fois le paiement fait, le logiciel enregistre le moyen indiqué par Paygreen : carte, titre-restaurant, Apple Pay ou Google Pay. Pour le débit, l'annulation et le remboursement, Apple Pay et Google Pay suivent les mêmes règles qu'une carte passée par Paygreen (src/Service/PaygreenManager.php, src/Payment/Gateway/Paygreen.php, src/Controller/PaygreenController.php). Edenred a son propre circuit (src/Payment/GatewayResolver.php, src/Action/Order/PaymentMethods.php, src/Payment/Gateway.php ; coopcycle-app : src/navigation/checkout/Payment.tsx). Dans les statistiques d'un restaurant, le logiciel considère que la coopérative paie toujours les frais bancaires de Paygreen. Dans l'export de toutes les commandes, il les retire quand même du « Revenu net » (src/Entity/Sylius/OrderView.php, src/MessageHandler/ExportOrdersHandler.php) ;
   - **commande payée avec un titre-restaurant** : aucun frais de plateforme n'est prélevé, ni sur le titre, ni sur le complément par carte (voir « Titres-restaurant »). **Non vérifié car nécessitant un test :** si le client complète Edenred par une carte qui passe par Paygreen, d'après le code, le paiement ne peut pas aboutir. S'il avait d'abord choisi « carte », sa carte peut même rester réservée du total, sans que la commande soit passée. Proposez-lui un autre moyen de paiement et vérifiez dans Paygreen (src/Sylius/OrderProcessing/OrderPaymentProcessor.php, src/Payment/Gateway/Paygreen.php, src/MessageHandler/Order/Command/CheckoutHandler.php, src/Edenred/Client.php).
6. **Reçu.** Quand la commande est terminée, le client reçoit un reçu par e-mail s'il est connu du logiciel (src/MessageHandler/Order/SendEmail.php).

**Restaurant sans compte de paiement relié : le logiciel ne lui reverse pas sa part, cela se règle en dehors.** Par défaut, un restaurant sans compte Stripe relié ne peut pas être activé. Si Paygreen est activé sur l'installation, une boutique Paygreen enregistrée sur la fiche du restaurant suffit. Ce cas concerne donc surtout les installations qui n'exigent pas de compte Stripe ou qui ont activé les espèces pour tous, et Mercado Pago, qui n'exige pas de compte relié par défaut (src/Validator/Constraints/IsActivableRestaurantValidator.php, .env.dist). L'argent reste alors sur le compte de la coopérative, et rien ne le signale sur la commande (src/Service/StripeManager.php, src/Service/MercadopagoManager.php, templates/order/item.html.twig). La colonne « Revenu net » de l'export des commandes aide à calculer la somme due. Attention : elle retire les frais de paiement même quand c'est la coopérative qui les paie (sauf, dans les statistiques d'un restaurant, avec Paygreen ou pour une commande multi-restaurants). Dans ce cas, elle affiche moins que la somme due. Elle retire aussi les remboursements, même ceux à la charge de la coopérative (sauf, dans les statistiques d'un restaurant, pour une commande multi-restaurants) (src/Utils/RestaurantStats.php, src/Entity/Sylius/OrderView.php). Exception au paiement en dehors du logiciel : pour une commande terminée payée avec une carte cadeau, le transfert au restaurant est retenté chaque heure, sans limite de temps. Il part donc une fois le compte Stripe relié, même si vous avez déjà payé le restaurant à la main : il serait alors payé deux fois. Il n'est pas retenté pour une commande annulée avec le motif « client non présenté » : réglez alors le restaurant à la main. Un transfert refusé par Stripe, lui, n'est en général pas retenté. Il peut aussi être refusé en partie seulement. Le lendemain, vérifiez dans Stripe la somme réellement transférée, puis réglez le reste à la main (src/Service/GiftCard/GiftCardSettlement.php, src/Scheduler/BaseProvider.php, src/Command/SettlePendingGiftCardOrdersCommand.php). Recherche faite dans src/ et la doc officielle.

## Règles et cas particuliers

**Débit**
- Si le débit échoue au moment où la commande est terminée, l'erreur est seulement notée dans les journaux. Aucune nouvelle tentative n'est prévue. La commande peut donc être terminée, et le paiement affiché « Terminé », sans que le client ait été débité (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php).
- Avec Stripe, le logiciel demande à débiter le montant du paiement enregistré, et seulement s'il reste un montant réservé sur la carte (src/Service/StripeManager.php).
- Annulation avec le motif « client non présenté » (à emporter seulement) : la carte, Conecs, Swile et Restoflash sont débités au moment de l'annulation, et la carte cadeau n'est pas recréditée. En espèces, rien n'est encaissé, même si le paiement s'affiche « Terminé » (src/MessageHandler/Order/UpdateState.php). Seule la part Edenred est annulée, comme pour les autres annulations. Voir la page Commandes et annulation (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CancelEdenredTransaction.php).
- Toute autre annulation : aucun débit, sauf si le client a déjà été débité, à la commande (Mercado Pago, Pawapay) ou par un lien de paiement : l'annulation ne lui rend pas l'argent. La carte cadeau est recréditée (exception possible avec Paygreen : voir « Commandes multi-restaurants et cartes cadeaux ») et la part Edenred annulée (src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CancelEdenredTransaction.php). **Non vérifié :** d'après le code, si un premier essai de paiement a échoué après la réservation de la carte cadeau, une annulation ou un refus peut ne pas la recréditer. Vérifiez son solde (src/Service/GiftCard/GiftCardManager.php, src/Entity/GiftCard/GiftCardTransactionRepository.php).

- Après une annulation, le logiciel ne libère pas lui-même la somme réservée sur la carte (src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Order/Command/CheckoutHandler.php). Avec Stripe, elle est rendue automatiquement 7 jours après la commande ([doc officielle, Planning](https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/#-planning)). Avec un autre prestataire, la durée dépend de lui ou de la banque.

**Mercado Pago**
- Si la carte n'accepte pas le débit différé, le client est **débité immédiatement**, à la commande. Annuler ne suffit alors plus à éviter le débit : il faut rendre l'argent (src/Service/MercadopagoManager.php).
- Le remboursement Mercado Pago **n'existe pas dans le logiciel** : la demande échoue. Il faut rembourser depuis Mercado Pago directement (src/Payment/Gateway/MercadoPago.php).

- **Même une carte qui accepte le débit différé est débitée à la commande.** Mercado Pago ne réserve la somme que si on lui demande de ne pas débiter ([doc Mercado Pago](https://www.mercadopago.com.ar/developers/en/docs/checkout-api-payments/payment-management/make-value-reserve)). Or, pour ces cartes, le logiciel demande le débit (src/Service/MercadopagoManager.php). Attendez-vous donc à ce que toute carte Mercado Pago acceptée soit débitée dès la commande, même si le logiciel affiche « Autorisé ».
- Ce n'est pas voulu : la réservation était prévue pour ces cartes ([demande de 2023](https://github.com/coopcycle/coopcycle-web/issues/3701)), et la condition a été inversée lors d'une mise à jour en novembre 2024 ([modification](https://github.com/coopcycle/coopcycle-web/pull/4753)).

**Titres-restaurant**
- Quatre titres sont gérés : Edenred, Conecs, Swile et Restoflash. Les trois derniers passent par Paygreen (src/Sylius/Payment/MealVoucherPaymentMethods.php, src/Payment/GatewayResolver.php).
- Le **restaurant encaisse directement** le titre-restaurant. La coopérative ne prélève rien au passage : elle doit **facturer ses frais au restaurant à part** (src/Sylius/Payment/MealVoucherPaymentMethods.php).
- Si le client complète par carte (Stripe), ce complément n'est pas partagé non plus. Il va en entier au compte du restaurant si celui-ci paie les frais de paiement en ligne (réglage par défaut). Sinon, ou si le restaurant n'a pas de compte relié, il reste en entier sur le compte de la coopérative, sans transfert automatique (src/Service/StripeManager.php).
- En cas d'annulation ou de refus, seule la part Edenred est annulée par le logiciel. Pour Conecs, Swile et Restoflash, rien n'est envoyé au prestataire, sauf pour un client non présenté : ils sont alors débités (src/MessageHandler/Order/CancelEdenredTransaction.php, src/Service/PaygreenManager.php).
- **Non vérifié :** d'après le code, un paiement par Paygreen (carte, Conecs, Swile, Restoflash, Apple Pay, Google Pay) peut échouer pour une commande à emporter. Le logiciel ne crée ce paiement que si une adresse de livraison est enregistrée. Choisir « à emporter » efface cette adresse, mais le site et l'application la remettent dans certains cas. Si un client est bloqué, proposez-lui un autre moyen de paiement (src/Service/PaygreenManager.php, src/Entity/Sylius/Order.php, src/Form/Order/CartType.php ; coopcycle-app : src/redux/Checkout/actions.ts, src/navigation/checkout/Summary.tsx).

**Commandes multi-restaurants et cartes cadeaux**
- Avec Stripe, pour une commande multi-restaurants, ou payée en tout ou en partie par carte cadeau, le paiement par carte bancaire est toujours encaissé sur le compte de la coopérative. Les restaurants reçoivent ensuite leur part par transfert automatique (src/Service/StripeManager.php, src/Service/GiftCard/GiftCardSettlement.php).
- **Non vérifié :** avec Paygreen ou Pawapay, d'après le code, une carte cadeau complétée par un paiement en ligne n'est pas déduite du montant demandé. Le client paierait le total, et la somme serait aussi prise sur sa carte cadeau. Avec Paygreen, annuler ou refuser la commande ne recrédite alors pas la carte cadeau. Vérifiez ces commandes et, si besoin, un administrateur peut émettre une nouvelle carte cadeau (src/Service/PaygreenManager.php, src/Payment/Gateway/Paygreen.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/Service/PawapayManager.php, src/Controller/PawapayController.php).
- Commande multi-restaurants, avec Stripe : le transfert part au moment du débit. Les frais de paiement restent alors à la charge de la coopérative, même si le contrat dit que le restaurant les paie ([doc officielle, Hubs](https://docs.coopcycle.org/en/food-tech/restaurants/hubs/), src/Service/StripeManager.php, src/Sylius/OrderProcessing/OrderVendorProcessor.php). **Un restaurant sans compte relié est ignoré, sans alerte ni nouvelle tentative** : sa part est à régler en dehors du logiciel (src/Service/StripeManager.php, src/Controller/StripeController.php). La part de chaque restaurant dépend du prix de ses produits. Pour la connaître, ouvrez les statistiques de ce restaurant, colonne « Revenu net » (administrateur ou restaurateur seulement) (src/Sylius/OrderProcessing/OrderVendorProcessor.php, src/Entity/Sylius/OrderView.php, src/Controller/Utils/RestaurantTrait.php). **Non vérifié :** d'après le code, si les frais de plateforme sont à 0 €, Stripe peut refuser le dernier transfert, à cause des arrondis. Vérifiez dans Stripe (src/Sylius/OrderProcessing/OrderVendorProcessor.php, src/Service/StripeManager.php). Avec Mercado Pago, aucun transfert ne part : la coopérative garde tout et règle les restaurants à la main (src/Service/MercadopagoManager.php, src/Entity/Sylius/Order.php). Avec Pawapay, une commande multi-restaurants ne peut pas être payée : d'après le code, la page de paiement tombe en erreur, même si les espèces sont activées pour toute l'installation. Seule une commande gratuite passe. Demandez au client de passer une commande par restaurant (src/Form/Checkout/CheckoutPaymentType.php, src/Entity/Sylius/Order.php, src/Controller/OrderController.php).

**Livraisons de colis (stores)**
- Une livraison commandée par un store n'est pas payée en ligne par défaut. Ses paiements restent au statut « Nouveau » et le code les décrit comme « facturés plus tard ». Ils ne peuvent donc pas être remboursés depuis le logiciel. Si un administrateur termine lui-même la commande depuis sa page, ils passent à « Terminé » sans que l'argent ait été reçu. Le logiciel propose alors un remboursement, mais il ne peut pas aboutir : rien n'a été encaissé en ligne (src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/UpdateState.php, src/Service/StripeManager.php).
- **Exception : le lien de paiement.** Un administrateur peut le copier depuis la page de la commande, puis l'envoyer lui-même au client. **Attention :** d'après le code, le bouton qui l'envoie par e-mail n'envoie pas ce lien : l'e-mail mène à la page de confirmation des repas, où l'on ne peut pas payer. **Non vérifié car nécessitant un test :** pour une livraison, cette page peut même tomber en erreur. Envoyez le lien avant que la commande soit terminée : après, on ne peut plus y choisir de moyen de paiement (templates/order/_partials/payment_link.html.twig, src/Service/EmailManager.php, src/Controller/OrderController.php, templates/order/breadcrumb.html.twig). Le client qui paie ainsi est débité tout de suite, et le paiement passe à « Terminé ». **Attention :** la page « Facturation » compte quand même toute la commande comme restant à payer. Les formulaires publics de livraison font aussi payer en ligne : avec Stripe, la somme est réservée, puis débitée quand la commande est terminée. Si le formulaire est rattaché à un store, la page « Facturation » compte aussi ces commandes comme restant à payer : ne les facturez pas une seconde fois. S'il n'est rattaché à aucun store, elles n'y figurent pas et n'entrent dans aucun fichier de facturation. Une fois terminées, elles figurent quand même dans l'export des commandes (src/Api/State/InvoiceLineItemsGroupedByOrganizationProvider.php, templates/order/item.html.twig, src/Controller/PublicController.php, src/Api/State/InvoiceLineItemAmountCalculator.php, src/Controller/EmbedController.php, src/Utils/RestaurantStats.php). **Non vérifié :** d'après le code, le paiement en ligne par lien ou par formulaire public ne marche qu'avec Stripe. Avec Pawapay, la page tombe en erreur. Avec Mercado Pago, le lien tombe en erreur sans débit, et le formulaire public n'envoie pas l'e-mail du payeur, que Mercado Pago exige. Si les espèces sont activées pour tous, le lien les propose aussi, mais les choisir mène à une erreur (src/Controller/PublicController.php, src/Controller/EmbedController.php, src/Form/Checkout/CheckoutPaymentType.php, src/Service/MercadopagoManager.php, [doc Mercado Pago](https://www.mercadopago.com.ar/developers/en/reference/payments/_payments/post)).
- Un store peut payer en espèces à la livraison si l'installation l'autorise pour tous, ou si l'option est activée pour ce store. Le logiciel ne note pas que l'argent a été reçu : ce paiement suit la même règle, « Nouveau », sauf si un administrateur termine lui-même la commande (src/Service/DeliveryOrderManager.php, src/MessageHandler/Task/PickOrDrop.php).

- La facture se fait hors du logiciel. Un administrateur ouvre la page « Facturation », choisit la période, actualise, vérifie les prix, coche les stores ou restaurants voulus, puis télécharge un fichier standard ou au format Odoo. **Seules les commandes « terminées » y figurent**, sauf celles dont toutes les tâches sont annulées et les livraisons de colis sans store. Le format Odoo laisse aussi de côté celles où il ne reste rien à facturer, par exemple un repas dont les frais ont déjà été prélevés. **Attention :** un repas commandé à un seul restaurant, sans titre-restaurant, est considéré comme réglé, même payé en espèces ou chez un restaurant sans compte relié. Ses frais ne sont pas dans le fichier Odoo. S'ils ont déjà été prélevés, au paiement ou lors du transfert au restaurant, il n'y a rien à faire. Sinon, réglez-les à part. Si le restaurant a encaissé l'argent, réclamez-les-lui. C'est le cas des espèces au retrait. C'est aussi le cas avec Paygreen, si le client a choisi Conecs, Swile ou Restoflash puis a tout payé par carte, Apple Pay ou Google Pay. Exception : pour une carte cadeau complétée en espèces au retrait, le restaurant doit garder le total moins les frais. Additionnez les espèces encaissées et le transfert réellement parti (à vérifier dans Stripe), puis réglez la différence. Exemple : total 30 €, frais 4 €, espèces 10 € ; il doit garder 26 €. Si 26 € ont été transférés, il rend 10 €. Si rien n'a été transféré, la coopérative lui doit 16 € (voir « Répartition »). Si la coopérative a encaissé l'argent (espèces remises au coursier, carte sans compte relié, Pawapay), retenez-les sur la somme que vous lui versez : ne les réclamez pas en plus. À l'inverse, une commande multi-restaurants entre dans le fichier Odoo si l'un de ses restaurants est coché, même si elle est déjà payée. Le montant à facturer est alors le prix hors taxes de toute la commande, pas les frais de la coopérative. Le fichier standard la contient aussi, avec tout son montant comme restant à payer : ne le facturez pas. Sa ligne n'a ni nom de client, ni libellé, ni numéro de commande. Pour l'écarter, choisissez le statut de facturation « À facturer » avant de télécharger. D'après le code, si vous ne l'écartez pas, le fichier se télécharge quand même, avec la case du client vide. Si le fichier Odoo ne contient que des commandes multi-restaurants, la colonne du client (« Partner ») est même absente. **Non vérifié :** la réaction d'Odoo à l'import de cette ligne (src/Service/PaygreenManager.php, src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardSettlement.php, src/Api/Filter/OrderOrganizationFilter.php, src/Api/Filter/OrderSettlementFilter.php, src/Api/Dto/InvoiceLineItem.php, src/Api/State/InvoiceLineItemAmountCalculator.php, src/Api/State/InvoiceLineItemStateFilter.php, src/Api/State/InvoiceLineItemsProvider.php, js/app/admin/invoicing/components/ExportModalContent.tsx, js/app/admin/invoicing/components/OrdersToInvoice/index.tsx, js/app/admin/invoicing/redux/actions.ts).
- Vers Odoo, seuls les prix hors taxes comptent. Évitez de changer un prix après l'export : la facture et l'historique ne correspondraient plus ([doc officielle, Invoicing](https://docs.coopcycle.org/en/admin/invoicing/)).

**Espèces à la livraison**
- Si les espèces sont activées pour toute l'installation, elles sont proposées pour toutes les commandes, sauf si une carte cadeau couvre déjà tout le montant, ou pour une commande multi-restaurants avec Pawapay (voir « Commandes multi-restaurants et cartes cadeaux »). **Non vérifié car nécessitant un test :** d'après le code, hors Mexique et Argentine, les choisir sur le site peut afficher une erreur si l'option n'est pas aussi activée sur la fiche du restaurant. Pour une commande multi-restaurants ou un formulaire public, l'erreur peut apparaître même avec cette option (src/Controller/Utils/SelectPaymentMethodTrait.php, src/Entity/Sylius/Order.php, src/Command/SetupCommand.php). Si elles ne sont pas activées pour toute l'installation, elles sont proposées seulement pour une commande d'un seul restaurant où l'option est activée, ou pour une livraison d'un store où l'option est activée (src/Form/Checkout/CheckoutPaymentType.php, src/Entity/Sylius/Order.php, src/Service/DeliveryOrderManager.php).
- C'est valable en livraison comme à emporter. Sur le site, le client voit « Espèces » au moment de payer. Dans les statistiques, le libellé est « Contre remboursement » (js/app/components/Payment/PaymentMethodPicker.js, js/app/i18n/locales/fr.json, translations/messages.fr.yml).

**Rembourser**
- Seul un paiement déjà débité peut être remboursé. Une commande en cours s'annule, elle ne se rembourse pas. Exception : une livraison de store payée par un lien de paiement est déjà débitée. Elle peut donc être remboursée depuis un incident avant d'être terminée. **Remboursez avant d'annuler la commande ou de mettre son prix à 0 € :** l'annulation ne rend pas l'argent et, d'après le code, le remboursement n'est ensuite plus possible à l'écran. Il faut alors passer par Stripe (src/MessageHandler/Order/Command/RefundHandler.php, src/Controller/PublicController.php, src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Order/UpdateState.php, src/Sylius/OrderProcessing/OrderPaymentProcessor.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx).
- **À l'écran, on rembourse depuis un incident ouvert, et de nulle part ailleurs.** Sur la page de la commande, le bouton affiche seulement « Pour rembourser, créez d'abord un incident » (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx, templates/order/_partials/payments.html.twig).
- On choisit un paiement, puis un montant. L'écran propose ce qui n'est pas encore remboursé : gardez-le pour tout rendre, ou baissez-le pour un remboursement partiel. Si la commande a plusieurs paiements, remboursez-les un par un : le bouton « Rembourser la totalité » est toujours grisé (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).
- **Partie responsable : l'écran présélectionne « Marchand », pas « Plateforme ».** Vérifiez ce choix avant de valider. Pour une commande avec carte cadeau, laisser « Marchand » reprend de l'argent au restaurant (voir « Qui supporte le remboursement »). L'écran ne permet pas d'ajouter un commentaire (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).

**Ce qui ne se rembourse pas depuis les écrans du logiciel** (il faut passer par le prestataire de paiement, ou rendre l'argent directement)
- **Edenred, et tout paiement passé par Paygreen** (carte, Apple Pay, Google Pay, Conecs, Swile, Restoflash) : le bouton du paiement est grisé (src/Serializer/PaymentNormalizer.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx). Chez un restaurant dont les cartes passent par Paygreen, il l'est aussi pour la part payée en carte cadeau : un administrateur peut émettre une nouvelle carte cadeau (src/Payment/GatewayResolver.php, src/Controller/Admin/GiftCardController.php).
- **Mercado Pago** : la demande échoue (src/Payment/Gateway/MercadoPago.php).
- **Pawapay** : la demande ne peut pas aboutir, le logiciel l'envoie à un autre prestataire (src/Payment/Gateway.php).
- **Espèces** : le logiciel envoie la demande au prestataire de cartes, qui n'a rien encaissé. Chez un restaurant dont les cartes passent par Paygreen, le bouton est grisé (src/Payment/Gateway.php, src/Serializer/PaymentNormalizer.php).
- **Commande annulée** : le remboursement n'est pas proposé, même si le client a été débité (client non présenté, Mercado Pago, Pawapay, lien de paiement) (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx).
- **Commande à emporter** : un incident est toujours rattaché à une tâche, et une commande à emporter n'en a pas. L'écran de remboursement est donc inaccessible. Pour une part payée en carte cadeau, un administrateur peut émettre une nouvelle carte cadeau (src/Controller/Admin/GiftCardController.php, src/Entity/Incident/Incident.php, src/MessageHandler/Order/CreateTasks.php, templates/order/_partials/navbar.html.twig).

**Effets d'un remboursement**
- Un remboursement sur carte cadeau recrédite la carte cadeau, il ne rend pas d'argent. **Cela ne marche qu'une fois par paiement :** un deuxième remboursement partiel est enregistré, mais la carte cadeau n'est pas recréditée. Remboursez donc en une seule fois. **Non vérifié :** d'après le code, si un premier essai de paiement avait échoué, même le premier remboursement peut ne pas recréditer la carte : vérifiez son solde. Si la carte cadeau a été annulée, le remboursement échoue. Si sa date d'expiration est passée, d'après le code, la somme rendue peut être inutilisable : vérifiez la carte. Dans tous ces cas, un administrateur peut émettre une nouvelle carte cadeau (src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardManager.php, src/Entity/GiftCard/GiftCard.php, src/Controller/Admin/GiftCardController.php).
- Le remboursement garde la **partie responsable** choisie : « Marchand » ou « Plateforme » (src/Entity/Refund.php, src/Service/OrderManager.php).

**Qui supporte le remboursement**
- Pour une commande payée en tout ou en partie par carte cadeau, la coopérative transfère elle-même l'argent au restaurant. Si aucun transfert n'est parti, par exemple sans compte relié, le logiciel ne reprend rien : si le restaurant est responsable, retenez le montant remboursé sur ce que vous lui devez. Attention : s'il relie son compte Stripe plus tard, sa part peut encore partir en entier, sans tenir compte du remboursement. Vérifiez dans Stripe (src/Service/GiftCard/GiftCardSettlement.php, src/Service/GiftCard/OrderTransferReversal.php, src/Command/SettlePendingGiftCardOrdersCommand.php). Si le transfert est parti :
  - partie responsable « Marchand » : la coopérative reprend au restaurant une part du transfert, proportionnelle au montant remboursé. Si Stripe refuse cette reprise, l'erreur est seulement notée dans les journaux. D'après le code, le restaurant peut même, dans de rares cas, recevoir un second transfert : vérifiez dans Stripe (src/Service/GiftCard/OrderTransferReversal.php, src/Command/SettlePendingGiftCardOrdersCommand.php) ;
  - partie responsable « Plateforme » : le restaurant garde son argent et la coopérative supporte la perte (src/Service/GiftCard/OrderTransferReversal.php).
- Pour une commande classique payée avec Stripe, sans carte cadeau, l'argent part du compte qui a encaissé (src/Service/StripeManager.php) :
  - le **compte du restaurant**, si c'est lui qui paie les frais de paiement en ligne (réglage par défaut) ;
  - le **compte de la coopérative**, si c'est elle qui paie ces frais, si la commande est multi-restaurants, si le restaurant n'a pas de compte relié, ou pour une livraison de colis payée en ligne (lien de paiement, formulaire public). Le logiciel ne reprend pas la part déjà transférée au restaurant. **Non vérifié :** d'après le code, le remboursement d'une commande multi-restaurants peut échouer. Remboursez alors depuis le compte Stripe de la coopérative (src/Service/StripeManager.php, src/Sylius/OrderProcessing/OrderPaymentProcessor.php).
- Dans ce cas classique, la partie responsable est **seulement enregistrée** : le logiciel ne déplace pas d'argent entre la coopérative et le restaurant, et ne rend pas la commission. C'est à régler entre la coopérative et le restaurant. Si l'argent est parti du compte du restaurant : quand la coopérative est responsable, elle lui doit le montant remboursé ; quand le restaurant est responsable, elle lui doit quand même les frais de livraison, sauf accord contraire. Si l'argent est parti du compte de la coopérative et que le restaurant est responsable : s'il a déjà reçu sa part, c'est à lui de rembourser la coopérative ; sinon, retenez ce montant sur ce que vous lui devez. La doc officielle ne dit pas qui supporte les frais de livraison dans ce cas : fixez-le avec le restaurant. Ne retirez pas le remboursement deux fois : « Revenu net » l'a déjà retiré, sauf pour une commande multi-restaurants dans les statistiques d'un restaurant (src/Entity/Sylius/OrderView.php, src/MessageHandler/ExportOrdersHandler.php). Stripe peut facturer des frais par remboursement ([doc officielle, Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)).
- **Écarts avec la doc officielle :** elle décrit un bouton de remboursement et un commentaire sur la page de la commande ; dans le logiciel, on passe par un incident, sans commentaire. Elle dit aussi que l'argent part du compte Stripe du restaurant, sans parler du cas où la coopérative paie les frais. Elle ne couvre pas les commandes multi-restaurants ([Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)). Dans le logiciel, cela dépend du contrat, comme indiqué ci-dessus.

**Après un remboursement**
- Le statut du paiement **reste « Terminé »** : il ne passe pas à « Remboursé », même pour un remboursement total (src/MessageHandler/Order/Command/RefundHandler.php). Pour savoir si une commande a été remboursée depuis le logiciel, regardez le « montant remboursé » sur la commande. Un remboursement fait directement chez le prestataire, ou rendu en espèces, n'y apparaît pas. Pour un repas terminé, un administrateur ou le restaurateur peut aussi ouvrir les statistiques du restaurant, onglet Remboursements. Une livraison de colis n'y figure pas (templates/order/_partials/payments.html.twig, templates/restaurant/stats.html.twig, src/Entity/Sylius/OrderRepository.php, [doc officielle, Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)).

**Avoirs**
- Depuis l'incident d'un repas dont la commande n'est pas annulée, un régulateur peut créer un avoir : un code promotionnel d'un montant fixe, utilisable chez le même restaurant. D'après le code, cela échoue pour une commande multi-restaurants (src/Api/State/CreateCreditNoteProcessor.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx).
- Pour un repas terminé, y compris à emporter, un administrateur peut aussi le créer depuis la page de la commande, menu « Plus ». Il peut aussi le créer sans partir d'une commande, depuis la page des promotions. L'avoir peut alors être un montant fixe ou un pourcentage, valable dans un restaurant ou dans tous (templates/admin/promotions.html.twig, src/Form/Sylius/Promotion/CreditNoteType.php). Depuis le menu « Plus », vérifiez le client et le restaurant avant de valider : d'après le code, le formulaire est prérempli avec ceux de la toute première commande de l'installation. Choisissez le bon client dans la liste proposée : effacer le nom ne suffit pas, le code resterait réservé au client prérempli. Pour un client sans compte, passez plutôt par la page des promotions. **Non vérifié car nécessitant un test :** si cette première commande n'existe plus ou n'a pas de client, la page peut tomber en erreur (src/Controller/AdminController.php, js/app/search/user.js). L'écran conseille de passer plutôt par un incident (templates/order/_partials/navbar.html.twig, src/Controller/AdminController.php).
- La coopérative le supporte jusqu'au montant de ses frais de plateforme, le restaurant au-delà. Voir la page Tarification et frais (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
- Client **avec compte** : le code est réservé à ce client, une seule fois.
- Client **sans compte** : le code est créé, mais n'est réservé à personne. N'importe quel client qui le connaît peut l'utiliser une fois, sans limite au total ni date d'expiration. Ne le diffusez pas (src/Api/State/CreateCreditNoteProcessor.php).

## Ce qui dépend de votre coopérative

| Réglage | Où | Source |
|---|---|---|
| Prestataire de paiement en ligne : Stripe ou Mercado Pago (carte), ou Pawapay (paiement par téléphone, Ghana) | Installation, selon le pays | src/Payment/GatewayResolver.php |
| Utilisation de Paygreen | À activer sur l'installation, puis sur chaque fiche restaurant (administrateur) | src/Form/RestaurantType.php, src/Payment/GatewayResolver.php |
| Mode test ou réel du paiement | Réglages (administrateur) pour Stripe et Mercado Pago. Installation pour Paygreen et Pawapay | src/Controller/AdminController.php, src/Service/SettingsManager.php, config/services.yaml, .env.dist |
| Qui paie les frais de paiement en ligne (pris en compte seulement avec Stripe) | Contrat du restaurant | src/Form/ContractType.php, src/Service/StripeManager.php |
| Paiement en espèces : activé pour tous, ou au choix par restaurant ou store | Installation, puis fiche restaurant ou store | config/services.yaml, config/services/forms.yml, src/Form/RestaurantType.php, src/Form/StoreType.php |
| Compte de paiement relié par restaurant | Fiche restaurant | src/Entity/RestaurantStripeAccount.php |

## Questions fréquentes

**Le client voit un montant bloqué sur sa carte alors que la commande est annulée, pourquoi ?**
Le logiciel ne libère pas la réservation. Avec Stripe, elle est rendue automatiquement 7 jours après la commande. Avec un autre prestataire, la durée dépend de lui ou de la banque. Avec Mercado Pago, c'est en général un vrai débit, pas une réservation : remboursez le client depuis Mercado Pago (voir « Mercado Pago »).

**Quand le client est-il réellement débité ?**
Quand la commande passe à « terminée » : remise faite par le coursier, ou retrait marqué pour l'emporter. Pour une commande à emporter annulée avec le motif « client non présenté », il est débité au moment de l'annulation. Avec Mercado Pago et Pawapay, il est en pratique débité dès la commande. Un client de store qui paie par un lien de paiement est débité tout de suite (src/Controller/PublicController.php, src/Service/MercadopagoManager.php, src/Controller/PawapayController.php).

**Peut-on rembourser une commande en cours ?**
Non, le paiement n'a en général pas encore été débité : il faut annuler la commande. Si le client a été débité dès la commande (Mercado Pago, Pawapay), remboursez-le depuis le compte du prestataire. Si un client de store a payé par un lien de paiement, il est déjà débité : le remboursement est proposé depuis un incident. Remboursez avant d'annuler : une fois la commande annulée, il n'est plus proposé (src/Controller/PublicController.php, src/Controller/Utils/IncidentTrait.php).

**Comment rembourser seulement un plat manquant ?**
Depuis un incident sur la livraison, par un remboursement partiel du paiement par carte. Ce n'est pas possible à l'écran pour une commande à emporter, pour les titres-restaurant, pour les espèces, ni avec Paygreen, Mercado Pago ou Pawapay : passez alors par le prestataire de paiement (pour les espèces, rendez l'argent directement), ou faites un avoir.

**Que change le choix « Marchand » ou « Plateforme » ?**
Pour une commande avec carte cadeau, « Marchand » reprend au restaurant une part proportionnelle au remboursement, si l'argent lui a déjà été transféré. Dans les autres cas, le choix est seulement enregistré : la coopérative et le restaurant règlent la différence entre eux.

**Une commande est terminée mais le client n'a pas été débité, que s'est-il passé ?**
Pour une carte, deux causes sont possibles. Soit le prestataire a refusé le débit : l'erreur est notée dans les journaux. Soit, avec Stripe ou Paygreen, la réservation n'était plus valable, par exemple parce qu'elle avait expiré : rien n'est noté (src/Service/PaygreenManager.php, src/MessageHandler/Order/CapturePayment.php, src/Service/StripeManager.php). Le logiciel ne réessaie pas. Il faut le traiter à la main avec le prestataire de paiement.

**Peut-on offrir un geste commercial sans rembourser ?**
Oui, avec un avoir. Créé depuis un incident, il est utilisable chez le même restaurant. Créé par un administrateur depuis la page des promotions, il peut être valable dans un restaurant ou dans tous. Pour un client sans compte, le code n'est pas nominatif : toute personne qui le connaît peut l'utiliser.

## Sources
- .env.dist
- config/packages/winzou_state_machine.yaml
- config/services.yaml
- config/services/forms.yml
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx
- js/app/admin/invoicing/components/ExportModalContent.tsx
- js/app/admin/invoicing/components/OrdersToInvoice/index.tsx
- js/app/admin/invoicing/redux/actions.ts
- js/app/components/Payment/PaymentMethodPicker.js
- js/app/components/Payment/index.js
- js/app/i18n/locales/fr.json
- js/app/search/user.js
- src/Action/Order/Pay.php
- src/Action/Order/PaymentMethods.php
- src/Api/Dto/ConfigurePaymentOutput.php
- src/Api/Dto/InvoiceLineItem.php
- src/Api/Filter/OrderOrganizationFilter.php
- src/Api/Filter/OrderSettlementFilter.php
- src/Api/State/CreateCreditNoteProcessor.php
- src/Api/State/CreatePaymentRefundProcessor.php
- src/Api/State/InvoiceLineItemAmountCalculator.php
- src/Api/State/InvoiceLineItemStateFilter.php
- src/Api/State/InvoiceLineItemsGroupedByOrganizationProvider.php
- src/Api/State/InvoiceLineItemsProvider.php
- src/Api/State/OrderRefundProcessor.php
- src/Command/SettlePendingGiftCardOrdersCommand.php
- src/Command/SetupCommand.php
- src/Controller/Admin/GiftCardController.php
- src/Controller/AdminController.php
- src/Controller/EmbedController.php
- src/Controller/OrderController.php
- src/Controller/PawapayController.php
- src/Controller/PaygreenController.php
- src/Controller/PublicController.php
- src/Controller/StripeController.php
- src/Controller/Utils/IncidentTrait.php
- src/Controller/Utils/RestaurantTrait.php
- src/Controller/Utils/SelectPaymentMethodTrait.php
- src/Edenred/Client.php
- src/Entity/GiftCard/GiftCard.php
- src/Entity/GiftCard/GiftCardTransactionRepository.php
- src/Entity/Incident/Incident.php
- src/Entity/Refund.php
- src/Entity/RestaurantStripeAccount.php
- src/Entity/Sylius/Order.php
- src/Entity/Sylius/OrderRepository.php
- src/Entity/Sylius/OrderView.php
- src/Entity/Sylius/Payment.php
- src/Form/Checkout/CheckoutPaymentType.php
- src/Form/ContractType.php
- src/Form/Order/CartType.php
- src/Form/RestaurantType.php
- src/Form/StoreType.php
- src/Form/Sylius/Promotion/CreditNoteType.php
- src/MessageHandler/ExportOrdersHandler.php
- src/MessageHandler/Order/CancelEdenredTransaction.php
- src/MessageHandler/Order/CapturePayment.php
- src/MessageHandler/Order/Command/CheckoutHandler.php
- src/MessageHandler/Order/Command/RefundHandler.php
- src/MessageHandler/Order/CreateTasks.php
- src/MessageHandler/Order/ReleaseGiftCardHold.php
- src/MessageHandler/Order/SendEmail.php
- src/MessageHandler/Order/UpdateState.php
- src/MessageHandler/Task/PickOrDrop.php
- src/Payment/Gateway.php
- src/Payment/Gateway/GiftCard.php
- src/Payment/Gateway/MercadoPago.php
- src/Payment/Gateway/Paygreen.php
- src/Payment/Gateway/Stripe.php
- src/Payment/GatewayResolver.php
- src/Scheduler/BaseProvider.php
- src/Serializer/PaymentNormalizer.php
- src/Service/DeliveryOrderManager.php
- src/Service/EmailManager.php
- src/Service/GiftCard/GiftCardManager.php
- src/Service/GiftCard/GiftCardSettlement.php
- src/Service/GiftCard/OrderTransferReversal.php
- src/Service/MercadopagoManager.php
- src/Service/OrderManager.php
- src/Service/PawapayManager.php
- src/Service/PaygreenManager.php
- src/Service/SettingsManager.php
- src/Service/StripeManager.php
- src/Sylius/OrderProcessing/OrderFeeProcessor.php
- src/Sylius/OrderProcessing/OrderPaymentProcessor.php
- src/Sylius/OrderProcessing/OrderVendorProcessor.php
- src/Sylius/Payment/MealVoucherPaymentMethods.php
- src/Utils/RestaurantStats.php
- src/Validator/Constraints/IsActivableRestaurantValidator.php
- templates/admin/promotions.html.twig
- templates/order/_partials/navbar.html.twig
- templates/order/_partials/payment_link.html.twig
- templates/order/_partials/payments.html.twig
- templates/order/breadcrumb.html.twig
- templates/order/item.html.twig
- templates/restaurant/stats.html.twig
- translations/messages.fr.yml

Documentation officielle :
- https://docs.coopcycle.org/en/admin/invoicing/
- https://docs.coopcycle.org/en/food-tech/refunds/
- https://docs.coopcycle.org/en/food-tech/restaurants/hubs/
- https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/

Application mobile (dépôt coopcycle-app, commit 0de4b8859) :
- coopcycle-app : src/navigation/checkout/Payment.tsx
- coopcycle-app : src/navigation/checkout/Summary.tsx
- coopcycle-app : src/navigation/checkout/components/CreditCard.tsx
- coopcycle-app : src/redux/Checkout/actions.ts

Autres sources :
- https://developers.paygreen.fr/docs/payment-payment-orders-create
- https://github.com/coopcycle/coopcycle-web/issues/3701
- https://github.com/coopcycle/coopcycle-web/pull/4753
- https://www.mercadopago.com.ar/developers/en/docs/checkout-api-payments/payment-management/make-value-reserve
- https://www.mercadopago.com.ar/developers/en/reference/payments/_payments/post
