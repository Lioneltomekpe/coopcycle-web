# Vérification des corrections (a57d0d7 → 637089c78)

Relecture indépendante des phrases ajoutées ou modifiées dans `docs-ai/`. Aucune page n'a été modifiée.

**Résultat : 26 affirmations vérifiées. 19 exactes, 6 incomplètes, 0 fausse, 1 invérifiable sans test.** Les 6 incomplètes concernent toutes l'argent.

**Méthode.** Lecture du code du dépôt, de `coopcycle-app` (0de4b8859) et de `coopcycle-docs` (e3dcfe7, 8 décembre 2026). Rien n'a été exécuté : les dépendances PHP ne sont pas installées. La doc officielle a été consultée dans sa copie locale, pas sur le site. Les pages sur l'argent, les prix, les commandes, les promotions, les hubs, les récurrences, les imports et les incidents ont été lues ; le reste a été parcouru par mots-clés.

**Contradictions entre les 6 pages.** Les 6 pages ont été relues en entier face aux 26 affirmations. Aucune affirmation corrigée n'est contredite de front. Cinq lignes s'accordent mal avec une autre partie des pages :

- page 30, lignes 23 et 67 : voir les problèmes 2 et 5 ;
- page 10, ligne 22, et page 30, lignes 19 et 20 : voir « Phrases non modifiées à accorder ».

## Tableau de synthèse

« Page:ligne » renvoie à `docs-ai/` au commit 637089c78.

