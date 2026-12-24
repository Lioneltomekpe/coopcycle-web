# Paiement et remboursement

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Pour un repas payé par carte, la somme est réservée à la commande, puis débitée quand la commande est terminée (remise faite, ou retrait pour l'emporter). En cas d'annulation, rien n'est débité, sauf pour un client non présenté (à emporter). Exception : avec Mercado Pago et Pawapay (Ghana), le client est en pratique débité dès la commande (src/Service/MercadopagoManager.php, src/Controller/PawapayController.php).
Un remboursement se fait depuis un incident, par un régulateur ou un administrateur, sur un paiement déjà débité. Certains moyens de paiement et certaines commandes ne se remboursent pas dans le logiciel (voir « Rembourser »).

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Client | Payer par carte, titres-restaurant (Edenred, Conecs, Swile, Restoflash), carte cadeau ou espèces, selon ce qui est proposé. Une carte cadeau et un titre-restaurant ne peuvent pas être utilisés ensemble. Ajouter un pourboire (src/Entity/Sylius/Order.php, src/Sylius/Payment/MealVoucherPaymentMethods.php, src/Sylius/OrderProcessing/OrderPaymentProcessor.php, src/Form/Checkout/CheckoutPaymentType.php). |
| Restaurateur | Aucune action de remboursement. Il voit les commandes remboursées dans ses statistiques (src/Controller/Utils/RestaurantTrait.php). |
| Régulateur, administrateur | Depuis un incident : rembourser un paiement, en tout ou en partie, en indiquant la partie responsable, ou créer un avoir pour un client (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx). Consulter les paiements et remboursements d'une commande (src/Entity/Sylius/Payment.php, src/Entity/Sylius/Order.php). |

## Comment ça marche

1. **Réservation.** À la validation, chaque moyen de paiement est autorisé dans cet ordre : carte cadeau, puis carte bancaire, puis titres-restaurant. Le paiement en espèces n'est pas traité en ligne (src/MessageHandler/Order/Command/CheckoutHandler.php).
2. **Échec du paiement.** Si l'un des moyens échoue, ceux déjà réservés sont libérés : carte cadeau recréditée, réservation carte annulée avec Stripe seulement. Avec Mercado Pago, le logiciel n'annule pas le paiement par carte (src/MessageHandler/Order/Command/CheckoutHandler.php). Le client peut réessayer. Le créneau « dès que possible » retenu est rendu (src/MessageHandler/Order/Command/CheckoutHandler.php).
3. **Commande gratuite.** Si le total est nul, la commande est validée sans paiement (src/MessageHandler/Order/Command/CheckoutHandler.php).
4. **Débit.** La réservation carte (et les autres paiements en ligne réservés) est débitée quand la commande passe à « terminée ». Pour une livraison, cela arrive quand le coursier termine la remise. Pour un repas, le paiement en espèces est alors marqué comme payé. Pour une livraison de store, il reste au statut « Nouveau », sauf si un administrateur termine lui-même la commande depuis sa page : il passe alors à « Terminé », même sans argent reçu. Exception : avec Mercado Pago ou Pawapay, le client est en pratique débité dès la commande (voir plus bas) (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Task/PickOrDrop.php).
5. **Répartition.** Le restaurant reçoit le total moins les frais de plateforme (voir la page Tarification et frais). **Pour un paiement tout en espèces, le logiciel ne déplace aucun argent** : la part du restaurant et les frais se règlent à la main. **Carte cadeau complétée en espèces :** si le restaurant a un compte Stripe relié, le logiciel lui transfère toute sa part, même celle payée en espèces. La coopérative avance donc cet argent (src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardSettlement.php). Dans les autres cas, le circuit dépend du prestataire, et le contrat ne joue qu'avec Stripe :
   - **Stripe, le restaurant paie les frais** de paiement en ligne (réglage par défaut) : le paiement arrive sur le compte du restaurant et la coopérative prélève ses frais de plateforme au passage. Les frais de paiement réduisent donc aussi la part du restaurant (src/Service/StripeManager.php) ;
   - **Stripe, la coopérative paie les frais** : le paiement arrive sur le compte de la coopérative, qui transfère au restaurant le total moins les frais de plateforme (src/Service/StripeManager.php) ;
   - **Stripe, restaurant sans compte relié** : le paiement reste sur le compte de la coopérative (src/Service/StripeManager.php) ;
   - **Mercado Pago** : le paiement va au compte relié du restaurant et les frais de plateforme sont prélevés au passage (src/Service/MercadopagoManager.php) ;
   - **Pawapay** : le logiciel ne reverse rien au restaurant, sa part se règle à la main (src/Service/PawapayManager.php ; recherche faite dans src/) ;
   - **Paygreen** : le paiement va à la boutique du restaurant. Les frais de plateforme ne sont prélevés au passage que si tout est payé par carte (src/Service/PaygreenManager.php). Si Stripe est aussi configuré, et que le restaurant a un compte Stripe relié ou que l'installation ne l'exige pas, la carte passe par Stripe, et seuls les titres-restaurant passent par Paygreen (src/Payment/GatewayResolver.php). Le logiciel considère que la coopérative paie toujours les frais bancaires (src/Entity/Sylius/OrderView.php) ;
   - **commande payée avec un titre-restaurant** : aucun frais de plateforme n'est prélevé, ni sur le titre, ni sur le complément par carte (voir « Titres-restaurant »).
6. **Reçu.** Quand la commande est terminée, le client reçoit un reçu par e-mail s'il est connu du logiciel (src/MessageHandler/Order/SendEmail.php).

**Restaurant sans compte de paiement relié : le logiciel ne lui reverse pas sa part, cela se règle en dehors.** Par défaut, un restaurant sans compte Stripe relié ne peut pas être activé. Ce cas concerne donc surtout les installations qui n'exigent pas ce compte ou qui ont activé les espèces pour tous, et Mercado Pago, qui ne l'exige pas par défaut (src/Validator/Constraints/IsActivableRestaurantValidator.php, .env.dist). L'argent reste alors sur le compte de la coopérative, et rien ne le signale sur la commande (src/Service/StripeManager.php, src/Service/MercadopagoManager.php, templates/order/item.html.twig). La colonne « Revenu net » de l'export des commandes aide à calculer la somme due. Attention : elle retire les frais de paiement même quand c'est la coopérative qui les paie (sauf avec Paygreen). Dans ce cas, elle affiche moins que la somme due. Elle retire aussi les remboursements, même ceux à la charge de la coopérative (src/Utils/RestaurantStats.php, src/Entity/Sylius/OrderView.php). Exception : pour une commande payée avec une carte cadeau, le transfert est retenté chaque heure ; il part donc une fois le compte relié. Un transfert refusé par Stripe, lui, n'est pas retenté (src/Service/GiftCard/GiftCardSettlement.php, src/Scheduler/BaseProvider.php). Recherche faite dans src/ et la doc officielle.

## Règles et cas particuliers

**Débit**
- Si le débit échoue au moment où la commande est terminée, l'erreur est seulement notée dans les journaux. Aucune nouvelle tentative n'est prévue. La commande peut donc être terminée, et le paiement affiché « Terminé », sans que le client l'ait été (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php).
- Avec Stripe, le logiciel demande à débiter le montant du paiement enregistré, et seulement s'il reste un montant réservé sur la carte (src/Service/StripeManager.php).
- Annulation avec le motif « client non présenté » (à emporter seulement) : la carte, Conecs, Swile et Restoflash sont débités au moment de l'annulation, et la carte cadeau n'est pas recréditée. Seule la part Edenred est annulée, comme pour les autres annulations. Voir la page Commandes et annulation (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CancelEdenredTransaction.php).
- Toute autre annulation : aucun débit, sauf si le client a déjà été débité à la commande (Mercado Pago, Pawapay). La carte cadeau est recréditée et la part Edenred annulée (src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CancelEdenredTransaction.php).

- Après une annulation, le logiciel ne libère pas lui-même la somme réservée sur la carte (src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Order/Command/CheckoutHandler.php). Avec Stripe, elle est rendue automatiquement 7 jours après la commande ([doc officielle, Planning](https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/#-planning)). Avec un autre prestataire, la durée dépend de lui ou de la banque.

**Mercado Pago**
- Si la carte n'accepte pas le débit différé, le client est **débité immédiatement**, à la commande. Annuler ne suffit alors plus à éviter le débit : il faut rendre l'argent (src/Service/MercadopagoManager.php).
- Le remboursement Mercado Pago **n'existe pas dans le logiciel** : la demande échoue. Il faut rembourser depuis Mercado Pago directement (src/Payment/Gateway/MercadoPago.php).

- **Même une carte qui accepte le débit différé est débitée à la commande.** Mercado Pago ne réserve la somme que si on lui demande de ne pas débiter ([doc Mercado Pago](https://www.mercadopago.com.ar/developers/en/docs/checkout-api-payments/payment-management/make-value-reserve)). Or, pour ces cartes, le logiciel demande le débit (src/Service/MercadopagoManager.php). Attendez-vous donc à ce que toute carte Mercado Pago soit débitée dès la commande, même si le logiciel affiche « Autorisé ».
- Ce n'est pas voulu : la réservation était prévue pour ces cartes ([demande de 2023](https://github.com/coopcycle/coopcycle-web/issues/3701)), et la condition a été inversée lors d'une mise à jour en novembre 2024 ([modification](https://github.com/coopcycle/coopcycle-web/pull/4753)).

**Titres-restaurant**
- Quatre titres sont gérés : Edenred, Conecs, Swile et Restoflash. Les trois derniers passent par Paygreen (src/Sylius/Payment/MealVoucherPaymentMethods.php, src/Payment/GatewayResolver.php).
- Le **restaurant encaisse directement** le titre-restaurant. La coopérative ne prélève rien au passage : elle doit **facturer ses frais au restaurant à part** (src/Sylius/Payment/MealVoucherPaymentMethods.php).
- Si le client complète par carte (Stripe), ce complément n'est pas partagé non plus. Il va en entier au compte du restaurant si celui-ci paie les frais de paiement en ligne (réglage par défaut). Sinon, ou si le restaurant n'a pas de compte relié, il reste en entier sur le compte de la coopérative, sans transfert automatique (src/Service/StripeManager.php).
- En cas d'annulation ou de refus, seule la part Edenred est annulée par le logiciel. Pour Conecs, Swile et Restoflash, rien n'est envoyé au prestataire, sauf pour un client non présenté : ils sont alors débités (src/MessageHandler/Order/CancelEdenredTransaction.php, src/Service/PaygreenManager.php).

**Commandes multi-restaurants et cartes cadeaux**
- Avec Stripe, pour une commande multi-restaurants, ou payée en tout ou en partie par carte cadeau, le paiement par carte bancaire est toujours encaissé sur le compte de la coopérative. Les restaurants reçoivent ensuite leur part par transfert automatique (src/Service/StripeManager.php, src/Service/GiftCard/GiftCardSettlement.php).
- Commande multi-restaurants, avec Stripe : le transfert part au moment du débit. **Un restaurant sans compte relié est ignoré, sans alerte ni nouvelle tentative** : sa part est à régler en dehors du logiciel (src/Service/StripeManager.php, src/Controller/StripeController.php). Avec Mercado Pago ou Pawapay, aucun transfert ne part : la coopérative garde tout et règle les restaurants à la main.

**Livraisons de colis (stores)**
- Une livraison commandée par un store n'est pas payée en ligne par défaut. Ses paiements restent au statut « Nouveau » et le code les décrit comme « facturés plus tard ». Ils ne peuvent donc pas être remboursés depuis le logiciel. Si un administrateur termine lui-même la commande depuis sa page, ils passent à « Terminé » sans que l'argent ait été reçu. Le logiciel propose alors un remboursement, mais il ne peut pas aboutir : rien n'a été encaissé en ligne (src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/UpdateState.php, src/Service/StripeManager.php).
- **Exception : le lien de paiement.** Un administrateur peut l'envoyer depuis la page de la commande. Le client qui paie ainsi est débité tout de suite, et le paiement passe à « Terminé ». **Attention :** la page « Facturation » compte quand même toute la commande comme restant à payer. Les formulaires publics de livraison font aussi payer en ligne (templates/order/item.html.twig, src/Controller/PublicController.php, src/Api/State/InvoiceLineItemAmountCalculator.php, src/Controller/EmbedController.php).
- Un store peut payer en espèces à la livraison si l'installation l'autorise pour tous, ou si l'option est activée pour ce store. Le logiciel ne note pas que l'argent a été reçu : ce paiement suit la même règle, « Nouveau », sauf si un administrateur termine lui-même la commande (src/Service/DeliveryOrderManager.php, src/MessageHandler/Task/PickOrDrop.php).

- La facture se fait hors du logiciel. Un administrateur ouvre la page « Facturation », choisit la période, actualise, vérifie les prix, puis télécharge un fichier standard ou au format Odoo. **Seules les commandes « terminées » y figurent**, sauf celles dont toutes les tâches sont annulées. Le format Odoo laisse aussi de côté celles où il ne reste rien à facturer, par exemple un repas dont les frais ont déjà été prélevés. **Attention :** un repas commandé à un seul restaurant, sans titre-restaurant, est considéré comme réglé, même payé en espèces ou chez un restaurant sans compte relié. Ses frais ne sont pas dans le fichier Odoo : réclamez-les à part. À l'inverse, une commande multi-restaurants y figure sans nom de client, avec son montant total à facturer, même si elle est déjà payée : vérifiez ces lignes avant de facturer (src/Api/State/InvoiceLineItemAmountCalculator.php, src/Api/State/InvoiceLineItemStateFilter.php, src/Api/State/InvoiceLineItemsProvider.php, js/app/admin/invoicing/components/ExportModalContent.tsx).
- Vers Odoo, seuls les prix hors taxes comptent. Évitez de changer un prix après l'export : la facture et l'historique ne correspondraient plus ([doc officielle, Invoicing](https://docs.coopcycle.org/en/admin/invoicing/)).

**Espèces à la livraison**
- Si les espèces sont activées pour toute l'installation, elles sont proposées pour toutes les commandes. Sinon, elles le sont seulement pour une commande d'un seul restaurant où l'option est activée (src/Form/Checkout/CheckoutPaymentType.php, src/Entity/Sylius/Order.php).
- C'est valable en livraison comme à emporter. À l'écran, le libellé est « Contre remboursement » (translations/messages.fr.yml).

**Rembourser**
- Seul un paiement déjà débité peut être remboursé. Une commande en cours s'annule, elle ne se rembourse pas (src/MessageHandler/Order/Command/RefundHandler.php, src/Controller/Utils/IncidentTrait.php).
- **À l'écran, on rembourse depuis un incident ouvert, et de nulle part ailleurs.** Sur la page de la commande, le bouton affiche seulement « Pour rembourser, créez d'abord un incident » (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx, templates/order/_partials/payments.html.twig).
- On choisit un paiement, puis un montant. L'écran propose ce qui n'est pas encore remboursé : gardez-le pour tout rendre, ou baissez-le pour un remboursement partiel. Si la commande a plusieurs paiements, remboursez-les un par un : le bouton « Rembourser la totalité » est toujours grisé (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).
- **Partie responsable : l'écran présélectionne « Marchand », pas « Plateforme ».** Vérifiez ce choix avant de valider. Pour une commande avec carte cadeau, laisser « Marchand » reprend de l'argent au restaurant (voir « Qui supporte le remboursement »). L'écran ne permet pas d'ajouter un commentaire (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).

**Ce qui ne se rembourse pas depuis les écrans du logiciel** (il faut passer par le prestataire de paiement, ou rendre l'argent directement)
- **Edenred, et tout paiement passé par Paygreen** (carte, Conecs, Swile, Restoflash) : le bouton du paiement est grisé (src/Serializer/PaymentNormalizer.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).
- **Mercado Pago** : la demande échoue (src/Payment/Gateway/MercadoPago.php).
- **Pawapay** : la demande ne peut pas aboutir, le logiciel l'envoie à un autre prestataire (src/Payment/Gateway.php).
- **Espèces** : le logiciel envoie la demande au prestataire de cartes, qui n'a rien encaissé (src/Payment/Gateway.php).
- **Commande annulée** : le remboursement n'est pas proposé, même si le client a été débité (client non présenté) (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx).
- **Commande à emporter** : un incident est toujours rattaché à une tâche, et une commande à emporter n'en a pas. L'écran de remboursement est donc inaccessible (src/Entity/Incident/Incident.php, src/MessageHandler/Order/CreateTasks.php, templates/order/_partials/navbar.html.twig).

**Effets d'un remboursement**
- Un remboursement sur carte cadeau recrédite la carte cadeau, il ne rend pas d'argent. **Cela ne marche qu'une fois par paiement :** un deuxième remboursement partiel est enregistré, mais la carte cadeau n'est pas recréditée. Remboursez donc en une seule fois (src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardManager.php).
- Le remboursement garde la **partie responsable** choisie : « Marchand » ou « Plateforme » (src/Entity/Refund.php, src/Service/OrderManager.php).

**Qui supporte le remboursement**
- Pour une commande payée en tout ou en partie par carte cadeau (la coopérative a elle-même transféré l'argent au restaurant) :
  - partie responsable « Marchand » : la coopérative reprend au restaurant une part du transfert, proportionnelle au montant remboursé. Si Stripe refuse cette reprise, l'erreur est seulement notée dans les journaux ;
  - partie responsable « Plateforme » : le restaurant garde son argent et la coopérative supporte la perte (src/Service/GiftCard/OrderTransferReversal.php).
- Pour une commande classique payée avec Stripe, sans carte cadeau, l'argent part du compte qui a encaissé (src/Service/StripeManager.php) :
  - le **compte du restaurant**, si c'est lui qui paie les frais de paiement en ligne (réglage par défaut) ;
  - le **compte de la coopérative**, si c'est elle qui paie ces frais, si la commande est multi-restaurants, ou si le restaurant n'a pas de compte relié. Le logiciel ne reprend pas la part déjà transférée au restaurant.
- Dans ce cas classique, la partie responsable est **seulement enregistrée** : le logiciel ne déplace pas d'argent entre la coopérative et le restaurant, et ne rend pas la commission. C'est à régler entre la coopérative et le restaurant. Si l'argent est parti du compte du restaurant et que la coopérative est responsable, elle lui doit le montant remboursé. Si le restaurant est responsable, la coopérative lui doit quand même les frais de livraison, sauf accord contraire. Stripe peut facturer des frais par remboursement ([doc officielle, Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)).
- **Écarts avec la doc officielle :** elle décrit un bouton de remboursement et un commentaire sur la page de la commande ; dans le logiciel, on passe par un incident, sans commentaire. Elle dit aussi que l'argent part toujours du compte Stripe du restaurant ([Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)). Dans le logiciel, cela dépend du contrat, comme indiqué ci-dessus.

**Après un remboursement**
- Le statut du paiement **reste « Terminé »** : il ne passe pas à « Remboursé », même pour un remboursement total (src/MessageHandler/Order/Command/RefundHandler.php). Pour savoir si une commande a été remboursée, regardez le « montant remboursé » sur la commande, ou Statistiques → Remboursements ([doc officielle, Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)).

**Avoirs**
- Depuis l'incident d'un repas dont la commande n'est pas annulée, un régulateur peut créer un avoir : un code promotionnel d'un montant fixe, utilisable chez le même restaurant. D'après le code, cela échoue pour une commande multi-restaurants (src/Api/State/CreateCreditNoteProcessor.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx).
- Pour une commande terminée, y compris à emporter, un administrateur peut aussi le créer depuis la page de la commande, menu « Plus ». Vérifiez le client et le restaurant avant de valider : d'après le code, le formulaire est prérempli avec ceux d'une autre commande. L'écran conseille de passer plutôt par un incident (templates/order/_partials/navbar.html.twig, src/Controller/AdminController.php).
- La coopérative le supporte jusqu'au montant de ses frais de plateforme, le restaurant au-delà. Voir la page Tarification et frais (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
- Client **avec compte** : le code est réservé à ce client, une seule fois.
- Client **sans compte** : le code est créé, mais n'est réservé à personne. N'importe quel client qui le connaît peut l'utiliser une fois, sans limite au total ni date d'expiration. Ne le diffusez pas (src/Api/State/CreateCreditNoteProcessor.php).

## Ce qui dépend de votre coopérative

| Réglage | Où | Source |
|---|---|---|
| Prestataire de paiement en ligne : Stripe ou Mercado Pago (carte), ou Pawapay (paiement par téléphone, Ghana) | Installation, selon le pays | src/Payment/GatewayResolver.php |
| Utilisation de Paygreen | À activer sur l'installation, puis sur chaque fiche restaurant (administrateur) | src/Form/RestaurantType.php, src/Payment/GatewayResolver.php |
| Mode test ou réel du paiement | Réglages | src/Service/StripeManager.php |
| Qui paie les frais de paiement en ligne (pris en compte seulement avec Stripe) | Contrat du restaurant | src/Form/ContractType.php, src/Service/StripeManager.php |
| Paiement en espèces : activé pour tous, ou au choix par restaurant ou store | Installation, puis fiche restaurant ou store | config/services.yaml, config/services/forms.yml, src/Form/RestaurantType.php, src/Form/StoreType.php |
| Compte de paiement relié par restaurant | Fiche restaurant | src/Entity/RestaurantStripeAccount.php |

## Questions fréquentes

**Le client voit un montant bloqué sur sa carte alors que la commande est annulée, pourquoi ?**
Le logiciel ne libère pas la réservation. Avec Stripe, elle est rendue automatiquement 7 jours après la commande. Avec un autre prestataire, la durée dépend de lui ou de la banque. Avec Mercado Pago, vérifiez que la carte n'a pas été réellement débitée.

**Quand le client est-il réellement débité ?**
Quand la commande passe à « terminée » : remise faite par le coursier, ou retrait marqué pour l'emporter. Pour une commande à emporter annulée avec le motif « client non présenté », il est débité au moment de l'annulation. Avec Mercado Pago et Pawapay, il est en pratique débité dès la commande. Un client de store qui paie par un lien de paiement est débité tout de suite (src/Controller/PublicController.php, src/Service/MercadopagoManager.php, src/Controller/PawapayController.php).

**Peut-on rembourser une commande en cours ?**
Non, le paiement n'a en général pas encore été débité : il faut annuler la commande. Si le client a été débité dès la commande (Mercado Pago, Pawapay), remboursez-le depuis le compte du prestataire. Si un client de store a payé par un lien de paiement, il est déjà débité : le remboursement est proposé depuis un incident (src/Controller/PublicController.php, src/Controller/Utils/IncidentTrait.php).

**Comment rembourser seulement un plat manquant ?**
Depuis un incident sur la livraison, par un remboursement partiel du paiement par carte. Ce n'est pas possible à l'écran pour une commande à emporter, pour les titres-restaurant, ni avec Paygreen, Mercado Pago ou Pawapay : passez alors par le prestataire de paiement, ou faites un avoir.

**Que change le choix « Marchand » ou « Plateforme » ?**
Pour une commande avec carte cadeau, « Marchand » reprend au restaurant une part proportionnelle au remboursement. Dans les autres cas, le choix est seulement enregistré : la coopérative et le restaurant règlent la différence entre eux.

**Une commande est terminée mais le client n'a pas été débité, que s'est-il passé ?**
Pour une carte, deux causes sont possibles. Soit le prestataire a refusé le débit : l'erreur est notée dans les journaux. Soit, avec Stripe ou Paygreen, la réservation n'était plus valable, par exemple parce qu'elle avait expiré : rien n'est noté (src/Service/PaygreenManager.php, src/MessageHandler/Order/CapturePayment.php, src/Service/StripeManager.php). Le logiciel ne réessaie pas. Il faut le traiter à la main avec le prestataire de paiement.

**Peut-on offrir un geste commercial sans rembourser ?**
Oui, avec un avoir utilisable chez le même restaurant. Pour un client sans compte, le code n'est pas nominatif : toute personne qui le connaît peut l'utiliser.

## Sources
- .env.dist
- config/packages/winzou_state_machine.yaml
- config/services.yaml
- config/services/forms.yml
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx
- js/app/admin/invoicing/components/ExportModalContent.tsx
- src/Api/State/CreateCreditNoteProcessor.php
- src/Api/State/CreatePaymentRefundProcessor.php
- src/Api/State/InvoiceLineItemAmountCalculator.php
- src/Api/State/InvoiceLineItemStateFilter.php
- src/Api/State/InvoiceLineItemsProvider.php
- src/Api/State/OrderRefundProcessor.php
- src/Controller/AdminController.php
- src/Controller/EmbedController.php
- src/Controller/PawapayController.php
- src/Controller/PublicController.php
- src/Controller/StripeController.php
- src/Controller/Utils/IncidentTrait.php
- src/Controller/Utils/RestaurantTrait.php
- src/Entity/Incident/Incident.php
- src/Entity/Refund.php
- src/Entity/RestaurantStripeAccount.php
- src/Entity/Sylius/Order.php
- src/Entity/Sylius/OrderView.php
- src/Entity/Sylius/Payment.php
- src/Form/Checkout/CheckoutPaymentType.php
- src/Form/ContractType.php
- src/Form/RestaurantType.php
- src/Form/StoreType.php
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
- src/Payment/GatewayResolver.php
- src/Scheduler/BaseProvider.php
- src/Serializer/PaymentNormalizer.php
- src/Service/DeliveryOrderManager.php
- src/Service/GiftCard/GiftCardManager.php
- src/Service/GiftCard/GiftCardSettlement.php
- src/Service/GiftCard/OrderTransferReversal.php
- src/Service/MercadopagoManager.php
- src/Service/OrderManager.php
- src/Service/PawapayManager.php
- src/Service/PaygreenManager.php
- src/Service/StripeManager.php
- src/Sylius/OrderProcessing/OrderFeeProcessor.php
- src/Sylius/OrderProcessing/OrderPaymentProcessor.php
- src/Sylius/Payment/MealVoucherPaymentMethods.php
- src/Utils/RestaurantStats.php
- src/Validator/Constraints/IsActivableRestaurantValidator.php
- templates/order/_partials/navbar.html.twig
- templates/order/_partials/payments.html.twig
- templates/order/item.html.twig
- translations/messages.fr.yml

Documentation officielle :
- https://docs.coopcycle.org/en/admin/invoicing/
- https://docs.coopcycle.org/en/food-tech/refunds/
- https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/

Autres sources :
- https://github.com/coopcycle/coopcycle-web/issues/3701
- https://github.com/coopcycle/coopcycle-web/pull/4753
- https://www.mercadopago.com.ar/developers/en/docs/checkout-api-payments/payment-management/make-value-reserve
