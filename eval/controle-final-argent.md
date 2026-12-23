# Contrôle final : pages 30 et 20 (argent)

Contrôle indépendant, fait sur le commit e7e8826f3. Aucun autre fichier de eval/ ni de agent/ n'a été ouvert.
Sources présentes et consultées : src/, config/, js/, templates/, translations/, ../coopcycle-app (0de4b8859), ../coopcycle-docs (e3dcfe7).
« L. » désigne la ligne de la page contrôlée. « Argent » indique si l'affirmation touche à l'argent.

## Page 30 : Paiement et remboursement

| L. | Affirmation (résumée) | Verdict | Argent | Preuve et remarque |
|---|---|---|---|---|
| 6 | Débit quand la commande est terminée ; Mercado Pago et Pawapay débitent dès la commande | Incomplète | Oui | Vrai pour un repas. Oublie le lien de paiement (voir L. 62), lui aussi débité tout de suite. src/MessageHandler/Order/CapturePayment.php ; src/Controller/PublicController.php:78-111. **Risque :** croire qu'un client payé par lien ne sera débité qu'à la fin. |
| 7 | Remboursement depuis un incident, par régulateur ou administrateur, sur un paiement débité | Exacte | Oui | js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:176-196 ; src/MessageHandler/Order/Command/RefundHandler.php:165-171 |
| 13 | Moyens de paiement du client ; carte cadeau et titre-restaurant incompatibles ; pourboire | Exacte | Oui | src/Service/GiftCard/GiftCardManager.php:83-99 ; src/Form/Checkout/CheckoutPaymentType.php:60-90 |
| 14 | Restaurateur : pas de remboursement, mais voit les commandes remboursées dans ses statistiques | Exacte | Oui | src/Entity/Sylius/Order.php:486-493 ; templates/restaurant/stats.html.twig:43-56 |
| 15 | Régulateur et administrateur : rembourser, choisir la partie responsable, créer un avoir, consulter | Exacte | Oui | ActionBox.tsx:176-196 ; src/Entity/Sylius/Order.php:471-484 |
| 19 | Ordre d'autorisation : carte cadeau, carte, puis titres ; espèces non traitées en ligne | Exacte | Oui | src/MessageHandler/Order/Command/CheckoutHandler.php:97-107 et 162-169 |
| 20 | En cas d'échec, carte cadeau recréditée et réservation annulée avec Stripe seulement ; créneau rendu | Exacte | Oui | CheckoutHandler.php:141-146 et 178-199 |
| 21 | Total nul : commande validée sans paiement | Exacte | Oui | CheckoutHandler.php:76-82 |
| 22 | Débit à « terminée » ; espèces marquées payées pour un repas ; livraison de store laissée à « Nouveau » | Incomplète | Oui | Le statut « Nouveau » ne vaut que si la commande se termine par la remise du coursier (src/MessageHandler/Task/PickOrDrop.php:47-57). Si un administrateur la termine depuis la page de la commande, le paiement passe à « Terminé » sans argent reçu (src/Form/OrderType.php:41-53 ; src/MessageHandler/Order/UpdateState.php:82-101). **Risque :** croire la livraison payée, et se voir proposer un remboursement d'argent jamais encaissé. |
| 23 | Le restaurant reçoit le total moins les frais ; le circuit dépend du prestataire | Incomplète | Oui | Rien sur les **espèces** : le logiciel ne déplace alors aucun argent (CheckoutHandler.php:97-107 ; src/MessageHandler/Order/CapturePayment.php). **Risque :** croire la part du restaurant versée et les frais prélevés, alors que tout se règle à la main. |
| 24 | Stripe, le restaurant paie les frais : encaissement chez lui, frais de plateforme prélevés au passage | Exacte | Oui | src/Service/StripeManager.php:58-60 et 113-137 |
| 25 | Stripe, la coopérative paie les frais : encaissement chez elle, puis transfert | Exacte | Oui | StripeManager.php:113-137 |
| 26 | Stripe, restaurant sans compte : l'argent reste à la coopérative | Exacte | Oui | StripeManager.php:84-86 |
| 27 | Mercado Pago : compte du restaurant, frais prélevés au passage | Exacte | Oui | src/Service/MercadopagoManager.php:46-60 et 88-90. Pour une commande multi-restaurants, tout va à la coopérative (L. 58 et 59). |
| 28 | Paygreen : boutique du restaurant ; frais prélevés seulement si tout est payé par carte | Incomplète | Oui | Vrai si la carte passe par Paygreen (src/Service/PaygreenManager.php:126-140). Mais si le restaurant a aussi un compte Stripe utilisable, la **carte passe par Stripe** et seuls les titres passent par Paygreen (src/Payment/GatewayResolver.php:64-71 et 131-143). **Risque :** chercher ou rembourser le paiement chez le mauvais prestataire. |
| 29 | Commande avec titre-restaurant : aucun frais prélevé, même sur le complément par carte | Exacte | Oui | StripeManager.php:113-116 ; PaygreenManager.php:136-140 |
| 30 | Reçu par e-mail au client connu | Exacte | Non | src/MessageHandler/Order/SendEmail.php:42-44 et 79-92 |
| 32 | Restaurant sans compte relié : part à régler hors du logiciel ; non activable par défaut ; « Revenu net » aide à calculer la somme due | Incomplète | Oui | Deux manques. 1) Le contrôle du compte est sauté si les espèces sont activées pour l'installation, et une boutique Paygreen suffit (src/Validator/Constraints/IsActivableRestaurantValidator.php:79-120) : le cas est donc possible avec le réglage par défaut. 2) « Revenu net » retire aussi les remboursements, quel que soit le responsable (src/Entity/Sylius/OrderView.php:154-159). **Risque :** verser trop peu au restaurant quand la plateforme est responsable. La nouvelle tentative horaire est exacte tant que le compte manque ; un transfert refusé par Stripe n'est pas retenté (src/Service/GiftCard/GiftCardSettlement.php:264-268). |
| 37 | Débit échoué : noté dans les journaux, pas de nouvelle tentative, paiement affiché « Terminé » | Exacte | Oui | src/MessageHandler/Order/CapturePayment.php:51-60 ; src/MessageHandler/Order/UpdateState.php:82-88 |
| 38 | Stripe : débite le montant enregistré, seulement s'il reste une réservation | Exacte | Oui | src/Service/StripeManager.php:260-265 |
| 39 | Client non présenté : carte, Conecs, Swile, Restoflash débités ; carte cadeau non recréditée ; Edenred annulé | Exacte | Oui | CapturePayment.php:34-38 ; ReleaseGiftCardHold.php:45-48 ; CancelEdenredTransaction.php |
| 40 | Autre annulation : pas de débit, carte cadeau recréditée, Edenred annulé | Exacte | Oui | ReleaseGiftCardHold.php ; CancelEdenredTransaction.php |
| 42 | Réservation non libérée par le logiciel ; Stripe la rend 7 jours après | Exacte | Oui | Annulation de réservation appelée seulement dans CheckoutHandler.php:190 ; délai donné par la doc officielle (planning) |
| 45 | Mercado Pago : carte sans débit différé débitée immédiatement | Exacte | Oui | MercadopagoManager.php:86 et 100-118 |
| 46 | Remboursement Mercado Pago absent du logiciel | Exacte | Oui | src/Payment/Gateway/MercadoPago.php:29-32 |
| 48 | Même une carte à débit différé est débitée à la commande | Exacte | Oui | MercadopagoManager.php:86 envoie capture=true. La doc Mercado Pago demande capture=false pour réserver. Lu dans le code, non essayé chez Mercado Pago. |
| 49 | Condition inversée par une mise à jour de novembre 2024 | Exacte | Oui | Commit 10363ef79 du 21/11/2024 : « capture = false » devient « capture = (supported) » |
| 52 | Quatre titres, dont trois par Paygreen | Exacte | Oui | GatewayResolver.php:15-21 et 80-84 |
| 53 | Le restaurant encaisse le titre ; frais à facturer à part | Exacte | Oui | src/Sylius/Payment/MealVoucherPaymentMethods.php:8-12 |
| 54 | Complément par carte Stripe non partagé, selon le contrat | Exacte | Oui | StripeManager.php:113-137 |
| 55 | Annulation : seule la part Edenred est annulée | Exacte | Oui | CancelEdenredTransaction.php ; aucun appel d'annulation dans PaygreenManager.php |
| 58 | Stripe, multi-restaurants ou carte cadeau : encaissé par la coopérative puis transféré | Exacte | Oui | StripeManager.php:37-51 et 413-453 |
| 59 | Multi-restaurants : transfert au moment du débit ; compte manquant ignoré sans alerte | Incomplète | Oui | Vrai avec **Stripe seulement** (src/Controller/StripeController.php:415 ; StripeManager.php:433-436). Avec Mercado Pago, aucun transfert n'existe. **Risque :** croire les restaurants payés alors que la coopérative garde tout. |
| 62 | Livraison de store non payée en ligne par défaut, paiements « Nouveau », donc non remboursables | Incomplète | Oui | L'administrateur dispose d'un **lien de paiement** sur ces commandes (templates/order/item.html.twig:97-99). Le client y est débité tout de suite et le paiement devient « Terminé », donc remboursable (PublicController.php:78-111 ; src/Controller/Utils/IncidentTrait.php:47-57). La commande reste pourtant à facturer en entier (InvoiceLineItemAmountCalculator.php:32-43). **Risque :** facturer une deuxième fois une livraison déjà payée, ou refuser un remboursement possible. Les formulaires de livraison publics font aussi payer en ligne (src/Controller/EmbedController.php:311-435). |
| 63 | Store : espèces possibles, paiement laissé à « Nouveau » | Exacte | Oui | src/Service/DeliveryOrderManager.php:161-170 ; PickOrDrop.php:47-57. Même réserve qu'en L. 22. |
| 65 | Facturation : seules les commandes terminées ; Odoo laisse de côté ce qui est déjà prélevé | Incomplète | Oui | Les filtres sont exacts (src/Api/State/InvoiceLineItemStateFilter.php:26-88 ; InvoiceLineItemsProvider.php:120-137). Mais tout repas sans titre-restaurant est supposé déjà réglé, **y compris un repas payé en espèces** ou un restaurant sans compte relié (InvoiceLineItemAmountCalculator.php:52-62). **Risque :** ne jamais réclamer ces frais, absents du fichier Odoo et notés comme payés dans le fichier standard. |
| 66 | Odoo : prix hors taxes ; ne pas changer un prix après l'export | Exacte | Oui | ../coopcycle-docs/docs/_admin/invoicing.md |
| 69 | Espèces : pour toutes les commandes, ou un seul restaurant avec l'option | Exacte | Oui | CheckoutPaymentType.php:119-131 ; Order.php:1689-1697 |
| 70 | Livraison et à emporter ; libellé « Contre remboursement » | Exacte | Oui | CheckoutPaymentType.php:119-131 ; translations/messages.fr.yml:1559 |
| 73 | Seul un paiement débité se rembourse | Exacte | Oui | RefundHandler.php:165-171 |
| 74 | À l'écran, seulement depuis un incident | Exacte | Oui | templates/order/_partials/payments.html.twig. **Écart avec la doc officielle** (Refunds), qui montre un bouton sur la page de la commande : la page ne le signale pas. |
| 75 | Un paiement, un montant ; « Rembourser la totalité » toujours grisé | Exacte | Oui | js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx:37 et 136-139 |
| 76 | « Marchand » présélectionné ; pas de commentaire | Exacte | Oui | Refund.tsx:152-154 |
| 79 | Edenred et Paygreen : bouton grisé | Exacte | Oui | src/Serializer/PaymentNormalizer.php:46-59 ; Refund.tsx:75-78 |
| 80 | Mercado Pago : la demande échoue | Exacte | Oui | src/Payment/Gateway/MercadoPago.php:29-32 |
| 81 | Pawapay : demande envoyée à un autre prestataire | Exacte | Oui | src/Payment/Gateway.php:48-57 |
| 82 | Espèces : demande envoyée au prestataire de cartes | Exacte | Oui | src/Payment/Gateway.php:48-57. Le bouton est grisé si le restaurant utilise Paygreen. |
| 83 | Commande annulée : remboursement non proposé | Exacte | Oui | ActionBox.tsx:195 |
| 84 | À emporter : pas de tâche, donc pas d'incident | Exacte | Oui | src/MessageHandler/Order/CreateTasks.php:32-34 ; templates/order/_partials/navbar.html.twig:67-71 |
| 87 | Carte cadeau recréditée une seule fois par paiement | Exacte | Oui | GiftCardManager.php:388-390 |
| 88 | La partie responsable est enregistrée | Exacte | Oui | src/Entity/Refund.php ; src/Service/OrderManager.php |
| 92 | Carte cadeau, « Marchand » : la coopérative reprend une part au restaurant | Incomplète | Oui | La reprise peut échouer, par exemple si le compte du restaurant est vide. L'erreur est seulement notée, sans nouvelle tentative (src/Service/GiftCard/OrderTransferReversal.php:102-116). **Risque :** croire l'argent repris alors que la coopérative supporte tout. |
| 93 | Carte cadeau, « Plateforme » : la coopérative supporte la perte | Exacte | Oui | OrderTransferReversal.php |
| 94-96 | Commande classique Stripe : l'argent part du compte qui a encaissé ; pas de reprise de la part transférée | Exacte | Oui | StripeManager.php:274-301 |
| 97 | Partie responsable seulement enregistrée ; commission non rendue | Exacte | Oui | StripeManager.php:274-301 ; doc officielle Refunds |
| 98 | Écart avec la doc officielle sur le compte débité | Exacte | Oui | Écart confirmé |
| 101 | Le statut reste « Terminé » après remboursement | Exacte | Oui | RefundHandler.php:184-186 |
| 104 | Avoir depuis l'incident d'un repas non annulé, chez le même restaurant | Incomplète | Oui | Pour une commande **multi-restaurants**, le code cherche un restaurant unique qui n'existe pas : la création échoue (src/Api/State/CreateCreditNoteProcessor.php:70, lu, non exécuté). **Risque :** promettre au client un avoir impossible à créer ainsi. |
| 105 | Avoir depuis la page de la commande ; formulaire prérempli avec une autre commande | Exacte | Oui | src/Controller/AdminController.php:2356 : cherche toujours la commande n° 1 |
| 106 | Avoir supporté par la coopérative jusqu'à ses frais | Exacte | Oui | src/Sylius/OrderProcessing/OrderFeeProcessor.php:214-234 |
| 107-108 | Avoir nominatif avec compte ; ouvert à tous sans compte | Exacte | Oui | CreateCreditNoteProcessor.php:55-86 |
| 114 | Prestataire de carte selon le pays | Exacte | Oui | GatewayResolver.php:38-53 |
| 115 | Paygreen : réglé restaurant par restaurant | Incomplète | Oui | Il faut d'abord l'option PAYGREEN_ENABLED sur l'installation (.env.dist:122 ; src/Form/RestaurantType.php:182-212). **Risque :** chercher un réglage absent de l'écran, ou croire que la carte passera par Paygreen alors que Stripe est prioritaire (L. 28). |
| 116 | Mode test ou réel dans Réglages | Exacte | Oui | AdminController.php:1868-1877 |
| 117 | Frais de paiement en ligne : contrat, Stripe seulement | Exacte | Oui | src/Form/ContractType.php ; StripeManager.php:113-137 |
| 118 | Espèces : pour tous, ou par restaurant ou store | Exacte | Oui | RestaurantType.php:137 ; src/Form/StoreType.php:164. L'option par fiche n'apparaît que si l'installation l'autorise (.env.dist:70 et 78). |
| 119 | Compte relié : fiche restaurant | Exacte | Oui | src/Entity/RestaurantStripeAccount.php |
| 124 | FAQ : montant bloqué après annulation | Exacte | Oui | Voir L. 42 |
| 127 | FAQ : quand le client est débité | Incomplète | Oui | Oublie le lien de paiement, débité tout de suite (PublicController.php:78-111). **Risque :** annoncer au client qu'il sera débité à la livraison. |
| 130 | FAQ : pas de remboursement en cours de commande | Exacte | Oui | Voir L. 73 |
| 133 | FAQ : plat manquant | Exacte | Oui | Voir L. 75 et 79 à 84 |
| 136 | FAQ : « Marchand » ou « Plateforme » | Exacte | Oui | Voir L. 92 à 97 |
| 139 | FAQ : commande terminée mais client non débité, deux causes | Incomplète | Oui | Paygreen abandonne aussi **sans rien noter** si la réservation n'est plus valable (PaygreenManager.php:50-53), pas seulement Stripe. **Risque :** avec Paygreen, ne rien trouver dans les journaux et conclure que le client a été débité. |
| 142 | FAQ : avoir comme geste commercial | Exacte | Oui | CreateCreditNoteProcessor.php:55-86 |