| N° | Page:ligne | Affirmation | Verdict | Argent | Preuve principale |
|---|---|---|---|---|---|
| 1 | 10:22 | Sans créneau, le paiement est « en principe » refusé, mais l'argent peut déjà être bloqué ou pris | Exacte | Oui | src/MessageHandler/Order/Command/CheckoutHandler.php:55-68 ; src/Controller/StripeController.php:556-560 ; src/Service/StripeManager.php:178-189 (réservation confirmée avant la validation de la commande) |
| 2 | 10:41 | « Terminée » débite aussi la part Edenred | Exacte | Oui | src/MessageHandler/Order/CapturePayment.php:42-53 ; src/Payment/Gateway.php:34-37 ; src/Payment/Gateway/Edenred.php:21-25 ; js/app/foodtech/dashboard/components/ModalContent.js:44-48, 238-254 |
| 3 | 10:109 | Même règle dans la FAQ ; le motif « non présenté » n'existe pas pour une commande livrée | Exacte | Oui | Mêmes preuves ; src/MessageHandler/Order/Command/CancelOrderHandler.php (contrôle `CANCEL_REASON_NO_SHOW`) |
| 4 | 10:115 | Commande déjà livrée : remboursement par incident, sinon chez le prestataire, ou en direct pour des espèces | **Incomplète** (problème 1) | Oui | src/Controller/Utils/IncidentTrait.php:48 ; src/Payment/Gateway/GiftCard.php:71-80 |
| 5 | 20:31 | Paiement « tout en espèces » : le logiciel ne verse et ne prélève rien | Exacte | Oui | src/MessageHandler/Order/CapturePayment.php:42-49 |
| 6 | 20:39 | « Type de vélo » et « Dépôt au pas de la porte » sont « Obsolète », sauf dans les « Règles héritées » | Exacte | Non | js/app/components/pricing-rule-set-form/components/RulePickerLine/RulePickerTypeSelect.tsx:16-17, 38-39, 56-57 ; doc officielle, pricing_rule.md:46-47 |
| 7 | 20:48 | Palier : 0 € jusqu'au seuil inclus, mais la règle compte comme trouvée ; avec ou sans incident | Exacte | Oui | src/ExpressionLanguage/PriceRangeExpressionLanguageProvider.php:34-46 ; src/Pricing/PriceCalculationVisitor.php:190-201 |
| 8 | 20:60 | L'écran des récurrences ne signale que celles où aucune règle ne donne de prix | Exacte | Oui | src/Controller/Utils/StoreTrait.php:868-872 ; src/Pricing/PricingManager.php:140-151 |
| 9 | 20:115 | Causes d'une livraison à 0 €, avec ou sans incident | Exacte | Oui | src/Pricing/PricingManager.php:140-159, 236-263 ; src/Pricing/PriceCalculationVisitor.php:100-106 |
| 10 | 20:124 | Une récompense de parrainage est à la charge de la coopérative, jusqu'à ses frais de plateforme | Exacte | Oui | src/Service/Promotion/CustomerRewardCouponFactory.php:67-82 ; src/Service/Referral/ReferralRewardCouponFactory.php:24-50 ; src/Sylius/OrderProcessing/OrderFeeProcessor.php:195-200, 214-236 |
| 11 | 30:23 | Paiement « tout en espèces » : aucun argent déplacé | Exacte | Oui | src/MessageHandler/Order/CapturePayment.php:42-49 |
| 12 | 30:23 | Carte cadeau complétée en espèces : le restaurant reçoit toute sa part, la coopérative avance l'argent | **Incomplète** (problème 2) | Oui | src/Payment/Gateway/GiftCard.php:61-68 ; src/Service/GiftCard/GiftCardSettlement.php:96-122, 158-174 |
| 13 | 30:28 | Pawapay : le logiciel ne reverse rien au restaurant | Exacte | Oui | src/Service/PawapayManager.php:31, 134 (seulement une page de paiement et une lecture) |
| 14 | 30:29 | Paygreen et Stripe : condition pour que la carte passe par Stripe | Exacte | Oui | src/Payment/GatewayResolver.php (`canUseStripeForOrder`) ; src/Payment/StripeAvailability.php (`supportsRestaurant`) |
| 15 | 30:29 | Dans ce cas, « seuls les titres-restaurant passent par Paygreen » | **Incomplète** (problème 3) | Oui | src/Payment/GatewayResolver.php:15-21 ; src/Action/Order/PaymentMethods.php:69-74 |
| 16 | 30:59 | Avec Stripe, multi-restaurants ou carte cadeau : la carte bancaire est encaissée par la coopérative | Exacte | Oui | src/Service/StripeManager.php:37-51, 69-77, 96-116 |
| 17 | 30:60 | Multi-restaurants avec Mercado Pago : aucun transfert ne part | Exacte | Oui | src/Service/MercadopagoManager.php:135-147 ; src/Entity/Sylius/Order.php:828-836 |
| 18 | 30:60 | Même chose avec Pawapay | **Incomplète** (problème 4) | Oui | src/Form/Checkout/CheckoutPaymentType.php:109-110 |
| 19 | 30:67 | Un repas d'un seul restaurant, sans titre-restaurant, est considéré comme réglé : réclamer les frais à part | **Incomplète** (problème 5) | Oui | src/Api/State/InvoiceLineItemAmountCalculator.php:45-62 ; src/Service/StripeManager.php:124-137 |
| 20 | 30:67 | Une commande multi-restaurants figure dans le fichier Odoo sans nom de client, avec son total à facturer | **Incomplète** (problème 6) | Oui | src/Api/State/InvoiceLineItemsProvider.php:211-270 ; src/Api/Filter/OrderOrganizationFilter.php:57-67 |
| 21 | 50:6 | L'import de tâches peut indiquer le coursier | Exacte | Non | src/Spreadsheet/TaskSpreadsheetParser.php:151, 317-325 ; src/Import/TaskImportHandler.php:134-140 |
| 22 | 50:6 | L'import de livraisons peut indiquer une tournée déjà affectée à un coursier | Exacte | Non | src/Import/DeliveryImportHandler.php:137-147 ; src/Doctrine/EventSubscriber/TourSubscriber.php:86-97 |
| 23 | 50:84 | Stripe, ou Paygreen dans l'application : somme réservée ; Mercado Pago dans l'application : client déjà débité | Exacte | Oui | src/Action/Order/Pay.php:108-122, 160-180, 212-224 |
| 24 | 50:84 | Paygreen sur le site : ce refus ne s'applique pas | Exacte | Oui | src/Controller/PaygreenController.php:106-116 ; CheckoutHandler.php:60-61 |
| 25 | 50:84 | Paygreen sur le site : on ne sait pas si la commande est enregistrée | **Invérifiable** sans test (voir plus bas) | Oui | src/MessageHandler/Order/UpdateState.php:141-149 ; src/Entity/Sylius/OrderTimeline.php:133 |
| 26 | 50:112 | Le choix du coursier peut être indiqué dans un import | Exacte | Non | Mêmes preuves que 21 et 22 |

## Problèmes

### 1. Page 10, ligne 115 — remboursement d'une commande déjà livrée (argent)

**Verdict : incomplète.** Deux cas manquent :

