# Paiement et remboursement

> Basé sur le commit f54da230c du 2026-12-17.

## En bref
Pour un repas payé par carte, la somme est seulement réservée à la commande. Elle est débitée quand la commande est terminée (remise faite, ou retrait pour l'emporter). En cas d'annulation, rien n'est débité, sauf pour un client non présenté (à emporter).
Un remboursement n'est possible que sur un paiement déjà débité. Seuls les régulateurs et les administrateurs peuvent rembourser.

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Client | Payer par carte, titres-restaurant, carte cadeau ou espèces (si proposé). Ajouter un pourboire (src/Entity/Sylius/Order.php, src/Sylius/OrderProcessing/OrderPaymentProcessor.php). |
| Restaurateur | Aucune action de remboursement. Il voit les commandes remboursées dans ses statistiques (src/Controller/Utils/RestaurantTrait.php). |
| Régulateur, administrateur | Rembourser un paiement (en tout ou en partie) ou une commande entière, en indiquant la partie responsable et un commentaire. Créer un avoir pour un client. Consulter les paiements et remboursements d'une commande (src/Entity/Sylius/Payment.php, src/Entity/Sylius/Order.php). |

## Comment ça marche

1. **Réservation.** À la validation, chaque moyen de paiement est autorisé dans cet ordre : carte cadeau, puis carte bancaire, puis titres-restaurant. Le paiement en espèces n'est pas traité en ligne (src/MessageHandler/Order/Command/CheckoutHandler.php).
2. **Échec du paiement.** Si l'un des moyens échoue, ceux déjà réservés sont libérés : carte cadeau recréditée, réservation carte annulée. Le client peut réessayer. Le créneau « dès que possible » retenu est rendu (src/MessageHandler/Order/Command/CheckoutHandler.php).
3. **Commande gratuite.** Si le total est nul, la commande est validée sans paiement (src/MessageHandler/Order/Command/CheckoutHandler.php).
4. **Débit.** La réservation carte (et les autres paiements en ligne réservés) est débitée quand la commande passe à « terminée ». Pour une livraison, cela arrive quand le coursier termine la remise. Les paiements en espèces sont alors marqués comme payés (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Task/PickOrDrop.php).
5. **Répartition.** Le restaurant reçoit le total moins les frais de plateforme (voir la page Tarification et frais). Le circuit dépend du contrat (src/Service/StripeManager.php) :
   - si **le restaurant paie les frais** de paiement en ligne (réglage par défaut), le paiement est fait directement sur le compte de paiement du restaurant. La coopérative prélève sa commission au passage ;
   - si **la coopérative paie les frais**, le paiement arrive sur le compte de la coopérative, qui transfère au restaurant sa part ;
   - si le restaurant **n'a pas de compte de paiement** relié, le paiement reste sur le compte de la coopérative.
6. **Reçu.** Quand la commande est terminée, le client reçoit un reçu par e-mail s'il est connu du logiciel (src/MessageHandler/Order/SendEmail.php).

> **Non vérifié :** pour un restaurant sans compte de paiement relié, la manière dont la coopérative lui reverse sa part n'est pas dans ce code.

## Règles et cas particuliers

**Débit**
- Si le débit échoue au moment où la commande est terminée, l'erreur est seulement notée dans les journaux. Aucune nouvelle tentative n'est prévue. La commande peut donc être terminée sans que le client ait été débité (src/MessageHandler/Order/CapturePayment.php).
- Le logiciel demande à débiter le montant du paiement enregistré, et seulement s'il reste un montant réservé sur la carte (src/Service/StripeManager.php).
- Annulation avec le motif « client non présenté » (à emporter seulement) : la carte est débitée et la carte cadeau n'est pas recréditée (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/ReleaseGiftCardHold.php).
- Toute autre annulation : aucun débit. La carte cadeau est recréditée et les titres-restaurant annulés (src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CancelEdenredTransaction.php).

> **Non vérifié :** quand une commande est annulée après réservation, la réservation sur la carte n'est pas libérée activement par le code. Elle expire d'elle-même, « environ une semaine » selon un commentaire du code (src/Service/StripeManager.php).

**Commandes multi-restaurants et cartes cadeaux**
- Pour une commande multi-restaurants, ou payée en partie par carte cadeau, le paiement est toujours encaissé sur le compte de la coopérative. Pour la carte cadeau, les restaurants sont payés après coup par transfert (src/Service/StripeManager.php).

**Livraisons de colis (stores)**
- Une livraison commandée par un store n'est pas payée en ligne par défaut. Ses paiements restent « en attente » et le code les décrit comme « facturés plus tard ». Ils ne peuvent donc pas être remboursés depuis le logiciel (src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Task/PickOrDrop.php).
- Un store peut payer en espèces à la livraison si l'installation l'autorise pour tous, ou si l'option est activée pour ce store (src/Service/DeliveryOrderManager.php).

> **Non vérifié :** le circuit de facturation des stores (lignes de facture, export comptable) n'est pas décrit ici. Voir les exports de facturation (src/Entity/Sylius/Order.php, routes de factures).

**Espèces à la livraison**
- Proposé seulement pour une commande d'un seul restaurant, et seulement si l'option est activée pour ce restaurant (src/Entity/Sylius/Order.php).

**Remboursements**
- Seul un paiement déjà débité peut être remboursé. Une commande non terminée ne se rembourse pas : il faut l'annuler (src/MessageHandler/Order/Command/RefundHandler.php, src/Controller/Utils/IncidentTrait.php).
- On peut rembourser une partie d'un paiement, jusqu'au montant pas encore remboursé. Le remboursement partiel est impossible pour les titres-restaurant et pour le prestataire Paygreen : seul le remboursement total est proposé (src/Serializer/PaymentNormalizer.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).
- Si la commande a plusieurs paiements (par exemple carte + carte cadeau), le remboursement rend d'abord l'argent réel, puis la carte cadeau. Chaque paiement ne rend au maximum que ce qu'il a encaissé (src/MessageHandler/Order/Command/RefundHandler.php).
- Un remboursement sur carte cadeau recrédite la carte cadeau, il ne rend pas d'argent (src/Payment/Gateway/GiftCard.php).
- Chaque remboursement enregistre une **partie responsable** : « plateforme » (par défaut) ou « commerçant », et un commentaire (src/Entity/Refund.php, src/Service/OrderManager.php).

**Qui supporte le remboursement**
- Pour une commande payée en partie par carte cadeau (la coopérative a elle-même transféré l'argent au restaurant) :
  - partie responsable « commerçant » : la coopérative reprend au restaurant une part du transfert, proportionnelle au montant remboursé ;
  - partie responsable « plateforme » : le restaurant garde son argent et la coopérative supporte la perte (src/Service/GiftCard/OrderTransferReversal.php).
- Pour un paiement fait directement sur le compte du restaurant, le remboursement est émis depuis ce compte (src/Service/StripeManager.php).

> **Non vérifié :** pour les commandes classiques (sans carte cadeau), le choix de la partie responsable ne déclenche aucun mouvement d'argent dans le code. Il est seulement enregistré. On ne sait pas sur quel solde (restaurant ou coopérative) le prestataire de paiement prend l'argent remboursé, ni si la commission de la coopérative est rendue.

> **Non vérifié :** après un premier remboursement, le code ne semble pas faire passer le statut du paiement à « remboursé » ou « partiellement remboursé ». Le montant remboursé reste visible dans la colonne dédiée (src/MessageHandler/Order/Command/RefundHandler.php). À vérifier sur une instance.

**Avoirs**
- Un régulateur peut créer un avoir : un code promotionnel à usage unique, d'un montant fixe, utilisable par ce client chez le même restaurant (src/Api/State/CreateCreditNoteProcessor.php).
- Les avoirs ne sont pas encore prévus pour les clients sans compte (src/Api/State/CreateCreditNoteProcessor.php).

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
La réservation n'est pas libérée par le logiciel. Elle disparaît quand elle expire chez la banque ou le prestataire (environ une semaine selon le code).

**Quand le client est-il réellement débité ?**
Quand la commande passe à « terminée » : remise faite par le coursier, ou retrait marqué pour l'emporter.

**Peut-on rembourser une commande en cours ?**
Non, le paiement n'a pas encore été débité. Il faut annuler la commande.

**Comment rembourser seulement un plat manquant ?**
Par un remboursement partiel du paiement carte, depuis l'incident ou la commande. Ce n'est pas possible pour les titres-restaurant ni avec Paygreen.

**Que change le choix « plateforme » ou « commerçant » ?**
Pour une commande avec carte cadeau, « commerçant » reprend la part du restaurant. Dans les autres cas, le choix est enregistré mais le code n'en tire aucun effet automatique.

**Une commande est terminée mais le client n'a pas été débité, que s'est-il passé ?**
Le débit a probablement échoué (réservation expirée par exemple). Le logiciel ne réessaie pas. Il faut le traiter à la main avec le prestataire de paiement.

**Peut-on offrir un geste commercial sans rembourser ?**
Oui, avec un avoir (code à usage unique chez le même restaurant), pour un client qui a un compte.

## Sources
- config/packages/winzou_state_machine.yaml
- config/services.yaml
- config/services/forms.yml
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx
- src/Api/State/CreateCreditNoteProcessor.php
- src/Api/State/CreatePaymentRefundProcessor.php
- src/Api/State/OrderRefundProcessor.php
- src/Controller/Utils/IncidentTrait.php
- src/Controller/Utils/RestaurantTrait.php
- src/Entity/Refund.php
- src/Entity/RestaurantStripeAccount.php
- src/Entity/Sylius/Order.php
- src/Entity/Sylius/Payment.php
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
- src/Payment/GatewayResolver.php
- src/Serializer/PaymentNormalizer.php
- src/Service/DeliveryOrderManager.php
- src/Service/GiftCard/OrderTransferReversal.php
- src/Service/OrderManager.php
- src/Service/StripeManager.php
- src/Sylius/OrderProcessing/OrderPaymentProcessor.php
