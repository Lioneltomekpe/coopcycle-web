# Relecture indépendante des compléments de docs-ai

Périmètre : partie A, lignes ajoutées ou modifiées par `git diff f4dc280 HEAD -- docs-ai` ; partie B, cohérence entre les 6 pages. Vérification par lecture du code du site, de l'application (coopcycle-app) et de la doc officielle (coopcycle-docs). Rien n'a été exécuté : ni site, ni application, ni prestataire de paiement.

## Synthèse

Partie A : une ligne du journal (en fin de rapport) compte pour une affirmation. Les simples références ajoutées sous « Sources » ne sont pas comptées.

| Verdict | Nombre | Dont argent |
|---|---|---|
| Exacte | 61 | 48 |
| Incomplète | 8 | 7 |
| Fausse | 5 | 4 |
| Invérifiable | 1 | 0 |
| **Total** | **75** | **59** |

Ces affirmations incomplètes ou fausses se regroupent en 10 problèmes (A1 à A10), dont 8 sur l'argent. Partie B : 5 incohérences (B1 à B5), toutes liées à l'argent.

## Partie A : problèmes dans les lignes modifiées

**A1. Un prix de 0 € peut être calculé, sans incident** (argent ; 20:48 fausse, 20:115 incomplète)
- 20:48 : « Jusqu'au seuil inclus, la règle vaut 0 […] Si aucune autre règle ne donne de prix, la livraison passe au prix provisoire de 0 €. »
- 20:115 : « Soit le store n'a pas de jeu de règles […]. Soit aucune règle ne donne de prix […] : un incident « Prix à vérifier » doit exister. »
- Code : en dessous du seuil, c'est vrai. À la valeur exactement égale au seuil, la règle rend un prix avec une quantité de 0 : la livraison a un prix calculé de 0 €, sans incident, et le formulaire public l'accepte (PriceRangeExpressionLanguageProvider.php:34-46, ProductVariant.php:124-128, ProductVariantFactory.php:48-60).
- Autres 0 € sans incident, oubliés en 20:115 : une règle par colis quand il y a 0 colis de ce type (PricePerPackageExpressionLanguageProvider.php:18-31), une règle fixe à 0, un pourcentage seul (OnDemandDeliveryProductProcessor.php:279-316).

**A2. Carte cadeau complétée en espèces : le logiciel transfère de l'argent** (argent ; 30:23 fausse, 20:31 incomplète)
- 30:23 : « Pour un paiement en espèces, le logiciel ne déplace aucun argent. » 20:31 : « pour un paiement en espèces, le logiciel ne verse et ne prélève rien. »
- Code : les espèces restent proposées avec une carte cadeau (CheckoutPaymentType.php:119-131). Sans paiement par carte, la fin de la commande lance le transfert au restaurant (Gateway/GiftCard.php:61-68). Le contrôle du montant encaissé est alors sauté (GiftCardSettlement.php:96), et **toute** la part du restaurant est transférée, y compris celle payée en espèces (lignes 116-174). La coopérative avance donc de l'argent qu'elle n'a pas encaissé en ligne.

**A3. Pawapay manque dans la répartition** (argent ; 30:23 incomplète)
- 30:23 : « Le restaurant reçoit le total moins les frais de plateforme […]. Sinon, le circuit dépend du prestataire ». La liste qui suit (30:24 à 30:29) ne cite pas Pawapay, et 30:32 non plus.
- Code : la demande de paiement porte le nom de la coopérative (PawapayManager.php:84-101), et aucun reversement n'existe dans src/ : le seul transfert est celui de Stripe (StripeManager.php:351-375). La part du restaurant est à régler à la main.

**A4. « Terminée » n'équivaut pas à « client non présenté » pour Edenred** (argent ; 10:41 et 10:109 incomplètes)
- 10:41 : « marquez-la « terminée » sur le site : le client est débité aussi ». 10:109 : « Seule la part Edenred est annulée […], ou marquez la commande « terminée ». »
- Code : « terminée » débite aussi la part Edenred (CapturePayment.php:42-60, Gateway/Edenred.php:21-25), alors que « non présenté » l'annule (CancelEdenredTransaction.php:25-52). La différence n'est pas dite.