- **Livraison d'un store non payée en ligne.** Son paiement reste au statut « Nouveau » : il n'y a rien à rembourser, ni par incident, ni chez un prestataire (src/Controller/Utils/IncidentTrait.php:48). La page 30 (ligne 63) le dit, pas cette réponse.
- **Carte cadeau.** Le remboursement par incident fonctionne, mais il recrédite la carte cadeau : le client ne reçoit pas d'argent (src/Payment/Gateway/GiftCard.php:71-80).

**Texte proposé :**

> Non. Il faut passer par un remboursement : depuis un incident sur la livraison si le moyen de paiement le permet, sinon chez le prestataire de paiement, ou en rendant l'argent directement pour des espèces. La part payée par carte cadeau est recréditée sur la carte cadeau, pas rendue en argent. Pour une livraison de store non payée en ligne, il n'y a rien à rembourser : corrigez le prix ou la facture (voir la page Paiement et remboursement).

### 2. Page 30, ligne 23 — carte cadeau complétée en espèces (argent)

**Verdict : incomplète.** Le mécanisme décrit est juste. Mais « la coopérative avance cet argent » suppose qu'elle récupère ensuite les espèces. Deux cas à emporter le contredisent :

- **Le restaurant encaisse lui-même les espèces au retrait.** Il garde les espèces et reçoit aussi toute sa part par transfert. Le transfert ne tient pas compte des espèces : le contrôle du montant encaissé n'est fait que s'il y a un complément par carte (src/Service/GiftCard/GiftCardSettlement.php:96-114). Les espèces sont bien possibles à emporter (page 30, « Espèces à la livraison »).
- **Le client ne se présente pas.** Avec ce motif, la carte cadeau est débitée et le transfert complet part, alors que personne n'a reçu les espèces (src/MessageHandler/Order/CapturePayment.php:34-53 ; src/Payment/Gateway/GiftCard.php:61-68).

**Texte proposé** (remplace « La coopérative avance donc cet argent ») :

> La coopérative avance donc cet argent. Pour une commande à emporter, si le restaurant a encaissé lui-même les espèces, il est payé deux fois pour cette part : récupérez-la auprès de lui. Si le client ne s'est pas présenté, le transfert complet part quand même, alors que les espèces n'ont pas été reçues.

### 3. Page 30, ligne 29 — « seuls les titres-restaurant passent par Paygreen » (argent)

**Verdict : incomplète.** Apple Pay et Google Pay passent aussi par Paygreen, même si la carte passe par Stripe :

- le code les range parmi les moyens traités seulement par Paygreen (src/Payment/GatewayResolver.php:15-21) ;
- l'API les propose si la boutique Paygreen du restaurant les a activés (src/Action/Order/PaymentMethods.php:69-74) ;
- l'application affiche les moyens que l'API renvoie, puis ouvre la page de paiement Paygreen (coopcycle-app : src/navigation/checkout/Payment.tsx, src/navigation/checkout/components/PaymentMethodPicker.tsx) ;
- le paiement est créé chez Paygreen (src/Sylius/OrderProcessing/OrderPaymentProcessor.php:186-196).

Le site, lui, ne les propose pas (src/Form/Checkout/CheckoutPaymentType.php:77-90). Le paiement est enregistré comme une carte : les frais de plateforme sont donc bien prélevés au passage (src/Service/PaygreenManager.php:136-140). Autre précision : Edenred ne passe pas par Paygreen (src/Payment/Gateway.php:34-37).

**Texte proposé** (fin de la phrase) :

> … la carte passe par Stripe. Passent alors par Paygreen : Conecs, Swile et Restoflash, ainsi qu'Apple Pay et Google Pay, proposés seulement dans l'application (src/Payment/GatewayResolver.php, src/Action/Order/PaymentMethods.php). Edenred a son propre circuit.

### 4. Page 30, ligne 60 — multi-restaurants avec Pawapay (argent)

**Verdict : incomplète.** Il est vrai qu'aucun transfert ne part avec Pawapay. Mais, d'après le code, ce cas ne peut pas se produire sur le site. Le formulaire de paiement appelle `$order->getRestaurant()->isPawapayEnabled()` (src/Form/Checkout/CheckoutPaymentType.php:109-110). Or `getRestaurant()` est vide pour une commande multi-restaurants (src/Entity/Sylius/Order.php:828-836) : la page de paiement doit donc tomber en erreur. L'application ne gère pas Pawapay (aucune mention dans son code).

