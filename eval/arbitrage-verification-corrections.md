# Arbitrage de la vérification des corrections

Date : 24/12/2026. Rapport arbitré : `verification-corrections.md` (commit `0495a21`).

## Résultat

- 26 affirmations : 19 exactes, 6 incomplètes, **0 fausse**, 1 invérifiable déjà signalée « Non vérifié » dans la page 50.
- Les 6 alertes sont confirmées dans le code. Aucune rejetée. Les 6 affirmations sont complétées.
- Les textes viennent en grande partie du rapport indépendant. Claude les a confrontés au code et aux cas contraires avant de les appliquer.
- Points 7 à 9 : précision facultative du rapport, phrases voisines à accorder, sources à améliorer.

## Corrections

| N° | Page | Ancien texte | Nouveau texte |
|---|---|---|---|
| 1 | 10-commandes-et-annulation.md | sinon chez le prestataire de paiement, ou en rendant l'argent directement pour des espèces (voir la page Paiement et remboursement). | sinon chez le prestataire de paiement, ou en rendant l'argent directement pour des espèces. La part payée par carte cadeau est recréditée sur la carte cadeau, pas rendue en argent. Pour une livraison de store que le client n'a pas payée en ligne, il n'y a rien à rembourser dans le logiciel : corrigez le prix ou la facture (voir la page Paiement et remboursement). |
| 2 | 30-paiement-et-remboursement.md | La coopérative avance donc cet argent (src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardSettlement.php). | La coopérative avance donc cet argent. Pour une commande à emporter, si le restaurant a encaissé lui-même les espèces, il touche deux fois cette part : récupérez-la auprès de lui. Si la commande est annulée avec le motif « client non présenté », le transfert complet part quand même, alors que personne n'a reçu les espèces (src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardSettlement.php, src/MessageHandler/Order/CapturePayment.php). |
| 3 | 30-paiement-et-remboursement.md | la carte passe par Stripe, et seuls les titres-restaurant passent par Paygreen (src/Payment/GatewayResolver.php). | la carte passe par Stripe. Passent alors par Paygreen : Conecs, Swile et Restoflash, ainsi qu'Apple Pay et Google Pay, que le site ne propose pas avec Paygreen, mais que l'application propose si la boutique Paygreen du restaurant les a activés. Le logiciel les enregistre comme une carte. Edenred a son propre circuit (src/Payment/GatewayResolver.php, src/Action/Order/PaymentMethods.php, src/Payment/Gateway.php). |
| 3 | 30-paiement-et-remboursement.md | \| Client \| Payer par carte, titres-restaurant (Edenred, Conecs, Swile, Restoflash), carte cadeau ou espèces, | \| Client \| Payer par carte (ou Apple Pay et Google Pay dans l'application, avec Paygreen), titres-restaurant (Edenred, Conecs, Swile, Restoflash), carte cadeau ou espèces, |
| 3 | 30-paiement-et-remboursement.md | tout paiement passé par Paygreen** (carte, Conecs, Swile, Restoflash) | tout paiement passé par Paygreen** (carte, Apple Pay, Google Pay, Conecs, Swile, Restoflash) |
| 4 | 30-paiement-et-remboursement.md | Avec Mercado Pago ou Pawapay, aucun transfert ne part : la coopérative garde tout et règle les restaurants à la main. | Avec Mercado Pago, aucun transfert ne part : la coopérative garde tout et règle les restaurants à la main. **Non vérifié :** avec Pawapay, une commande multi-restaurants ne semble pas pouvoir être payée. D'après le code, la page de paiement tombe en erreur (src/Form/Checkout/CheckoutPaymentType.php). |
| 5 | 30-paiement-et-remboursement.md | Ses frais ne sont pas dans le fichier Odoo : réclamez-les à part. | Ses frais ne sont pas dans le fichier Odoo. S'ils ont été prélevés au moment du paiement, il n'y a rien à faire. Sinon, réglez-les à part. Si le restaurant a encaissé l'argent (espèces au retrait), réclamez-les-lui. Si la coopérative a encaissé l'argent (espèces remises au coursier, carte sans compte relié, Pawapay), retenez-les sur la somme que vous lui versez : ne les réclamez pas en plus. |
| 6 | 30-paiement-et-remboursement.md | À l'inverse, une commande multi-restaurants y figure sans nom de client, avec son montant total à facturer, même si elle est déjà payée : vérifiez ces lignes avant de facturer (src/Api/State/InvoiceLineItemAmountCalculator.php, | À l'inverse, une commande multi-restaurants entre dans le fichier Odoo si l'un de ses restaurants est coché, avec son montant total à facturer, même si elle est déjà payée. Sa ligne n'a ni nom de client, ni libellé, ni numéro de commande. Pour l'écarter, choisissez le statut de facturation « À facturer » avant de télécharger. **Non vérifié :** l'effet du nom vide sur le téléchargement au format Odoo (src/Api/Filter/OrderOrganizationFilter.php, src/Api/Filter/OrderSettlementFilter.php, src/Api/Dto/InvoiceLineItem.php, src/Api/State/InvoiceLineItemAmountCalculator.php, |
| 7 | 50-dispatch-et-creneaux.md | avec Paygreen sur le site, ce refus ne s'applique pas. On ne sait pas, | avec Paygreen sur le site, ce refus ne s'applique pas, et la somme est déjà au moins réservée. On ne sait pas, |
| 8 | 10-commandes-et-annulation.md | le premier créneau disponible est réservé avant le paiement. | le premier créneau disponible est réservé au moment où la commande est validée. |
| 8 | 30-paiement-et-remboursement.md | Le paiement en espèces n'est pas traité en ligne (src/MessageHandler/Order/Command/CheckoutHandler.php). | Le paiement en espèces n'est pas traité en ligne. En général, la carte est déjà réservée ou débitée juste avant cette étape : c'est le cas avec Stripe, Paygreen et Pawapay, et avec Mercado Pago dans l'application (src/MessageHandler/Order/Command/CheckoutHandler.php, src/Service/StripeManager.php, src/Action/Order/Pay.php). |
| 8 | 30-paiement-et-remboursement.md | Avec Mercado Pago, le logiciel n'annule pas le paiement par carte (src/MessageHandler/Order/Command/CheckoutHandler.php). | Avec Mercado Pago, le logiciel n'annule pas le paiement par carte. Si le refus vient de l'absence de créneau, rien n'est libéré (voir la page Dispatch et créneaux) (src/MessageHandler/Order/Command/CheckoutHandler.php). |
| 9 | 50-dispatch-et-creneaux.md | (src/Spreadsheet/TaskSpreadsheetParser.php, src/Spreadsheet/DeliverySpreadsheetParser.php) | (src/Import/TaskImportHandler.php, src/Import/DeliveryImportHandler.php, src/Doctrine/EventSubscriber/TourSubscriber.php) |
| 9 | 50-dispatch-et-creneaux.md | mais ce calcul n'affecte aucune tâche (src/Service/RouteOptimizer.php). | mais ce calcul n'affecte aucune tâche (src/Service/RouteOptimizer.php). **Écart avec la doc officielle :** elle dit que créer des tâches isolées est obsolète, mais le tableau de dispatch propose toujours l'import de tâches ([Dispatch dashboard](https://docs.coopcycle.org/en/web/admin/dashboard/), js/app/dashboard/components/Navbar.js). |
| 9 | 20-tarification-et-frais.md | il vaut 0 pour un colis (src/ExpressionLanguage/ExpressionLanguage.php, | il vaut 0 pour un colis (js/app/delivery/pricing/components/RulePickerLine/RulePickerTypeSelect.js, src/ExpressionLanguage/ExpressionLanguage.php, |
| 9 | 20-tarification-et-frais.md | dont les commandes seront créées à 0 € (src/Controller/Utils/StoreTrait.php). | dont les commandes seront créées à 0 € (src/Controller/Utils/StoreTrait.php, src/Pricing/PricingManager.php). |

## Contrôle dans l'application et la doc officielle

Les textes ci-dessus ont été confrontés à coopcycle-app (0de4b88) et à la doc officielle. Un écart trouvé : l'écran de paiement Mercado Pago de l'application est désactivé (coopcycle-app : src/navigation/checkout/Payment.tsx).

| N° | Page | Ancien texte | Nouveau texte |
|---|---|---|---|
| 10 | 30-paiement-et-remboursement.md | c'est le cas avec Stripe, Paygreen et Pawapay, et avec Mercado Pago dans l'application ( | c'est le cas avec Stripe, Paygreen et Pawapay ( |
| 10 | 30-paiement-et-remboursement.md | les frais de plateforme sont prélevés au passage (src/Service/MercadopagoManager.php) ; | les frais de plateforme sont prélevés au passage. Dans l'application, l'écran de paiement Mercado Pago est désactivé : ce paiement ne passe que par le site (src/Service/MercadopagoManager.php ; coopcycle-app : src/navigation/checkout/Payment.tsx) ; |
| 10 | 50-dispatch-et-creneaux.md | Avec Pawapay, ou Mercado Pago dans l'application, le client est déjà débité : remboursez-le chez le prestataire. | Avec Pawapay, le client est déjà débité : remboursez-le chez le prestataire. Avec Mercado Pago, sur le site, rien n'est encore débité à ce stade. |
| 10 | 30-paiement-et-remboursement.md | Edenred a son propre circuit (src/Payment/GatewayResolver.php, src/Action/Order/PaymentMethods.php, src/Payment/Gateway.php) | Edenred a son propre circuit (src/Payment/GatewayResolver.php, src/Action/Order/PaymentMethods.php, src/Payment/Gateway.php ; coopcycle-app : src/navigation/checkout/Payment.tsx) |

## Cohérence entre les 6 pages

Les 6 pages ont été relues en entier face aux textes modifiés. Cinq passages ont été accordés.

| N° | Page | Ancien texte | Nouveau texte |
|---|---|---|---|
| 11 | 30-paiement-et-remboursement.md | Une commande en cours s'annule, elle ne se rembourse pas ( | Une commande en cours s'annule, elle ne se rembourse pas. Exception : une livraison de store payée par un lien de paiement est déjà débitée, elle peut donc être remboursée avant d'être terminée ( |
| 12 | 30-paiement-et-remboursement.md | En général, la carte est déjà réservée ou débitée juste avant cette étape : | En général, la somme est déjà réservée ou débitée juste avant cette étape : |
| 13 | 30-paiement-et-remboursement.md | Le logiciel les enregistre comme une carte. Edenred | Le logiciel enregistre Apple Pay et Google Pay comme une carte. Edenred |
| 14 | 30-paiement-et-remboursement.md | S'ils ont été prélevés au moment du paiement, il n'y a rien à faire. | S'ils ont déjà été prélevés, au paiement ou lors du transfert au restaurant, il n'y a rien à faire. |
| 15 | 40-livraison-et-incidents.md | en scannant un colis (src/Entity/Listener/DeliveryListener.php, src/Controller/BarcodeController.php). | en scannant un colis. Une tâche peut enfin arriver déjà affectée, par un import ou par un logiciel relié par l'API (src/Entity/Listener/DeliveryListener.php, src/Controller/BarcodeController.php, src/Import/TaskImportHandler.php, src/Api/State/DeliveryProcessor.php). |