### Oubli de la page 30 (hors décompte)

- **Carte cadeau et carte par Paygreen.** Le montant demandé à la carte est le total de la commande, pas le reste à payer (src/Service/PaygreenManager.php:126). Ensuite tous les paiements enregistrés sont remplacés, carte cadeau comprise (src/Payment/Gateway/Paygreen.php:31-38). D'après le code, le client paierait donc deux fois la part de la carte cadeau. Lu dans le code, non exécuté. La page n'en parle pas.

## Page 20 : Tarification et frais

| L. | Affirmation (résumée) | Verdict | Argent | Preuve et remarque |
|---|---|---|---|---|
| 6 | Deux systèmes : contrat pour un repas, jeu de règles pour un colis | Exacte | Oui | src/Sylius/OrderProcessing/OrderFeeProcessor.php:77-108 ; src/Pricing/PricingManager.php:183-188 |
| 7 | 0 € sans incident si pas de jeu de règles ; 0 € avec incident si aucune règle ne correspond ; jamais corrigé seul | Exacte | Oui | PricingManager.php:140-151 et 236-264 ; src/Entity/Sylius/Order.php:2142-2155 |
| 13 | Administrateur : jeux de règles, jeu d'un store, contrat | Exacte | Oui | src/Controller/AdminController.php:1373-1377 et 1487-1490 ; src/Form/RestaurantType.php:95-105 ; src/Form/StoreType.php:33-37 |
| 14 | Régulateur : autre jeu de règles, suppléments, prix arbitraire, recalcul, différence de prix | Exacte | Oui | src/Api/State/DeliveryCreateOrUpdateProcessor.php:79-115 et 181-237 ; src/Action/Incident/IncidentAction.php:287-340 |
| 15 | Store : crée et modifie ses livraisons, prix recalculé ; aucun choix de prix | Incomplète | Oui | Le store ne peut plus modifier dès qu'une tâche est attribuée à un coursier (DeliveryCreateOrUpdateProcessor.php:148-151). Le reste est exact (lignes 79-107 et 153-169). **Risque :** promettre au store une modification que le logiciel refusera. |
| 16 | Restaurateur : ne voit pas le contrat | Exacte | Oui | src/Form/RestaurantType.php:95-105 |
| 21 | Le client paie produits, livraison, pourboire et contenants, moins les promotions | Exacte | Oui | OrderFeeProcessor.php:77-189 |
| 22 | Livraison payée par le client : fixe ou par règles ; 0 à emporter | Exacte | Oui | OrderFeeProcessor.php:77-108 |
| 23-30 | Formule des frais de plateforme, jamais négatifs | Exacte | Oui | OrderFeeProcessor.php:157-200 |
| 31 | Le restaurant reçoit le total moins les frais ; exceptions Stripe et titres-restaurant | Incomplète | Oui | Rien sur les **espèces**, ici comme en page 30 : le logiciel ne verse ni ne prélève rien. **Risque :** croire le restaurant payé et les frais encaissés. |
| 35 | Exemple : 11 € | Exacte | Oui | Calcul refait avec OrderFeeProcessor.php:191-200 |
| 38 | Priorité : jeu choisi, puis celui de la commande, puis celui du store | Exacte | Oui | PricingManager.php:183-188 |
| 39 | Critères des conditions ; total de la commande à 0 pour un colis | Incomplète | Oui | « Type de véhicule » et « remise à la porte » sont marqués **obsolètes** à l'écran (js/app/components/pricing-rule-set-form/components/RulePickerLine/RulePickerTypeSelect.tsx:16-18). Le véhicule vaut toujours « vélo », rien ne le modifie (src/Entity/Delivery.php:214 ; src/ExpressionLanguage/TaskExpressionLanguageVisitor.php:54). **Risque :** créer un supplément vélo-cargo qui ne s'appliquera jamais. La doc officielle les dit aussi obsolètes. |
| 40 | Règle pour la livraison entière, ou pour chaque point | Incomplète | Oui | Un troisième type existe encore, les « règles héritées ». En mode « toutes les règles », elles comptent une fois jusqu'à deux points, puis **une fois par point** au-delà (src/Entity/Delivery/PricingRule.php:49-56 ; src/Pricing/PriceCalculationVisitor.php:134-138 et 157-161). **Risque :** annoncer un prix trop bas pour une livraison à plusieurs points. |
| 41 | Distance : livraison entière seulement ; créneau : par point seulement | Exacte | Oui | RulePickerTypeSelect.tsx:4-42 ; src/ExpressionLanguage/DeliveryExpressionLanguageVisitor.php:58-68. Le fichier cité est une ancienne copie de l'écran. |
| 42-43 | Deux modes ; avec « la première règle », une règle pour la livraison et une par point | Exacte | Oui | PriceCalculationVisitor.php:55-83 et 123-162. **Écart avec la doc officielle** (Method of calculation), qui dit qu'une seule règle s'applique : la page ne le signale pas. |
| 47 | Prix fixe | Exacte | Oui | src/Pricing/PriceExpressionParser.php:60-63 |
| 48 | Par palier : tranche entamée au-delà du seuil ; 0 jusqu'au seuil | Incomplète | Oui | Sous le seuil, la règle vaut 0 mais **compte comme règle trouvée**. En mode « la première règle », les suivantes ne sont pas lues (PriceCalculationVisitor.php:190-202). Si elle est seule, la livraison passe à 0 € provisoire avec incident (src/Pricing/OnDemandDeliveryProductProcessor.php:115-126 ; PriceCalculationVisitor.php:229-239). **Risque :** des livraisons courtes à 0 €, faute d'une règle de base et du mode « toutes les règles ». |
| 49 | Par colis, prix réduit à partir d'un certain nombre | Exacte | Oui | src/ExpressionLanguage/PricePerPackageExpressionLanguageProvider.php:16-39 |
| 50 | Pourcentage appliqué au sous-total des lignes précédentes | Incomplète | Oui | La base dépend du type de règle. « Livraison entière » : tous les points, plus les règles de livraison placées avant. « Par point » : ce point seulement (OnDemandDeliveryProductProcessor.php:259-267 et 283-320). **Risque :** une majoration mise « par point » ne porte pas sur le prix de la livraison entière : prix trop bas. |
| 51 | Matrice : chaque case devient une règle ordinaire | Exacte | Oui | src/Pricing/Matrix/PricingMatrixRuleGenerator.php:47-75. Une case vide ne crée pas de règle, et ces règles ne se modifient que dans la grille. |
| 56 | Sans jeu de règles : 0 €, libellé, pas d'incident, avertissements à l'écran | Exacte | Oui | PricingManager.php:140-151 ; src/Api/State/CalculateRetailPriceProcessor.php:112-115 ; OrderOnCheckout.tsx:54-60 ; settings.html.twig:9-12 |
| 57 | Aucune règle ne correspond : livraison créée à 0 € avec incident | Incomplète | Oui | Exact pour un store (PricingManager.php:236-264 ; src/Pricing/PriceReviewIncidents.php:73-103). Mais un **formulaire de livraison public refuse** la demande : ni livraison, ni incident (src/Controller/EmbedController.php:186-200). **Risque :** ne pas voir que des clients sont bloqués, en attendant un incident qui ne viendra pas. |
| 58 | Le 0 € provisoire n'est jamais recalculé seul | Exacte | Oui | Order.php:2142-2155 ; DeliveryCreateOrUpdateProcessor.php:161-169 ; src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php:81-84 ; IncidentAction.php:244-247 |
| 59 | Correction par un régulateur | Exacte | Oui | js/app/components/delivery-form/components/order/OrderEditing.tsx:188-258 ; PriceAdjustments.tsx:24-35. Le choix « Appliquer le nouveau prix » disparaît si le détail des prix est désactivé (config/services.yaml:81-82, activé par défaut). |
| 60 | Récurrence : prix ou règles propres ; l'écran ne signale que l'absence de règle correspondante | Exacte | Oui | src/Service/DeliveryOrderManager.php:124-146 ; src/Controller/Utils/StoreTrait.php:865-883 |
| 61 | Repas à frais variables : montant fixe si le calcul échoue | Exacte | Oui | OrderFeeProcessor.php:77-108 |
| 64 | Modification par un store : recalcul, suppléments conservés | Exacte | Oui | DeliveryCreateOrUpdateProcessor.php:153-169 |
| 65 | Modification par un régulateur : prix gardé sauf demande ; un prix saisi efface le jeu choisi | Exacte | Oui | DeliveryCreateOrUpdateProcessor.php:196-237 |
| 66 | Tâche annulée ou adresse corrigée : trajet et prix recalculés, sauf repas | Exacte | Oui | src/Action/Task/Cancel.php:9 ; ProcessOrderAfterTaskCancellationHandler.php:55-66 ; IncidentAction.php:223-256. Détail sans effet sur le prix : pour un repas, le trajet est quand même recalculé après une correction d'adresse. |
| 67 | Prix saisi et 0 € provisoire gardés, sauf suggestion acceptée | Incomplète | Oui | Accepter une suggestion peut aussi **supprimer les suppléments** déjà ajoutés. Le recalcul ne garde que ceux de la suggestion (DeliveryCreateOrUpdateProcessor.php:213-218 ; src/Api/State/ManualSupplementsProcessor.php:21-31), et l'application ne les envoie que si le coursier les a modifiés (../coopcycle-app/src/navigation/task/utils/taskFormHelpers.ts:107-109). **Risque :** facturer trop peu sans s'en rendre compte. |
| 68 | Les tâches annulées ne comptent plus | Exacte | Oui | PriceCalculationVisitor.php:55 |
| 71 | Créneau cherché à l'identique ; sinon les règles de créneau ne s'appliquent pas | Incomplète | Oui | La recherche est exacte (PricingManager.php:85-107 ; src/Service/TimeSlotManager.php:58-88). Mais une règle « créneau **différent de** X » s'applique quand il n'y a pas de créneau (TaskExpressionLanguageVisitor.php:69-73 ; js/app/components/pricing-rule-set-form/components/RulePickerLine/index.tsx:54). La doc officielle la conseille comme règle de secours. **Risque :** ne pas comprendre un prix, ou laisser à 0 € des livraisons que cette règle aurait couvertes. |
| 74 | Différence de prix sur une livraison de colis non annulée ; total jamais négatif | Exacte | Oui | IncidentAction.php:298-315 ; ActionBox.tsx:42-56 |
| 75 | Bouton grisé pour un repas | Exacte | Oui | ActionBox.tsx:51-53 et 151-163 |
| 78 | Promotion à la charge du restaurant ou de la coopérative, limitée aux frais | Exacte | Oui | OrderFeeProcessor.php:191-234 |
| 79 | Promotion de la fiche restaurant : à sa charge, sauf case cochée | Exacte | Oui | src/Form/Sylius/Promotion/RestaurantPromotionType.php:96-121 et 157-164 |
| 80 | Avoir ou autre promotion : à la charge de la coopérative | Exacte | Oui | OrderFeeProcessor.php:214-234 |
| 83 | Contenants : consigne, ou frais Loopeat par commande ; rien en multi-restaurants | Exacte | Oui | src/Sylius/OrderProcessing/OrderDepositRefundProcessor.php:57-59 et 125-146 |
| 86 | Pourboire : coopérative si livré, restaurant si à emporter | Exacte | Oui | OrderFeeProcessor.php:157-167 |
| 88 | Pourboire non reversé au coursier par le logiciel ; colonne dans l'export | Exacte | Oui | src/Utils/RestaurantStats.php:842-843 ; aucune mention dans src/Service/Shift/ ; doc officielle Data analytics, ligne 59 |
| 91 | TVA des repas par produit ; menu Zelty réparti | Exacte | Oui | src/Sylius/OrderProcessing/OrderTaxesProcessor.php:59-79 ; src/Integration/Zelty/ZeltyMenuVatVentilator.php:51-80 |
| 92 | TVA de la livraison d'un repas et des différences de prix | Exacte | Oui | OrderTaxesProcessor.php:81-103 |
| 93 | Odoo : prix hors taxes, TVA calculée dans Odoo | Exacte | Oui | ../coopcycle-docs/docs/_admin/invoicing.md:49 |
| 99-101 | Montants de livraison et taux de commission : contrat | Exacte | Oui | src/Form/ContractType.php |
| 102 | Qui paie les frais de paiement en ligne | Exacte | Oui | src/Entity/Contract.php ; ContractType.php |
| 103 | Jeux de règles, matrices, suppléments : administration | Exacte | Oui | AdminController.php:1373-1377 ; src/Entity/Delivery/PricingMatrix.php:51 |
| 104 | Jeu de règles du store : fiche store | Exacte | Oui | StoreType.php:33-37 |
| 105 | Méthode de facturation : simple indication, cachée par défaut | Exacte | Oui | src/Form/LocalBusinessType.php:82-88 ; .env.dist:123 ; RestaurantStats.php:866-869 |
| 106 | Assujetti à la TVA : Réglages | Exacte | Oui | src/Form/SettingsType.php:79-82 ; config/packages/security.yaml:396 |
| 108 | Nouveau contrat : tout à 0, frais payés par le restaurant | Exacte | Oui | src/Entity/Contract.php |
| 113 | FAQ : une livraison à 0 €, deux causes | Incomplète | Oui | Il manque la règle par palier sous son seuil (voir L. 48) : une règle correspond bien, mais vaut 0. **Risque :** chercher une condition fausse au lieu d'ajouter un prix de base. La correction décrite est exacte. |
| 116 | FAQ : prix changé après modification du store | Exacte | Oui | DeliveryCreateOrUpdateProcessor.php:153-169 |
| 119 | FAQ : prix spécial | Exacte | Oui | DeliveryCreateOrUpdateProcessor.php:92-115 |
| 122 | FAQ : qui supporte une promotion | Incomplète | Oui | Oublie les promotions créées pour **toute la plateforme** et les récompenses de fidélité, à la charge de la coopérative (OrderFeeProcessor.php:219-233 ; src/Service/Promotion/CustomerRewardCouponFactory.php:72-81). La L. 80 le dit pour les promotions. **Risque :** lancer une promotion générale sans savoir qui la paie. |
| 125 | FAQ : ce que paie le client à emporter | Exacte | Oui | OrderFeeProcessor.php:77-200 |
| 128 | FAQ : calcul variable échoué, montant fixe | Exacte | Oui | OrderFeeProcessor.php:77-108 |