Erreur déduite de la lecture du code, non reproduite.

**Texte proposé :**

> Avec Mercado Pago, aucun transfert ne part : la coopérative garde tout et règle les restaurants à la main. Avec Pawapay, une commande multi-restaurants ne semble pas pouvoir être payée : d'après le code, la page de paiement tombe en erreur (non testé) (src/Form/Checkout/CheckoutPaymentType.php).

### 5. Page 30, ligne 67 — « Ses frais ne sont pas dans le fichier Odoo : réclamez-les à part » (argent)

**Verdict : incomplète, avec un risque de compter les frais deux fois.** Il est exact que ces commandes sont considérées comme réglées (src/Api/State/InvoiceLineItemAmountCalculator.php:45-62). Mais la consigne ne vaut pas pour tous les cas :

- **Restaurant sans compte Stripe relié, client qui paie par carte.** Tout l'argent est déjà sur le compte de la coopérative (src/Service/StripeManager.php:124-137). La page 30, ligne 33, dit de verser au restaurant sa part, calculée après déduction des frais. Réclamer les frais en plus les compterait deux fois.
- **Paiement ordinaire, frais déjà prélevés.** Lue vite, la phrase semble aussi viser ces commandes.

**Texte proposé** (remplace « Ses frais ne sont pas dans le fichier Odoo : réclamez-les à part ») :

> Ses frais ne sont pas dans le fichier Odoo. S'ils n'ont pas été prélevés, réglez-les à part. Si le restaurant a encaissé l'argent (espèces), réclamez-les-lui. Si la coopérative a encaissé l'argent (espèces, ou carte sans compte relié), retenez-les sur la somme que vous lui versez : ne les réclamez pas en plus.

### 6. Page 30, ligne 67 — commande multi-restaurants dans le fichier Odoo (argent)

**Verdict : incomplète.** Le montant total « à facturer » et l'absence de nom sont exacts. Il manque trois points :

- **La ligne ne permet pas de retrouver la commande.** Le produit et le libellé sont vides aussi, donc le numéro de commande n'apparaît pas (src/Api/State/InvoiceLineItemsProvider.php:211-270). « Vérifiez ces lignes » ne suffit pas.
- **La commande n'y figure pas toujours.** Elle n'a pas de ligne à elle dans le tableau des organisations (src/Api/State/InvoiceLineItemsGroupedByOrganizationProvider.php:116-117), et le téléchargement exige de cocher au moins une organisation (js/app/admin/invoicing/components/OrdersToInvoice/index.tsx:83, 174). Elle entre dans le fichier seulement si l'un de ses restaurants est coché (src/Api/Filter/OrderOrganizationFilter.php:57-67). Le filtre « À facturer » l'exclut (src/Api/Filter/OrderSettlementFilter.php:68-69).
- **Non vérifié :** la colonne du client doit contenir un texte, mais reçoit ici une valeur vide (src/Api/Dto/InvoiceLineItem.php:219-222). Sans test, on ne sait pas si la colonne reste vide ou si le téléchargement Odoo échoue. Aucun test du dépôt ne couvre ce cas (features/invoicing.feature).