**A5. Repas multi-restaurants dans « Facturation »** (argent ; 30:66 fausse dans ce cas)
- 30:66 : « un repas sans titre-restaurant est toujours considéré comme réglé ».
- Code : c'est vrai pour un seul restaurant. Une commande multi-restaurants n'a pas de restaurant unique : elle est traitée comme une livraison de store, avec son **total** à facturer, et reste dans le fichier Odoo sans client (InvoiceLineItemsProvider.php:124-129, 188-199 ; InvoiceLineItemAmountCalculator.php:32-43). Risque : facturer une commande déjà payée.

**A6. Libellés inexacts** (hors argent ; 20:39)
- 20:39 : « « Type de véhicule » et « remise à la porte » sont marqués « Obsolète » ».
- Écran : les libellés sont « Type de vélo » et « Dépôt au pas de la porte » (fr.json:195, 198). Dans les « Règles héritées », ils ne portent pas la mention « Obsolète » (RulePickerTypeSelect.js:40-55).

**A7. Récompenses de parrainage oubliées** (argent, mineur ; 20:124 incomplète)
- 20:124 : « La coopérative, […] s'il s'agit d'un avoir, d'une récompense de fidélité ou d'une promotion créée pour toute la plateforme ».
- Code : les récompenses de parrainage suivent la même règle (ReferralRewardCouponFactory.php:26, 40).

**A8. Créneau absent : Paygreen sur le site n'est pas refusé** (argent ; 50:84 fausse dans ce cas)
- 50:84 : « le paiement échoue et la commande n'est pas passée […]. Avec Stripe ou Paygreen, la somme peut rester réservée. »
- Code : au retour de la page Paygreen, les paiements sont déjà « autorisés » (PaygreenController.php:106-116, PaygreenManager.php:208). Le refus ne joue que s'il existe un paiement au statut « panier » (CheckoutHandler.php:60-68) : il est donc sauté, et la commande est validée sans créneau (lignes 84-159 ; UpdateState.php:141-149).
- Limite : la suite du traitement attend un créneau (OrderTimeline.php:133) et devrait provoquer une erreur. L'état final de la commande n'a pas été testé. Dans l'application, la phrase est juste.

**A9. Import de livraisons vers une tournée déjà affectée** (hors argent ; 50:6 incomplète)
- 50:6 : « un import de tâches (mais pas de livraisons) peut indiquer le coursier ».
- Code : le fichier de livraisons n'a pas de colonne coursier, mais il a une colonne « tour.name » (DeliverySpreadsheetParser.php:202). Si cette tournée existe à cette date et est déjà affectée, les tâches vont à son coursier (DeliveryImportHandler.php:133-148, TourSubscriber.php:86-98).

**A10. Paygreen et carte par Stripe sans compte relié** (argent ; 30:28 incomplète)
- 30:28 : « Si le restaurant a aussi un compte Stripe relié, la carte passe par Stripe ».
- Code : c'est aussi le cas sans compte relié si l'installation ne l'exige pas (`STRIPE_CONNECT_REQUIRED=0`) et que Stripe est configuré (StripeAvailability.php:35-53, GatewayResolver.php:64-70, 131-143). L'argent de la carte reste alors à la coopérative.

## Partie B : cohérence entre les pages

**B1. Espèces et carte cadeau**
- 30:23 : « Pour un paiement en espèces, le logiciel ne déplace aucun argent » (de même 20:31).
- 30:58 : « payée en tout ou en partie par carte cadeau […]. Les restaurants reçoivent ensuite leur part par transfert automatique ».
- Juste d'après le code : 30:58 (voir A2).