## Écarts avec la doc officielle

| Sujet | Doc officielle | Code | Signalé dans la page ? |
|---|---|---|---|
| Où rembourser | Bouton sur la page de la commande, avec un commentaire (Refunds) | Depuis un incident, sans commentaire | Non (page 30, L. 74) |
| Compte débité par un remboursement | Toujours le compte Stripe du restaurant (Refunds) | Dépend du contrat | Oui (page 30, L. 98) |
| Mode « la première règle » | Une seule règle s'applique (Method of calculation) | Une pour la livraison, plus une par point | Non (page 20, L. 43) |
| Règle de créneau sans créneau trouvé | Conseille une règle « différent de » en secours (Pricing rule) | Cette règle s'applique | Non, la page dit l'inverse (page 20, L. 71) |
| Montants variables du contrat | Les deux options doivent avoir la même valeur (Settlement) | Chaque option est lue séparément | Non (page 20, L. 99 et 100) |

## Décompte

Une ligne du tableau compte pour une affirmation, même si elle en regroupe plusieurs.

| Page | Lignes | Exacte | Incomplète | Fausse | Invérifiable | Touchent à l'argent | Argent et pas exactes |
|---|---|---|---|---|---|---|---|
| 30 | 74 | 61 | 13 | 0 | 0 | 73 | 13 |
| 20 | 57 | 46 | 11 | 0 | 0 | 57 | 11 |
| Total | 131 | 107 | 24 | 0 | 0 | 130 | 24 |

Limites : contrôle fait par lecture du code. Aucun test n'a été lancé (PHP n'est pas installé sur ce poste) et aucun paiement réel n'a été essayé.