**Texte proposé** (remplace « À l'inverse, … avant de facturer ») :

> À l'inverse, une commande multi-restaurants peut y figurer avec son montant total à facturer, même si elle est déjà payée. C'est le cas si l'un de ses restaurants est coché. Sa ligne n'a ni nom de client, ni libellé, ni numéro de commande : supprimez-la avant l'import dans Odoo si la commande est déjà payée. Le filtre « À facturer » écarte ces commandes. **Non vérifié :** l'effet du nom vide sur le téléchargement au format Odoo.

## Affirmation invérifiable

### Page 50, ligne 84 — Paygreen sur le site, sans créneau disponible (argent)

La page dit elle-même « Non vérifié », ce qui est correct. Le code donne des indices, sans permettre de conclure :

- le logiciel journalise une erreur et continue sans créneau (src/MessageHandler/Order/UpdateState.php:141-149) ;
- le calcul des horaires exige ensuite un créneau, et doit échouer s'il n'y en a pas (src/MessageHandler/Order/CalculateTimeline.php:33 ; src/Entity/Sylius/OrderTimeline.php:133). La commande pourrait donc rester à moitié enregistrée ;
- la page de confirmation lit aussi le créneau sans vérifier qu'il existe (src/Controller/OrderController.php:574). Le client pourrait donc voir une erreur alors que sa commande est passée.

Un point est sûr : à ce moment, Paygreen a déjà accepté le paiement (src/Controller/PaygreenController.php:101-104). La page ne le dit pas pour le site.

**Précision proposée** (facultative) :

> **Non vérifié :** avec Paygreen sur le site, ce refus ne s'applique pas, et la somme est déjà au moins réservée. On ne sait pas, sans test, si la commande est enregistrée : vérifiez la commande et le paiement.

**Test à faire :** payer avec Paygreen sur le site une commande « dès que possible », alors que le dernier créneau vient d'expirer. Regarder ensuite la commande, le paiement et les journaux.

## Phrases non modifiées à accorder

Ces phrases n'ont pas été touchées par les corrections, donc elles ne comptent pas dans les 26. Mais elles s'accordent mal avec les affirmations 1 et 23 (argent).

- **Page 10, ligne 22, et page 30, ligne 19 : l'ordre des étapes avec Stripe.** La page 10 dit que le créneau est réservé « avant le paiement ». La page 30 dit que la carte cadeau est autorisée avant la carte bancaire. C'est l'ordre de l'étape finale (src/MessageHandler/Order/Command/CheckoutHandler.php:51-73, 97-100). Mais avec Stripe sur le site, la carte est en général déjà réservée avant cette étape (js/app/components/Payment/stripe.js:303 ; src/Controller/StripeController.php:556 ; src/Service/StripeManager.php:183-187). C'est la raison pour laquelle l'argent peut être bloqué sans commande.
  - Texte proposé, page 10 : « … le premier créneau disponible est réservé au moment de valider la commande. »
  - Texte proposé, page 30 : ajouter « Avec Stripe sur le site, la carte est en général réservée juste avant cette étape. »
- **Page 30, ligne 20 : libération après un échec.** Elle dit que la réservation carte est annulée avec Stripe quand un moyen de paiement échoue. C'est exact, mais pas quand le refus vient de l'absence de créneau : le logiciel s'arrête avant cette libération (CheckoutHandler.php:55-68, comparé à 133-153).
  - Texte proposé : ajouter « Si le refus vient de l'absence de créneau, rien n'est libéré (voir la page Dispatch et créneaux). »

## Comparaison avec la doc officielle

La doc officielle ne contredit aucune des 26 affirmations. Elle ne parle ni de Pawapay, ni de Paygreen, ni des cartes cadeaux, ni du parrainage. Elle cite Edenred, sans décrire le circuit de l'argent (docs/_food_tech/business-accounts.md:9, 52). Ces points reposent donc seulement sur le code. Trois passages sont utiles :

- **Import de tâches (affirmations 21 et 26).** La page Dashboard le barre et dit que créer des tâches isolées est obsolète (docs/_web/admin/dashboard.md:89-91), alors que la page Excel Imports le décrit encore (docs/_package_delivery/excel-imports.md:9). Le logiciel le propose toujours depuis le tableau de dispatch (js/app/dashboard/components/Navbar.js:128). Les affirmations restent exactes ; l'écart pourrait être signalé page 50.
- **Fichier Odoo (affirmation 20).** Le nom du client doit être le même dans CoopCycle et dans Odoo (docs/_admin/invoicing.md:27, 115). Une ligne sans nom risque donc aussi de bloquer l'import dans Odoo. Cela renforce le problème 6.
- **Commandes multi-restaurants (affirmation 16).** Les frais Stripe y sont toujours payés par la coopérative (docs/_food_tech/restaurants/hubs.md:38), ce qui concorde avec un encaissement sur son compte.

## Remarques sur les sources citées

Ces phrases sont exactes, mais leur source peut être améliorée :

- **Page 50, ligne 6 :** src/Spreadsheet/DeliverySpreadsheetParser.php montre seulement la colonne `tour.name`. L'ajout à la tournée est dans src/Import/DeliveryImportHandler.php, et l'affectation au coursier dans src/Doctrine/EventSubscriber/TourSubscriber.php.
- **Page 20, ligne 39 :** aucune source citée ne prouve le classement « Obsolète ». L'écran utilisé est js/app/components/pricing-rule-set-form/components/RulePickerLine/RulePickerTypeSelect.tsx.
- **Page 20, ligne 60 :** le cas du store sans jeu de règles se lit dans src/Pricing/PricingManager.php:140-151.