**B2. Aucun créneau au moment du paiement**
- 10:22 : « S'il n'en reste aucun, le paiement est refusé. »
- 50:84 : « Mais l'argent peut déjà être bloqué ou pris, et le logiciel ne le rend pas. »
- Juste : 50:84, sauf pour Paygreen sur le site (voir A8). L'exception manque en 10:22, qui renvoie à la page Paiement et non à la page Dispatch.

**B3. Edenred et client non présenté**
- 10:41 : « marquez-la « terminée » sur le site : le client est débité aussi ».
- 10:57 : « La part payée avec Edenred est quand même annulée chez Edenred » (de même 30:39).
- Chaque phrase est juste pour sa propre voie, mais 10:41 et 10:109 les présentent comme équivalentes (voir A4).

**B4. Rembourser une commande livrée**
- 10:115 : « Il faut passer par un remboursement, depuis un incident sur la livraison ».
- 30:79 : « Ce qui ne se rembourse pas depuis les écrans du logiciel » : Edenred, Paygreen, Mercado Pago, Pawapay, espèces (30:80 à 30:83).
- Juste : 30:79 à 30:83 (Payment/Gateway.php, Gateway/MercadoPago.php). 10:115 renvoie bien à la page Paiement, mais sa phrase est trop générale.

**B5. Récurrences signalées à l'écran** (mineur)
- 20:60 : « L'écran des récurrences ne signale que celles où aucune règle ne correspond. »
- 20:115 : « aucune règle ne donne de prix (aucune ne correspond, ou seulement une règle par palier sous son seuil) ».
- Juste : la formule de 20:115. L'écran signale les deux cas, car il réagit à l'absence de prix (StoreTrait.php:865-872, DeliveryOrderManager.php:61-63).

**Examiné sans incohérence :** débit et statut des paiements (hors cas ci-dessus), remboursement depuis un incident, prix provisoire de 0 €, annulation par les tâches (10:80 et 40:57). 10:21 et 50:78 décrivent deux contrôles différents du créneau. 01:70 et 40:21 citent moins de voies d'affectation que 50:6, sans dire que leur liste est complète.

## Journal de vérification (partie A)

« 30:22 » veut dire page 30, ligne 22.

