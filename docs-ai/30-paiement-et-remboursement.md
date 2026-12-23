# Paiement et remboursement

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Pour un repas payé par carte, la somme est réservée à la commande, puis débitée quand la commande est terminée (remise faite, ou retrait pour l'emporter). En cas d'annulation, rien n'est débité, sauf pour un client non présenté (à emporter). Exception : avec Mercado Pago, toutes les cartes sont en pratique débitées dès la commande (src/Service/MercadopagoManager.php).
Un remboursement n'est possible que sur un paiement déjà débité. Seuls les régulateurs et les administrateurs peuvent rembourser.

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Client | Payer par carte, titres-restaurant (Edenred, Conecs, Swile, Restoflash), carte cadeau ou espèces, selon ce qui est proposé. Ajouter un pourboire (src/Entity/Sylius/Order.php, src/Sylius/Payment/MealVoucherPaymentMethods.php, src/Sylius/OrderProcessing/OrderPaymentProcessor.php). |
| Restaurateur | Aucune action de remboursement. Il voit les commandes remboursées dans ses statistiques (src/Controller/Utils/RestaurantTrait.php). |
| Régulateur, administrateur | Rembourser un paiement (en tout ou en partie) ou une commande entière, en indiquant la partie responsable et un commentaire. Créer un avoir pour un client. Consulter les paiements et remboursements d'une commande (src/Entity/Sylius/Payment.php, src/Entity/Sylius/Order.php). |

## Comment ça marche

1. **Réservation.** À la validation, chaque moyen de paiement est autorisé dans cet ordre : carte cadeau, puis carte bancaire, puis titres-restaurant. Le paiement en espèces n'est pas traité en ligne (src/MessageHandler/Order/Command/CheckoutHandler.php).
2. **Échec du paiement.** Si l'un des moyens échoue, ceux déjà réservés sont libérés : carte cadeau recréditée, réservation carte annulée avec Stripe seulement. Avec Mercado Pago, le logiciel n'annule pas le paiement par carte (src/MessageHandler/Order/Command/CheckoutHandler.php). Le client peut réessayer. Le créneau « dès que possible » retenu est rendu (src/MessageHandler/Order/Command/CheckoutHandler.php).
3. **Commande gratuite.** Si le total est nul, la commande est validée sans paiement (src/MessageHandler/Order/Command/CheckoutHandler.php).
4. **Débit.** La réservation carte (et les autres paiements en ligne réservés) est débitée quand la commande passe à « terminée ». Pour une livraison, cela arrive quand le coursier termine la remise. Les paiements en espèces sont alors marqués comme payés. Exception : une carte débitée dès la commande avec Mercado Pago (voir plus bas) (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Task/PickOrDrop.php).
5. **Répartition.** Le restaurant reçoit le total moins les frais de plateforme (voir la page Tarification et frais). Le circuit dépend du contrat (src/Service/StripeManager.php) :
   - si **le restaurant paie les frais** de paiement en ligne (réglage par défaut), le paiement est fait directement sur le compte de paiement du restaurant. La coopérative prélève sa commission au passage ;
   - si **la coopérative paie les frais**, le paiement arrive sur le compte de la coopérative, qui transfère au restaurant sa part ;
   - si le restaurant **n'a pas de compte de paiement** relié, le paiement reste sur le compte de la coopérative ;
   - la part payée en **titres-restaurant** ne suit pas ce circuit : le restaurant l'encaisse directement (voir plus bas).
6. **Reçu.** Quand la commande est terminée, le client reçoit un reçu par e-mail s'il est connu du logiciel (src/MessageHandler/Order/SendEmail.php).

**Restaurant sans compte de paiement relié : le logiciel ne lui reverse pas sa part, cela se règle en dehors.** L'argent reste sur le compte de la coopérative, et rien ne le signale sur la commande (src/Service/StripeManager.php, templates/order/item.html.twig). La colonne « Revenu net » de l'export des commandes aide à calculer la somme due (src/Utils/RestaurantStats.php). Exception : pour une commande payée en partie par carte cadeau, le transfert est retenté chaque heure ; il part donc une fois le compte relié (src/Service/GiftCard/GiftCardSettlement.php, src/Scheduler/BaseProvider.php). Recherche faite dans src/ et la doc officielle.

## Règles et cas particuliers

**Débit**
- Si le débit échoue au moment où la commande est terminée, l'erreur est seulement notée dans les journaux. Aucune nouvelle tentative n'est prévue. La commande peut donc être terminée, et le paiement affiché « débité », sans que le client l'ait été (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php).
- Avec Stripe, le logiciel demande à débiter le montant du paiement enregistré, et seulement s'il reste un montant réservé sur la carte (src/Service/StripeManager.php).
- Annulation avec le motif « client non présenté » (à emporter seulement) : la carte est débitée et la carte cadeau n'est pas recréditée, mais la part Edenred est annulée, comme pour les autres annulations (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CancelEdenredTransaction.php).
- Toute autre annulation : aucun débit, sauf carte déjà débitée avec Mercado Pago. La carte cadeau est recréditée et la part Edenred annulée (src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CancelEdenredTransaction.php).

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
- En cas d'annulation ou de refus, seule la part Edenred est annulée par le logiciel. Pour Conecs, Swile et Restoflash, rien n'est envoyé au prestataire (src/MessageHandler/Order/CancelEdenredTransaction.php, src/Service/PaygreenManager.php).

**Commandes multi-restaurants et cartes cadeaux**
- Pour une commande multi-restaurants, ou payée en partie par carte cadeau, le paiement est toujours encaissé sur le compte de la coopérative. Pour la carte cadeau, les restaurants sont payés après coup par transfert (src/Service/StripeManager.php).

**Livraisons de colis (stores)**
- Une livraison commandée par un store n'est pas payée en ligne par défaut. Ses paiements restent « en attente » et le code les décrit comme « facturés plus tard ». Ils ne peuvent donc pas être remboursés depuis le logiciel (src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Task/PickOrDrop.php).
- Un store peut payer en espèces à la livraison si l'installation l'autorise pour tous, ou si l'option est activée pour ce store (src/Service/DeliveryOrderManager.php).

- La facture se fait hors du logiciel. Un administrateur ouvre la page « Facturation », choisit la période, actualise, vérifie les prix, puis télécharge un fichier standard ou au format Odoo. Les commandes encore « nouvelles » ou « acceptées » sont exclues (src/Api/State/InvoiceLineItemsProvider.php, js/app/admin/invoicing/components/ExportModalContent.tsx).
- Vers Odoo, seuls les prix hors taxes comptent. Évitez de changer un prix après l'export : la facture et l'historique ne correspondraient plus ([doc officielle, Invoicing](https://docs.coopcycle.org/en/admin/invoicing/)).

**Espèces à la livraison**
- Si les espèces sont activées pour toute l'installation, elles sont proposées pour toutes les commandes. Sinon, elles le sont seulement pour une commande d'un seul restaurant où l'option est activée (src/Form/Checkout/CheckoutPaymentType.php, src/Entity/Sylius/Order.php).
- C'est valable en livraison comme à emporter. À l'écran, le libellé est « Contre remboursement » (translations/messages.fr.yml).

**Remboursements**
- Seul un paiement déjà débité peut être remboursé. Une commande non terminée ne se rembourse pas : il faut l'annuler (src/MessageHandler/Order/Command/RefundHandler.php, src/Controller/Utils/IncidentTrait.php).
- On peut rembourser une partie d'un paiement, jusqu'au montant pas encore remboursé. Le remboursement partiel est impossible pour les titres-restaurant et pour le prestataire Paygreen : seul le remboursement total est proposé. Aucun remboursement n'est possible avec Mercado Pago (src/Payment/Gateway/MercadoPago.php, src/Serializer/PaymentNormalizer.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).
- Si la commande a plusieurs paiements (par exemple carte + carte cadeau), le remboursement rend d'abord l'argent réel, puis la carte cadeau. Chaque paiement ne rend au maximum que ce qu'il a encaissé (src/MessageHandler/Order/Command/RefundHandler.php).
- Un remboursement sur carte cadeau recrédite la carte cadeau, il ne rend pas d'argent (src/Payment/Gateway/GiftCard.php).
- Chaque remboursement enregistre une **partie responsable** : « plateforme » (par défaut) ou « commerçant », et un commentaire (src/Entity/Refund.php, src/Service/OrderManager.php).

**Qui supporte le remboursement**
- Pour une commande payée en partie par carte cadeau (la coopérative a elle-même transféré l'argent au restaurant) :
  - partie responsable « commerçant » : la coopérative reprend au restaurant une part du transfert, proportionnelle au montant remboursé ;
  - partie responsable « plateforme » : le restaurant garde son argent et la coopérative supporte la perte (src/Service/GiftCard/OrderTransferReversal.php).
- Pour une commande classique payée avec Stripe, sans carte cadeau, l'argent part du compte qui a encaissé (src/Service/StripeManager.php) :
  - le **compte du restaurant**, si c'est lui qui paie les frais de paiement en ligne (réglage par défaut) ;
  - le **compte de la coopérative**, si c'est elle qui paie ces frais, si la commande est multi-restaurants, ou si le restaurant n'a pas de compte relié. Le logiciel ne reprend pas la part déjà transférée au restaurant.
- Dans ce cas classique, la partie responsable est **seulement enregistrée** : le logiciel ne déplace pas d'argent entre la coopérative et le restaurant, et ne rend pas la commission. C'est à régler entre la coopérative et le restaurant. Si l'argent est parti du compte du restaurant et que la coopérative est responsable, elle lui doit le montant remboursé. Si le commerçant est responsable, la coopérative lui doit quand même les frais de livraison, sauf accord contraire. Stripe peut facturer des frais par remboursement ([doc officielle, Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)).
- **Écart avec la doc officielle :** elle dit que l'argent part toujours du compte Stripe du restaurant ([Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)). Dans le logiciel, cela dépend du contrat, comme indiqué ci-dessus.

**Après un remboursement**
- Le statut du paiement **reste « débité »** : il ne passe pas à « remboursé », même pour un remboursement total (src/MessageHandler/Order/Command/RefundHandler.php). Pour savoir si une commande a été remboursée, regardez le « montant remboursé » sur la commande, ou Statistiques → Remboursements ([doc officielle, Refunds](https://docs.coopcycle.org/en/food-tech/refunds/)).

**Avoirs**
- Un régulateur peut créer un avoir : un code promotionnel d'un montant fixe, utilisable chez le même restaurant (src/Api/State/CreateCreditNoteProcessor.php).
- Client **avec compte** : le code est réservé à ce client, une seule fois.
- Client **sans compte** : le code est créé, mais n'est réservé à personne. N'importe quel client qui le connaît peut l'utiliser une fois, sans limite au total ni date d'expiration. Ne le diffusez pas (src/Api/State/CreateCreditNoteProcessor.php).

## Ce qui dépend de votre coopérative

| Réglage | Où | Source |
|---|---|---|
| Prestataire de paiement par carte (Stripe, MercadoPago, Paygreen, Pawapay selon le pays) | Installation | src/Payment/Gateway.php, src/Payment/GatewayResolver.php |
| Mode test ou réel du paiement | Réglages | src/Service/StripeManager.php |
| Qui paie les frais de paiement en ligne | Contrat du restaurant | src/Form/ContractType.php |
| Paiement en espèces : activé pour tous, ou au choix par restaurant ou store | Installation, puis fiche restaurant ou store | config/services.yaml, config/services/forms.yml, src/Form/RestaurantType.php, src/Form/StoreType.php |
| Compte de paiement relié par restaurant | Fiche restaurant | src/Entity/RestaurantStripeAccount.php |

## Questions fréquentes

**Le client voit un montant bloqué sur sa carte alors que la commande est annulée, pourquoi ?**
Le logiciel ne libère pas la réservation. Avec Stripe, elle est rendue automatiquement 7 jours après la commande. Avec un autre prestataire, la durée dépend de lui ou de la banque. Avec Mercado Pago, vérifiez que la carte n'a pas été réellement débitée.

**Quand le client est-il réellement débité ?**
Quand la commande passe à « terminée » : remise faite par le coursier, ou retrait marqué pour l'emporter. Avec Mercado Pago, toutes les cartes sont en pratique débitées dès la commande (src/Service/MercadopagoManager.php).

**Peut-on rembourser une commande en cours ?**
Non, le paiement n'a en général pas encore été débité : il faut annuler la commande. Si la carte a été débitée dès la commande (Mercado Pago), remboursez depuis Mercado Pago.

**Comment rembourser seulement un plat manquant ?**
Par un remboursement partiel du paiement carte, depuis l'incident ou la commande. Ce n'est pas possible pour les titres-restaurant, ni avec Paygreen ou Mercado Pago.

**Que change le choix « plateforme » ou « commerçant » ?**
Pour une commande avec carte cadeau, « commerçant » reprend la part du restaurant. Dans les autres cas, le choix est seulement enregistré : la coopérative et le restaurant règlent la différence entre eux.

**Une commande est terminée mais le client n'a pas été débité, que s'est-il passé ?**
Pour une carte, deux causes sont possibles. Soit le prestataire a refusé le débit : l'erreur est notée dans les journaux. Soit, avec Stripe, il ne restait plus rien de réservé, par exemple parce que la réservation avait expiré : rien n'est noté (src/MessageHandler/Order/CapturePayment.php, src/Service/StripeManager.php). Le logiciel ne réessaie pas. Il faut le traiter à la main avec le prestataire de paiement.

**Peut-on offrir un geste commercial sans rembourser ?**
Oui, avec un avoir utilisable chez le même restaurant. Pour un client sans compte, le code n'est pas nominatif : toute personne qui le connaît peut l'utiliser.

## Sources
- config/packages/winzou_state_machine.yaml
- config/services.yaml
- config/services/forms.yml
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx
- js/app/admin/invoicing/components/ExportModalContent.tsx
- src/Api/State/CreateCreditNoteProcessor.php
- src/Api/State/CreatePaymentRefundProcessor.php
- src/Api/State/InvoiceLineItemsProvider.php
- src/Api/State/OrderRefundProcessor.php
- src/Controller/Utils/IncidentTrait.php
- src/Controller/Utils/RestaurantTrait.php
- src/Entity/Refund.php
- src/Entity/RestaurantStripeAccount.php
- src/Entity/Sylius/Order.php
- src/Entity/Sylius/Payment.php
- src/Form/Checkout/CheckoutPaymentType.php
- src/Form/ContractType.php
- src/Form/RestaurantType.php
- src/Form/StoreType.php
- src/MessageHandler/Order/CancelEdenredTransaction.php
- src/MessageHandler/Order/CapturePayment.php
- src/MessageHandler/Order/Command/CheckoutHandler.php
- src/MessageHandler/Order/Command/RefundHandler.php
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
- src/Service/GiftCard/GiftCardSettlement.php
- src/Service/GiftCard/OrderTransferReversal.php
- src/Service/MercadopagoManager.php
- src/Service/OrderManager.php
- src/Service/PaygreenManager.php
- src/Service/StripeManager.php
- src/Sylius/OrderProcessing/OrderPaymentProcessor.php
- src/Sylius/Payment/MealVoucherPaymentMethods.php
- src/Utils/RestaurantStats.php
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