| Ligne | Affirmation | Verdict | Argent | Preuve |
|---|---|---|---|---|
| 01:60 | Incident créé quand « aucune règle ne donne de prix » | exacte (cas limite : voir A1) | oui | PricingManager.php:236-264 ; PriceReviewIncidents.php:87-134 |
| 01:88 | Mercado Pago : carte débitée dès la commande, débit différé accepté ou non | exacte | oui | MercadopagoManager.php:86, 109-117 |
| 01:88 | Pawapay (Ghana, téléphone) : client débité dès la commande | exacte | oui | PawapayController.php:65-85 ; GatewayResolver.php:48 |
| 10:7 | À l'annulation, pas de débit sauf « non présenté » ou client déjà débité | exacte | oui | CapturePayment.php:34-38 |
| 10:21 | Livraison : adresse renseignée et dans la zone | exacte | non | ShippingAddressValidator.php:43-81 |
| 10:21 | Le créneau choisi ne doit pas avoir commencé | exacte | non | ShippingTimeRangeValidator.php:57 |
| 10:27 | Débit à la fin, sauf Mercado Pago et Pawapay | exacte | oui | PickOrDrop.php:45-58 ; CapturePayment.php:42-60 |
| 10:41 | Un régulateur n'a pas accès à l'application du restaurant | exacte | non | coopcycle-app : src/redux/App/selectors.ts:134-141 |
| 10:41 | Application : pas d'annulation d'une commande multi-restaurants | exacte | non | coopcycle-app : Order.tsx:54, 105 |
| 10:41 | « Terminée » sur le site : le client est débité aussi | incomplète (A4) | oui | CapturePayment.php:42-60 |
| 10:106 | Annulation à la demande du client : pas de débit sauf si déjà débité | exacte | oui | CapturePayment.php:34-38 |
| 10:109 | « Terminée » comme solution de rechange au motif « non présenté » | incomplète (A4) | oui | CancelEdenredTransaction.php:25-52 ; Gateway/Edenred.php:21-25 |
| 10:112 | Un régulateur peut terminer la remise plus tard, avec le même effet | exacte | oui | Task.php:89-107 ; TasksContextMenu.js:444 ; PickOrDrop.php:45-58 |
| 10:112 | Case non cochée : pas de débit sauf Mercado Pago et Pawapay | exacte | oui | PickOrDrop.php ; CapturePayment.php |
| 20:7 | Aucune règle ne donne de prix : 0 € et incident | exacte (cas limite : A1) | oui | PricingManager.php:236-264 |
| 20:15 | Store : modification possible tant qu'aucune tâche n'est affectée | exacte | non | DeliveryCreateOrUpdateProcessor.php:149-151, 344-353 |
| 20:31 | Espèces : le logiciel ne verse et ne prélève rien | incomplète (A2) | oui | Gateway/GiftCard.php:61-68 ; GiftCardSettlement.php:96, 116-174 |
| 20:39 | Conditions possibles et total de la commande à 0 pour un colis | exacte | oui | DeliveryExpressionLanguageVisitor.php:24-34 |
| 20:39 | « Type de véhicule » et « remise à la porte » marqués « Obsolète » | fausse sur les libellés (A6) | non | fr.json:195, 198 ; RulePickerTypeSelect.js:16-17, 34-35 |
| 20:39 | Le véhicule compte toujours comme un vélo | exacte | oui | Delivery.php:214 ; TaskExpressionLanguageVisitor.php:54 |
| 20:40 | « Règles héritées » : une fois jusqu'à deux points, une fois par point au-delà | exacte | oui | PriceCalculationVisitor.php:131-162 ; fr.json « Règles héritées » |
| 20:43 | La doc officielle dit qu'une seule règle s'applique | exacte | oui | coopcycle-docs : _admin/pricing_method_of_calculation.md:17 |
| 20:48 | Sous le seuil, la règle vaut 0 mais compte comme trouvée | exacte | oui | PriceRangeExpressionLanguageProvider.php:34-37 ; PriceCalculationVisitor.php:190-201 |
| 20:48 | « Jusqu'au seuil inclus » puis prix provisoire si aucune autre règle | fausse au seuil exact (A1) | oui | PriceRangeExpressionLanguageProvider.php:34-46 ; ProductVariant.php:124-128 |
| 20:50 | Pourcentage : base de calcul, livraison entière et par point | exacte | oui | OnDemandDeliveryProductProcessor.php:259-320 |
| 20:57 | Règles sans prix : 0 €, incident, ou simple journal si l'incident échoue | exacte (cas limite : A1) | oui | PriceReviewIncidents.php:73-84 |
| 20:57 | Formulaire public : demande refusée, ni livraison ni incident | exacte (cas limite : A1) | oui | EmbedController.php:184-195 |
| 20:71 | Sans créneau : « égal à » ne s'applique pas, « différent de » s'applique | exacte | oui | TaskExpressionLanguageVisitor.php:69-73 |
| 20:71 | La doc officielle conseille cette règle de secours | exacte | non | coopcycle-docs : _admin/pricing_rule.md:41 |
| 20:108 | La doc demande le même choix pour les deux montants variables | exacte | oui | coopcycle-docs : _includes/settlement.md:10 |
| 20:108 | Le logiciel accepte deux choix différents | exacte | oui | ContractType.php:25-52 ; OrderFeeProcessor.php:71, 95 |
| 20:115 | Deux causes seulement à un prix de 0 € | incomplète (A1) | oui | voir A1 |
| 20:124 | Avoir, fidélité, promotion de plateforme : à la charge de la coopérative | incomplète (A7) | oui | CustomerRewardCouponFactory.php:67-82 ; ReferralRewardCouponFactory.php:26, 40 |
| 30:22 | Repas : les espèces sont marquées payées à la fin de la commande | exacte | oui | PickOrDrop.php:47-57 ; UpdateState.php:82-89 |
| 30:22 | Store : « Nouveau », sauf si un administrateur termine la commande depuis sa page | exacte | oui | OrderType.php:43-53 ; AdminController.php:395-401 ; UpdateState.php:82-89 |
| 30:22 | Mercado Pago et Pawapay : débit dès la commande | exacte | oui | MercadopagoManager.php:86, 109-118 ; PawapayController.php:82-85 |
| 30:23 | Le restaurant reçoit le total moins les frais, selon le prestataire | incomplète (A3) | oui | PawapayManager.php:84-101 ; StripeManager.php:351-375 |
| 30:23 | Espèces : le logiciel ne déplace aucun argent | fausse avec une carte cadeau (A2) | oui | Gateway/GiftCard.php:61-68 ; GiftCardSettlement.php:96, 116-174 |
| 30:28 | Paygreen : la carte passe par Stripe si un compte Stripe est relié | incomplète (A10) | oui | StripeAvailability.php:35-53 ; GatewayResolver.php:64-70, 131-143 |
| 30:32 | Sans compte Stripe relié, pas d'activation par défaut ; Mercado Pago ne l'exige pas | exacte | oui | IsActivableRestaurantValidator.php:79-121 ; .env.dist:70, 80, 284 |
| 30:32 | L'argent reste à la coopérative et rien ne le signale sur la commande | exacte | oui | StripeManager.php ; aucun affichage trouvé dans templates/ et js/app/ |
| 30:32 | « Revenu net » retire les frais de paiement (sauf Paygreen) et tous les remboursements | exacte | oui | OrderView.php:142-160, 216-221 |
| 30:32 | Carte cadeau : transfert retenté chaque heure ; un refus de Stripe n'est pas retenté | exacte | oui | BaseProvider.php:53 ; SettlePendingGiftCardOrdersCommand.php:58-90 ; GiftCardSettlement.php:77-91, 264-301 |
| 30:59 | Multi-restaurants : restaurant sans compte ignoré, sans alerte ni nouvelle tentative | exacte | oui | StripeManager.php:429-436 |
| 30:59 | Mercado Pago : aucun transfert, la coopérative garde tout | exacte | oui | MercadopagoManager.php:46-60 ; Order.php:828-833 |
| 30:62 | Commande de store terminée par un administrateur : remboursement proposé mais impossible | exacte | oui | IncidentTrait.php:47-57 ; StripeManager.php:289-300 |
| 30:63 | Lien de paiement : envoyé par un administrateur, débit immédiat, « Terminé » | exacte | oui | item.html.twig:97 ; PublicController.php:95-103 |
| 30:63 | « Facturation » compte quand même toute la commande comme restant à payer | exacte | oui | InvoiceLineItemAmountCalculator.php:32-43 |
| 30:64 | Espèces d'un store : même règle, « Nouveau » sauf fin par un administrateur | exacte | oui | DeliveryOrderManager.php:161-170 ; UpdateState.php:82-89 |
| 30:66 | Odoo laisse de côté les commandes où il ne reste rien à facturer | exacte | oui | InvoiceLineItemsProvider.php:116-129 |
| 30:66 | Un repas sans titre-restaurant est toujours considéré comme réglé | fausse en multi-restaurants (A5) | oui | InvoiceLineItemsProvider.php:188 ; InvoiceLineItemAmountCalculator.php:32-43 |
| 30:93 | Reprise refusée par Stripe : seulement notée dans les journaux | exacte | oui | OrderTransferReversal.php:102-116 (échec aussi gardé en base, mais non affiché) |
| 30:99 | Écarts avec la doc officielle sur le remboursement | exacte | oui | coopcycle-docs : _food_tech/refunds.md:16, 25-27, 44-45 |
| 30:105 | L'avoir échoue pour une commande multi-restaurants | exacte | oui | CreateCreditNoteProcessor.php:70 |
| 30:115 | Stripe ou Mercado Pago, ou Pawapay au Ghana, selon le pays | exacte | oui | GatewayResolver.php:38-53 |
| 30:116 | Paygreen : à activer sur l'installation, puis par fiche restaurant (administrateur) | exacte | oui | GatewayResolver.php:93-97 ; RestaurantType.php:182, 202-213, 336-338 |
| 30:128 | Mercado Pago, Pawapay et lien de paiement : débit dès le paiement | exacte | oui | PublicController.php:95-103 ; PawapayController.php:82-85 |
| 30:131 | Lien de paiement : remboursement proposé depuis un incident | exacte | oui | IncidentTrait.php:47-57 ; ActionBox.tsx:195 |
| 30:140 | Réservation plus valable (Stripe, Paygreen) : rien n'est noté, pas de nouvel essai | exacte | oui | PaygreenManager.php:50-53 ; StripeManager.php:261 |
| 40:24 | Notification : compte client, tâche affectée, commande non passée par un régulateur | exacte | non | GeofencingCommand.php:162-189 |
| 40:24 | La surveillance commence quand la collecte est terminée | exacte | non | CreateGeofencingChannel.php:19-29 |
| 40:24 | Coursier déjà à moins de 300 m : la notification peut ne pas partir | invérifiable | non | Geofencing.php:26-40 demande l'événement « enter » ; la suite dépend du service externe Tile38 |
| 40:25 | Repas : débit à la remise, sauf Mercado Pago et Pawapay | exacte | oui | PickOrDrop.php ; CapturePayment.php:42-60 |
| 40:37 | Échec de la remise : pas de débit, sauf Mercado Pago et Pawapay | exacte | oui | PickOrDrop.php ; CapturePayment.php |
| 40:51 | « Prix à vérifier » si aucune règle ne donne de prix ; pas d'incident sans jeu de règles | exacte (cas limite : A1) | oui | PricingManager.php:141-151, 236-264 |
| 40:92 | Client absent, tâche non validée : pas de débit, sauf Mercado Pago et Pawapay | exacte | oui | PickOrDrop.php ; CapturePayment.php |
| 50:6 | Import de tâches, API, livreur par défaut, scan : quatre exceptions réelles | exacte | non | TaskSpreadsheetParser.php:316-325 ; DeliveryProcessor.php:403-408 ; DeliveryListener.php:78-95 ; BarcodeController.php:153-165 |
| 50:6 | Un import de livraisons n'affecte pas de coursier | incomplète (A9) | non | DeliveryImportHandler.php:133-148 ; TourSubscriber.php:86-98 |
| 50:23 | Le régulateur affecte, sauf si la tâche l'est déjà | exacte | non | AssignTrait.php:28-46 |
| 50:57 | Récurrence sans prix trouvé : 0 € et incident ; sans jeu de règles : 0 € sans incident | exacte (cas limite : A1) | oui | PricingManager.php:141-151, 236-264 |
| 50:84 | Aucune plage : le paiement échoue et la commande n'est pas passée | fausse avec Paygreen sur le site (A8) | oui | PaygreenController.php:106-116 ; CheckoutHandler.php:55-73 |
| 50:84 | L'argent déjà bloqué ou pris n'est pas rendu | exacte | oui | CheckoutHandler.php:60-68 ; StripeController.php:556 ; Pay.php:160-187 ; PawapayController.php:67-85 |
| 50:112 | Hors livreur par défaut, le choix vient d'une personne ou d'un autre logiciel | exacte | non | mêmes preuves que 50:6 |
| 50:127 | Le mode rush ne change pas les créneaux fixes | exacte | non | OrderTimeHelper.php:131-143, 167-171 |
| 50:127 | Mode rush sans effet avec des règles propres sans cas « rush » | exacte | non | PreparationTimeCalculator.php:89-107 |
