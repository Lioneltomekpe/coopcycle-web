# Réponses de référence

Établies par lecture du code et de la documentation, sans test sur une instance en marche.
Les chemins sans préfixe sont relatifs à ce dossier (`eval-code`) ; les autres commencent par `coopcycle-app/` ou `coopcycle-docs/`.

## 1. Un client peut-il annuler lui-même sa commande ?

**Réponse :** Un particulier ne peut pas annuler lui-même : ni le site ni l'application ne lui proposent de bouton, et le serveur refuserait la demande. Il doit contacter le restaurant ou la coopérative, qui annulent pour lui. En revanche, un commerce qui commande des livraisons (B2B) peut annuler lui-même une livraison depuis son espace web, tant qu'aucune de ses tâches n'est attribuée à un coursier.

**Conditions et exceptions :**
- Particulier : le refus vaut dès que la commande est passée, même si le restaurant ne l'a pas encore acceptée. Aucun délai de grâce ni réglage n'a été trouvé.
- Le restaurant concerné, les dispatchers et les administrateurs peuvent annuler, sauf si la commande est déjà terminée. Un motif « à la demande du client » est prévu.
- Commerce B2B : une seule tâche attribuée suffit à bloquer l'annulation. Il faut alors s'adresser à un dispatcher.
- Commerce B2B : l'annulation se fait sur le site ; aucun bouton n'a été trouvé dans l'application mobile.
- Boutique reliée à Shopify : annuler la commande dans Shopify annule la livraison, sans vérifier si un coursier est attribué.
- Contradiction : la documentation dit qu'une commande peut être annulée « by the client or the restaurant ». Le code ne permet pas au client de le faire lui-même.

**Sources :**
- `src/Entity/Sylius/Order.php:167-172` ; `src/Security/OrderActionsVoter.php:112-114` et `126-143` (droit d'annuler réservé au restaurant, au dispatcher et à l'administrateur)
- `src/Controller/Utils/OrderTrait.php:149-158` ; `src/Controller/ProfileController.php:251-257` ; `src/Form/OrderType.php:43-63`
- `coopcycle-app/src/navigation/checkout/OrderTracking.tsx:186-200` (le client n'a que « détails » et « aide »)
- `src/Sylius/Order/OrderInterface.php:43-47` ; `config/packages/winzou_state_machine.yaml:20-22`
- B2B : `src/Entity/Delivery.php:74-80` ; `src/Action/Delivery/Cancel.php:29-37` ; `src/Security/DeliveriesVoter.php:61` ; `src/Security/StoreVoter.php:67-70` ; `js/app/components/delivery-form/DeliveryForm.tsx:254-259` et `900-915` ; `templates/store/deliveries/form.html.twig:94`
- Shopify : `src/Api/State/ShopifyWebhookProcessor.php:119-142`
- `coopcycle-docs/docs/_food_tech/orders.md:15`

**Confiance :** Sûr

## 2. Si on annule après que le coursier a terminé ses tâches, que se passe-t-il ?

**Réponse :** Si la livraison a réussi, la commande est passée toute seule à l'état terminé et ne peut plus être annulée : le bouton disparaît et le serveur refuse. Rien ne change alors pour l'état, le prix et le paiement ; pour rendre l'argent, il faut faire un remboursement. Si la livraison a échoué, ou si seul le retrait est fait, la commande n'est pas terminée et peut encore être annulée : toutes ses tâches passent à « annulée », même celles déjà faites.

**Conditions et exceptions :**
- Plusieurs points de livraison : la commande est considérée comme terminée dès le premier point réussi.
- Un dispatcher peut encore annuler une tâche terminée, à condition qu'il reste au moins une autre tâche non annulée. En B2B, le prix est alors recalculé sans cette tâche, sauf prix fixé à la main ou livraison sans commerce. Pour un repas, le prix ne change pas.
- Annuler toutes les tâches restantes d'une commande terminée est refusé : « La commande X ne peut pas être annulée ».
- Quand l'annulation est acceptée, un paiement seulement autorisé passe à « annulé ». Un paiement déjà encaissé n'est pas remboursé automatiquement, sauf la part payée par carte cadeau, qui est recréditée.
- Un commerce B2B ne peut pas annuler une livraison dont une tâche est attribuée, donc en pratique une livraison terminée.
- Aucun test automatique ne couvre l'annulation d'une tâche déjà terminée : ce point vient de la seule lecture du code.

**Sources :**
- Passage à l'état terminé : `src/MessageHandler/Task/PickOrDrop.php:43-57`
- Refus : `config/packages/winzou_state_machine.yaml:20-22` ; `src/MessageHandler/Order/Command/CancelOrderHandler.php:31-35`
- Effets d'une annulation acceptée : `src/MessageHandler/Order/CancelTasks.php:28-30` ; `src/MessageHandler/Order/UpdateState.php:91-101` ; `config/packages/winzou_state_machine.yaml:83-85` ; `src/MessageHandler/Order/ReleaseGiftCardHold.php:54-63`
- Annulation de tâches : `src/MessageHandler/Task/Command/CancelHandler.php:32-89` ; `src/Api/State/CancelTasksProcessor.php:120-158` ; `src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php:55-101` ; `translations/messages.fr.yml:1015`
- Écrans : `js/app/foodtech/dashboard/components/ModalContent.js:238-243` ; `js/app/dashboard/components/context-menus/TasksContextMenu.js:247` et `429-434` ; `coopcycle-app/src/navigation/restaurant/Order.tsx:105-108`
- B2B : `src/Action/Delivery/Cancel.php:29-33`

**Confiance :** Sûr pour le refus après une livraison réussie et pour le cas échoué ; Probable pour le recalcul du prix après l'annulation d'une tâche terminée.

## 3. Peut-on restaurer une commande annulée par erreur ?

**Réponse :** Oui pour une commande de repas, à condition qu'elle ait été acceptée avant d'être annulée. Le restaurant, un dispatcher ou un administrateur l'ouvre dans le tableau de bord des commandes et clique sur « Restaurer » : elle redevient « acceptée », avec ses tâches et le même prix. Pour une livraison B2B, aucun écran ne restaure la commande elle-même : un dispatcher peut seulement restaurer ses tâches, et si toutes avaient été annulées, la commande reste « annulée ». Il est alors plus sûr de la recréer.

**Conditions et exceptions :**
- Une commande refusée, ou annulée avant d'avoir été acceptée, ne peut pas être restaurée. Dans le second cas, le bouton s'affiche quand même, mais le serveur renvoie une erreur.
- Le code ne prévoit aucun délai limite, et l'horaire de livraison n'est ni vérifié ni recalculé.
- Les tâches déjà faites redeviennent « terminées », les autres « à faire ». Le coursier attribué est conservé.
- Le client a déjà reçu l'e-mail d'annulation ; aucun e-mail n'est prévu lors de la restauration.
- Le paiement est à vérifier : CoopCycle le remet à « autorisé » sans interroger la banque. L'encaissement risque d'échouer si l'autorisation a expiré, ou pour un paiement Edenred, réellement annulé. Le montant d'une carte cadeau a été rendu et n'est pas bloqué à nouveau.
- B2B : si une tâche était restée active, la commande n'avait pas été annulée ; restaurer la tâche suffit, mais le prix n'est pas recalculé automatiquement.
- Application mobile : aucune fonction de restauration trouvée.
- La documentation ne parle pas de la restauration.

**Sources :**
- Bouton : `js/app/foodtech/dashboard/components/ModalContent.js:213-222` ; `js/app/foodtech/dashboard/redux/selectors.js:61-64` ; `js/app/foodtech/dashboard/redux/actions.js:274-285`
- Droits : `src/Entity/Sylius/Order.php:185-190` ; `src/Security/OrderActionsVoter.php:112-143`
- Conditions : `config/packages/winzou_state_machine.yaml:32-34` et `47-50` ; `src/Domain/Order/Workflow/Guard.php:32-36` ; `src/MessageHandler/Order/Command/RestoreOrderHandler.php:28-32`
- Effets : `src/MessageHandler/Order/UpdateState.php:104-124` ; `src/MessageHandler/Order/SendEmail.php:35` et `59-63`
- Paiement : `src/Service/StripeManager.php:250-265` ; `src/MessageHandler/Order/CancelEdenredTransaction.php:42-51` ; `src/MessageHandler/Order/ReleaseGiftCardHold.php:54-63` ; `src/Service/GiftCard/GiftCardManager.php:334-351` ; `src/MessageHandler/Order/CapturePayment.php:52-59`
- B2B : `src/Entity/Sylius/OrderRepository.php:87-96` et `142-144` ; `src/Form/OrderType.php:43-63` ; `src/Entity/Task.php:228-234` ; `src/MessageHandler/Task/Command/RestoreHandler.php:20-30` ; `js/app/dashboard/components/TaskModalContent.js:178-187` ; `src/MessageHandler/Task/Command/CancelHandler.php:71-85`

**Confiance :** Sûr pour les conditions, les écrans et les états ; Probable pour l'encaissement réel après restauration.

## 4. Le restaurant peut-il retirer ou remplacer un article en rupture ?

**Réponse :** Pas dans une commande déjà passée : aucun écran, sur le site ou dans l'application, ne permet au restaurant d'enlever un article, de le remplacer ou de changer une quantité. Il peut seulement refuser la commande entière, ou l'annuler entière une fois acceptée, avec le motif « rupture de stock ». Pour les commandes à venir, il peut en revanche désactiver lui-même un produit ou un choix d'option, sur le site ou dans l'application.

**Conditions et exceptions :**
- Refuser n'est possible que sur une nouvelle commande ; annuler reste possible tant qu'elle n'est pas terminée.
- Commande groupant plusieurs restaurants : l'application masque les boutons refuser et annuler.
- Si la commande est livrée sans l'article, un remboursement partiel est possible, mais seulement par un dispatcher ou un administrateur et une fois le paiement encaissé. Il n'est pas possible avec Edenred ni Paygreen.
- Produit désactivé : il reste visible, mais grisé. Il est retiré des paniers en cours quand ils sont recalculés, et bloque la validation s'il y est encore.
- Réactivation : l'application propose de désactiver un produit jusqu'au lendemain (minuit). Sur le site, la réactivation est manuelle.
- Restaurant relié à la caisse Zelty : les ruptures signalées par la caisse désactivent et réactivent les produits automatiquement.
- Non établi : ce qui arrive exactement à une option désactivée déjà présente dans un panier.

**Sources :**
- Commande passée : `js/app/foodtech/dashboard/components/ModalContent.js:30-48` et `224-257` ; `js/app/foodtech/dashboard/components/OrderItems.js:39-56` (articles en lecture seule) ; `coopcycle-app/src/navigation/restaurant/Order.tsx:54` et `93-123`
- Droits : `src/Security/OrderActionsVoter.php:112-114` et `138-143` ; `src/Entity/Sylius/OrderItem.php:33-46` ; `config/packages/winzou_state_machine.yaml:20-31`
- Remboursement partiel : `src/Entity/Sylius/Payment.php:26-33` ; `src/Controller/Utils/IncidentTrait.php:47-57` ; `src/Serializer/PaymentNormalizer.php:46-59`
- Catalogue : `js/app/product/list.js:42-49` ; `src/Form/ProductOptionValueType.php:52-55` ; `src/Security/ProductVoter.php:46-59` ; `coopcycle-app/src/navigation/restaurant/Products.tsx:26-55` ; `coopcycle-app/src/navigation/restaurant/ProductOptions.tsx:33-38` ; `coopcycle-app/src/redux/Restaurant/actions.ts:1001-1013` ; `src/MessageHandler/EnableProductHandler.php:16-27`
- Affichage et paniers : `templates/components/product/card/menu_item.html.twig:33-43` ; `src/Sylius/OrderProcessing/OrderDisabledProductProcessor.php:22-33` ; `src/Validator/Constraints/OrderValidator.php:41-48`
- Zelty : `src/Integration/Zelty/ZeltyDishWebhookProcessor.php:79-80`

**Confiance :** Sûr ; Probable pour le détail des paniers en cours.

## 5. Comment est calculé le prix d'une livraison B2B ?

**Réponse :** Le prix vient de la tarification rattachée au commerce : une liste de règles, chacune avec des conditions (distance, zone, poids, colis, créneau…) et un prix. Ce prix peut être fixe, par tranche (par exemple par km), par colis, ou un pourcentage. Selon le réglage choisi par la coopérative, le système garde la première règle qui correspond ou additionne toutes celles qui correspondent. Un dispatcher peut ensuite ajouter des suppléments, choisir une autre tarification ou fixer le prix à la main.

**Conditions et exceptions :**
- Les règles « par point » (chaque retrait ou dépôt) sont calculées d'abord, puis les règles « par commande ».
- Mode « première règle » : une règle au maximum par point, plus une pour la commande entière. Plusieurs règles peuvent donc s'additionner malgré le nom du mode.
- Pourcentage : il s'applique au sous-total déjà accumulé, donc l'ordre des règles compte.
- Prix par tranche : toute tranche entamée est due.
- Distance : longueur de l'itinéraire passant par tous les points non annulés, et non un rayon autour du commerce.
- Prix fixé à la main : il remplace le calcul par les règles.
- Commerce sans tarification : la livraison est créée à 0. Une tarification existe mais aucune règle ne correspond : prix à 0 aussi, et un incident demande à un dispatcher de vérifier.
- TVA : l'écran actuel de tarification demande des montants hors taxe, mais le système les enregistre et calcule taxe comprise.
- Seul un administrateur crée une tarification ou la rattache à un commerce. Le commerce voit le prix mais ne peut pas le fixer.
- La documentation est en partie périmée : elle décrit la distance comme un rayon et dit qu'une seule règle s'applique en mode « première règle ».

**Sources :**
- Choix de la tarification et cas sans prix : `src/Pricing/PricingManager.php:125-188` et `226-263`
- Règles et modes : `src/Pricing/PriceCalculationVisitor.php:57-73`, `119-168` et `184-227`
- Pourcentage : `src/Pricing/OnDemandDeliveryProductProcessor.php:259-267` et `280-315` ; tranches : `src/ExpressionLanguage/PriceRangeExpressionLanguageProvider.php:27-46` ; colis : `src/ExpressionLanguage/PricePerPackageExpressionLanguageProvider.php:16-38`
- Distance : `src/Service/DeliveryManager.php:205-221` ; `src/ExpressionLanguage/TaskExpressionLanguageVisitor.php:51-52` (inutilisable par point)
- Droits : `src/Api/State/DeliveryCreateOrUpdateProcessor.php:76-115` ; `src/Form/StoreType.php:33-41` ; `src/Controller/AdminController.php:1487-1508`
- TVA : `js/app/components/pricing-rule-set-form/price.ts:3-18` ; `src/Sylius/Taxation/TaxesProvider.php:58-66`
- `coopcycle-docs/docs/_admin/pricing_method_of_calculation.md:17` ; `coopcycle-docs/docs/_admin/pricing_rule.md:33`

**Confiance :** Sûr

## 6. Pourquoi j'ai le message « le prix n'a pas pu être calculé » ?

**Réponse :** Le plus souvent, la tarification du commerce ne donne aucun prix pour cette course : soit aucune tarification n'est rattachée au commerce, soit aucune de ses règles ne correspond (distance, poids, zone, créneau…). Dans l'espace du commerce, ce message ne bloque pas : la livraison peut être créée, mais à 0 €. La coopérative doit alors rattacher ou corriger la tarification, puis fixer le bon prix sur la commande.

**Conditions et exceptions :**
- Formulaire public de livraison, intégré à un site : le client est bloqué et ne peut pas continuer sans prix.
- Aucune règle ne correspond : la livraison est créée à 0 € et un incident « Prix à vérifier » alerte la coopérative.
- Aucune tarification rattachée : la livraison est créée à 0 € sans incident. Personne n'est donc alerté automatiquement.
- Le formulaire web affiche ce même message pour toute erreur du calcul, par exemple une panne du serveur ou du réseau. La cause n'est donc pas toujours la tarification.
- Adresse pas encore saisie ou créneau pas encore choisi : le calcul n'est pas lancé, donc ce message n'apparaît pas pour cette raison.
- Une règle portant sur une zone supprimée ou renommée ne correspond plus.
- Corriger la tarification ne corrige pas tout seul une commande déjà créée à 0 € : elle est traitée comme un prix fixé à la main. Un dispatcher doit appliquer le nouveau prix.
- Seul un administrateur peut rattacher une tarification à un commerce. Un dispatcher peut fixer un prix à la main ou choisir une autre tarification pour la livraison.

**Sources :**
- Textes : `js/app/i18n/locales/fr.json:683-684` ; `translations/validators.fr.yml:23` ; `translations/messages.fr.yml:419` et `785` ; `coopcycle-app/src/i18n/locales/fr.json:601-603`
- Écrans : `js/app/components/delivery-form/components/order/OrderOnCheckout.tsx:54-60` ; `js/app/components/delivery-form/components/order/Order.tsx:153-173` ; `js/app/components/delivery-form/hooks/useCalculatedPrice.ts:71-83` ; `coopcycle-app/src/navigation/delivery/NewDeliveryPrice.tsx:156-164`
- Causes : `src/Api/State/CalculateRetailPriceProcessor.php:112-115` et `152-167` ; `src/ExpressionLanguage/ZoneExpressionLanguageProvider.php:34-38`
- Prix à 0 et incident : `src/Pricing/PricingManager.php:140-151` et `226-263` ; `src/Pricing/PriceReviewIncidents.php:84-130` ; `src/Service/DeliveryOrderManager.php:42-64`
- Formulaire public : `src/Controller/EmbedController.php:188-195`
- Prix traité comme manuel : `src/Entity/Sylius/Order.php:2142-2154` ; `src/Api/State/DeliveryCreateOrUpdateProcessor.php:153-168`
- `src/Form/StoreType.php:33-41`

**Confiance :** Sûr

## 7. Combien la coopérative prélève-t-elle à un restaurant sur une commande ?

**Réponse :** Il n'y a pas de taux unique : le montant dépend du contrat qu'un administrateur règle pour chaque restaurant. Pour une commande livrée, la coopérative garde un pourcentage du total des articles, plus un montant pour la livraison (fixe, ou calculé par une tarification), plus le pourboire du coursier. Pour un retrait sur place, elle ne garde qu'un pourcentage, réglé séparément. Le restaurant reçoit le reste de ce que le client a payé, frais de livraison compris.

**Exemple :** 25 € d'articles, taux de 18,6 %, montant de livraison de 5,65 €, livraison payée 3,50 € par le client. Le client paie 28,50 €, la coopérative garde 4,65 + 5,65 = 10,30 €, et il reste 18,20 € au restaurant, avant frais Stripe.

**Conditions et exceptions :**
- Valeurs par défaut du contrat : tout est à 0, et le restaurant paie les frais bancaires Stripe. Une option du contrat les met à la charge de la coopérative.
- Le pourcentage porte sur les articles seuls, taxes comprises, sans la livraison ni le pourboire.
- Livraison réglée par une tarification : si celle-ci ne donne aucun prix, le montant fixe du contrat s'applique.
- Promotions : selon leur réglage, elles diminuent ou non la part de la coopérative, qui ne descend jamais sous 0.
- Emballages réutilisables : leurs frais reviennent à la coopérative avec LoopEat, et avec En Boîte Le Plat si l'option est active.
- Commande groupant plusieurs restaurants d'un hub : le contrat du hub s'applique et le reste est partagé au prorata des articles. Pour une commande d'entreprise, c'est le contrat du groupe de restaurants.
- Titres-restaurant : rien n'est prélevé automatiquement, la part de la coopérative est à facturer séparément.
- Commande annulée : rien n'est prélevé, sauf pour un retrait annulé avec le motif « client absent », qui est encaissé.
- Non établi : les taux réels de chaque coopérative, enregistrés dans sa base de données, et la façon dont la part est récupérée sur une commande payée en espèces.

**Sources :**
- Contrat et valeurs par défaut : `src/Entity/Contract.php:20-81` ; choix du contrat : `src/Entity/Sylius/Order.php:1467-1486`
- Calcul : `src/Sylius/OrderProcessing/OrderFeeProcessor.php:53`, `91-113`, `137-200` et `214-236`
- Frais Stripe et versement : `src/Service/StripeManager.php:57-60` et `119-138` ; partage entre restaurants : `src/Sylius/OrderProcessing/OrderVendorProcessor.php:66-74`
- Titres-restaurant : `src/Api/State/InvoiceLineItemAmountCalculator.php:18-26` et `45-73`
- Annulation : `src/MessageHandler/Order/UpdateState.php:91-101` ; `src/MessageHandler/Order/CapturePayment.php:34-38`
- Droits : `src/Form/RestaurantType.php:95-105` ; `templates/restaurant/form/_partials/settlement.html.twig:2-6`
- Test des 10,30 € (avec livraison offerte au client ; lu, non exécuté) : `tests/AppBundle/Sylius/OrderProcessing/OrderFeeProcessorTest.php:698-750`
- `coopcycle-docs/docs/_food_tech/restaurants/_includes/settlement.md:24-52`

**Confiance :** Sûr pour la formule et le contrat ; Impossible à établir pour les taux pratiqués par une coopérative donnée.

## 8. Si l'adresse change, le prix est-il recalculé ?

**Réponse :** Pas toujours : cela dépend de qui change l'adresse et à quel endroit. Si un commerce modifie sa livraison, ce qui est possible tant qu'elle n'est pas attribuée à un coursier, le prix est recalculé d'office. Si un dispatcher la modifie dans le formulaire de livraison, il choisit entre « Conserver le prix d'origine », coché par défaut, et « Appliquer le nouveau prix ». Si l'adresse est changée depuis la tâche dans le tableau de dispatch, ou dans le carnet d'adresses, le prix ne bouge pas.

**Conditions et exceptions :**
- Le montant ne change que si la tarification dépend de l'adresse, par exemple de la distance ou de la zone.
- Prix fixé à la main : il est conservé quand c'est le commerce qui modifie la livraison. Un dispatcher le remplace s'il choisit d'appliquer le nouveau prix.
- Aucune règle ne correspond à la nouvelle adresse : le prix passe à 0 et un incident « Prix à vérifier » est créé.
- Incident « adresse à vérifier » : corriger l'adresse depuis l'incident recalcule le prix d'office, sauf s'il a été fixé à la main.
- Nouvelle adresse proposée par un coursier dans un incident : rien ne change tant que la suggestion n'est pas acceptée ; le prix est alors recalculé.
- Livraisons récurrentes : modifier une livraison déjà créée ne change qu'elle. Modifier la récurrence agit sur les livraisons créées ensuite.
- Commande de repas : avant le paiement, les frais sont recalculés si le contrat du restaurant prévoit un tarif variable. Après la commande, il n'y a pas de recalcul.
- La documentation est périmée sur ce point : elle dit qu'un incident ne modifie pas le prix.

**Sources :**
- Formulaire : `src/Api/State/DeliveryCreateOrUpdateProcessor.php:145-176` (commerce) et `213-218`, `235-237` (dispatcher) ; `js/app/components/delivery-form/components/order/OrderEditing.tsx:126-137` et `188-258` ; `js/app/i18n/locales/fr.json:978-979`
- Distance : `src/Service/DeliveryManager.php:129` et `205-221`
- Tableau de dispatch : `src/Entity/Task.php:76-81` ; `js/app/dashboard/components/TaskModalContent.js:488-509` ; `src/Doctrine/EventSubscriber/TaskSubscriber.php:171-206`
- Carnet d'adresses : `src/Entity/Listener/AddressListener.php:20-42` ; `src/MessageHandler/CalculateRouteHandler.php:72-95` (distance seule)
- Incidents : `src/Action/Incident/IncidentAction.php:151-182`, `223-279` et `395-424`
- Aucune règle : `src/Pricing/PricingManager.php:236-263`
- Récurrences : `src/Service/DeliveryOrderManager.php:108-146`
- Repas : `src/Sylius/OrderProcessing/OrderFeeProcessor.php:56-86` ; `src/EventSubscriber/OrderSubscriber.php:110-117`
- `coopcycle-docs/docs/_admin/Incidents.md:73-74`

**Confiance :** Sûr

## 9. Une livraison annulée plusieurs jours après est-elle quand même facturée ?

**Réponse :** Non : une livraison B2B entièrement annulée n'apparaît pas dans l'écran de facturation, même si l'annulation a lieu plusieurs jours après la date prévue. Seules les commandes à l'état terminé y sont comptées, et aucun délai limite ni frais d'annulation automatique n'a été trouvé. En revanche, une livraison réellement effectuée ne peut plus être annulée en entier, et reste donc à facturer.

**Conditions et exceptions :**
- Livraison jamais réalisée et jamais annulée : elle n'est pas facturée non plus, mais l'écran signale qu'il reste des commandes en cours sur la période.
- Annulation d'une partie des tâches : la commande reste facturable une fois terminée, avec un prix recalculé, sauf s'il a été fixé à la main.
- La période de facturation suit la date prévue de la livraison, pas la date d'annulation.
- Export déjà téléchargé : le fichier ne se met pas à jour. Un changement de prix fait après l'export est à reporter à la main dans l'outil de comptabilité.
- Attention à l'export de l'écran « Livraisons » : il ne filtre pas les annulations et n'indique pas l'état. Une livraison annulée peut donc y figurer avec son montant.
- Un commerce ne peut annuler lui-même que si aucune tâche n'est attribuée ; ensuite, il doit passer par la coopérative.
- Non établi : la facture finale est émise hors de CoopCycle (Odoo ou autre outil). Le code ne dit pas si la coopérative y ajoute des frais d'annulation tardive.

**Sources :**
- Ce qui est facturable : `src/Api/State/InvoiceLineItemStateFilter.php:29-41` et `60-83` ; `src/Api/State/InvoiceLineItemsProvider.php:64-70` ; `src/Api/State/InvoiceLineItemsGroupedByOrganizationProvider.php:38`
- Période : `src/Api/Filter/OrderDateFilter.php:33-38` ; avertissement : `js/app/admin/invoicing/components/OrdersToInvoice/index.tsx:147-161`
- Annulation : `src/MessageHandler/Order/Command/CancelOrderHandler.php:31-42` (aucune condition de date) ; `config/packages/winzou_state_machine.yaml:20-22` ; `src/MessageHandler/Task/PickOrDrop.php:43-57` ; `src/MessageHandler/Task/Command/CancelHandler.php:71-89` ; `src/Action/Delivery/Cancel.php:29-33`
- Recalcul partiel : `src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php:72-111`
- Export « Livraisons » : `src/Spreadsheet/DeliveryDataExporter.php:31-73` et `169-184`
- Test (lu, non exécuté) : `features/invoicing.feature:761-793`
- `coopcycle-docs/docs/_admin/Incidents.md:67-69` ; `coopcycle-docs/docs/_admin/invoicing.md:55`

**Confiance :** Sûr pour CoopCycle ; Impossible à établir pour la facture émise ensuite dans un autre outil.

## 10. Quand le client est-il réellement débité ?

**Réponse :** Pour un repas payé par carte avec Stripe, la commande ne fait que bloquer la somme (empreinte bancaire). Le vrai débit a lieu quand le coursier valide la livraison ou, pour un retrait sur place, quand la commande est marquée comme terminée. Une commande refusée ou annulée avant ce moment n'est pas débitée.

**Conditions et exceptions :**
- Empreinte après un refus ou une annulation : aucun appel demandant à Stripe de la lever n'a été trouvé. Elle peut donc rester visible sur le compte du client ; la documentation parle d'une libération automatique après 7 jours.
- Retrait annulé avec le motif « client absent » : la somme est encaissée en totalité.
- Formulaire public de livraison : même principe, somme bloquée à la commande puis débitée à la première dépose réussie.
- Débit immédiat : lien de paiement, achat d'une carte cadeau et pawaPay. Pour Mercado Pago, c'est aussi ce qu'indique le code quand le mode différé est disponible, mais son commentaire dit l'inverse (Probable).
- Titres-restaurant et Paygreen : autorisation à la commande, encaissement à la fin, comme Stripe.
- Carte cadeau : son solde baisse dès la commande, et il est recrédité si la commande est refusée ou annulée, sauf « client absent ».
- Paiement en deux parties : les deux sont autorisées à la commande et encaissées à la fin.
- Espèces : aucun débit en ligne.
- Livraison B2B : aucun débit automatique par défaut, elle est facturée ensuite.
- Livraison échouée : elle ne déclenche pas d'encaissement.
- Encaissement en erreur : l'erreur est seulement enregistrée dans un journal technique, et le paiement est quand même marqué comme réglé dans CoopCycle.

**Sources :**
- Empreinte puis encaissement : `src/Service/StripeManager.php:178-191` et `250-268` ; `src/MessageHandler/Order/CapturePayment.php:27-60` ; `src/MessageHandler/Order/UpdateState.php:35`, `82-88` et `91-101`
- Déclencheur : `src/MessageHandler/Task/PickOrDrop.php:43-57` ; `js/app/foodtech/dashboard/components/ModalContent.js:249-253` ; `src/MessageHandler/Order/Command/CancelOrderHandler.php:37-42`
- Pas de levée d'empreinte à l'annulation : seul appel à `cancelIntent` dans `src/MessageHandler/Order/Command/CheckoutHandler.php:190` ; `coopcycle-docs/docs/_food_tech/restaurants/_includes/planning.md:27`
- Lien de paiement : `src/Controller/PublicController.php:97-103` ; formulaire public : `src/Controller/EmbedController.php:405`
- Autres moyens : `src/Payment/Gateway/Edenred.php:15-25` ; `src/Service/PaygreenManager.php:44-58` et `127` ; `src/Service/MercadopagoManager.php:85-115` ; `src/Controller/PawapayController.php:67-86` ; `src/Service/GiftCard/GiftCardPurchaseManager.php:61-71` ; `src/Service/GiftCard/GiftCardManager.php:302-310`
- Deux parties et espèces : `src/MessageHandler/Order/Command/CheckoutHandler.php:88-151`

**Confiance :** Sûr pour Stripe, le retrait, le lien de paiement et la carte cadeau ; Probable pour Mercado Pago et le délai de 7 jours.

## 11. Comment rembourser un client, en tout ou en partie ?

**Réponse :** Le remboursement se fait sur le site, par un dispatcher ou un administrateur, et passe par un incident. Il faut signaler un incident sur la commande, l'ouvrir, cliquer sur « Prendre des mesures » puis « Rembourser », déplier la ligne du paiement et valider le montant. On peut laisser le montant proposé, qui est tout ce qui reste à rembourser, ou en saisir une partie. Ce parcours fonctionne pour un paiement par carte avec Stripe déjà encaissé ; plusieurs autres moyens de paiement ne sont pas pris en charge.

**Conditions et exceptions :**
- Il faut un paiement déjà encaissé, un incident encore ouvert et une commande non annulée. Avant l'encaissement, il n'y a rien à rembourser : on annule la commande.
- Le bouton « Rembourser » de la page de la commande ne fait rien : il rappelle seulement de créer d'abord un incident.
- Le bouton « Rembourser la totalité » de l'incident reste grisé, à cause d'une erreur de calcul dans le code. Pour tout rembourser, il faut passer par chaque ligne de paiement.
- Plusieurs remboursements partiels sont possibles, dans la limite du reste.
- Edenred et Paygreen : le bouton est grisé. Mercado Pago : non pris en charge. Espèces : à rendre en dehors de CoopCycle.
- Carte cadeau : le montant est remis sur la carte, mais seul le premier remboursement est réellement crédité.
- Retrait sur place : pas de tâche de livraison, donc pas d'incident ni de remboursement par cet écran.
- L'argent part du compte Stripe du restaurant si son contrat lui fait payer les frais Stripe (réglage par défaut), sinon de celui de la coopérative.
- La « partie responsable » choisie sert au suivi des comptes, sauf pour les commandes payées par carte cadeau, où elle peut faire reprendre la part du restaurant.
- Aucun message de CoopCycle prévenant le client du remboursement n'a été trouvé.
- Livraison B2B facturée ensuite : il n'y a en général rien à rembourser ; on corrige le prix par l'incident.
- Autre possibilité pour un repas : créer depuis l'incident un avoir commercial, c'est-à-dire un code de réduction à transmettre au client.
- Application mobile : aucune fonction de remboursement trouvée.
- La documentation est périmée : elle décrit un remboursement direct depuis la page de la commande.

**Sources :**
- Page de la commande : `templates/order/_partials/payments.html.twig:30-37` ; `translations/messages.fr.yml:1942` ; `templates/order/_partials/navbar.html.twig:60-71`
- Incident : `src/Controller/Utils/IncidentTrait.php:47-57` ; `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:173-196` et `220-231`
- Écran de remboursement : `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx:36-78` et `136-139`, `153`, `180-181`
- Droits : `src/Entity/Sylius/Payment.php:26-33` ; `src/Entity/Sylius/Order.php:486-493`
- Traitement : `src/MessageHandler/Order/Command/RefundHandler.php:88-101` et `159-187` ; `src/Payment/Gateway.php:25-58` ; `src/Payment/Gateway/MercadoPago.php:29-32` ; `src/Serializer/PaymentNormalizer.php:46-59` ; `src/Service/GiftCard/GiftCardManager.php:384-390`
- Compte débité : `src/Service/StripeManager.php:57-60` et `274-301` ; `src/Entity/Contract.php:70-74`
- Avoir : `src/Api/State/CreateCreditNoteProcessor.php:35-91`
- `coopcycle-docs/docs/_food_tech/refunds.md:16` et `23-47`

**Confiance :** Sûr pour le parcours, les droits et Stripe ; Probable pour les autres moyens de paiement.

## 12. Que se passe-t-il pour le paiement si la livraison échoue (client absent à domicile) ?

**Réponse :** Rien d'automatique : une livraison marquée comme échouée ne débite pas le client, ne le rembourse pas et n'annule pas la commande. Pour un repas payé par carte, la somme reste seulement bloquée et la commande reste ouverte jusqu'à ce que quelqu'un agisse. Si on reprogramme et que la livraison réussit, le client est débité ; si on annule la commande, il ne l'est pas. Aucun écran ne permet de faire payer un repas à domicile qui n'a pas été remis.

**Conditions et exceptions :**
- Le motif d'annulation « client absent », qui encaisse la commande, est réservé au retrait sur place. Il est refusé pour une livraison à domicile.
- Attention dans l'application du coursier : signaler un incident « client absent » ne change ni la tâche ni le paiement. Si le coursier coche en plus « Valider la tâche », la livraison compte comme réussie et le client est débité.
- Livraison B2B : la commande n'est facturable qu'une fois terminée. Après un échec, un administrateur peut la terminer à la main pour la facturer, ou l'annuler pour ne pas la facturer.
- Plusieurs points de livraison : un seul point réussi suffit à terminer la commande et à déclencher l'encaissement.
- Reprogrammation tardive : l'empreinte bancaire peut avoir expiré (environ une semaine). Rien n'est alors encaissé, alors que CoopCycle affiche le paiement comme réglé.
- Edenred et carte cadeau : l'annulation libère le montant. Espèces : rien n'est encaissé en ligne.
- Le commerce B2B reçoit un e-mail en cas d'échec. Pour un repas, aucun message d'échec au client n'a été trouvé.

**Sources :**
- Échec sans effet sur la commande : `src/MessageHandler/Task/Command/MarkAsFailedHandler.php:22-60` ; `src/MessageHandler/Task/PickOrDrop.php:25` et `43-57`
- Encaissement : `src/MessageHandler/Order/CapturePayment.php:27-60` ; `src/MessageHandler/Order/UpdateState.php:82-101` ; `src/Service/StripeManager.php:187`, `260-268` et `306-309`
- Repas non terminable à la main : `src/Domain/Order/Workflow/Guard.php:10-29` ; `src/Controller/AdminController.php:395-401`
- Motif « client absent » : `src/MessageHandler/Order/Command/CancelOrderHandler.php:37-42` ; `js/app/foodtech/dashboard/components/ModalContent.js:44-48` ; `coopcycle-app/src/navigation/restaurant/OrderCancel.tsx:62-71`
- Application du coursier : `coopcycle-app/src/navigation/task/components/SubmitButton.tsx:96-135` ; `coopcycle-app/src/navigation/task/CompleteTab.tsx:131-133` et `296-304`
- Reprogrammation : `src/MessageHandler/Task/Command/RescheduleHandler.php:24-41` ; `js/app/dashboard/components/TaskModalContent.js:199-209`
- E-mail au commerce : `src/MessageHandler/Task/SendEmail.php:33-58` ; facturation : `src/Api/State/InvoiceLineItemStateFilter.php:29-41`
- Libération : `src/MessageHandler/Order/CancelEdenredTransaction.php:42-51` ; `src/MessageHandler/Order/ReleaseGiftCardHold.php:45-69`

**Confiance :** Sûr ; Probable pour le cas de l'empreinte expirée.

## 13. Le paiement en espèces est-il possible ?

**Réponse :** Oui, sous la forme d'un paiement en espèces à la livraison (« contre-remboursement »), mais il est désactivé par défaut. Il peut être ouvert à toute la plateforme par un réglage technique du serveur, ou restaurant par restaurant et commerce par commerce : un administrateur coche alors une case sur leur fiche. L'application indique au coursier le montant à encaisser, mais le logiciel ne vérifie pas que l'argent a bien été reçu.

**Conditions et exceptions :**
- La case sur la fiche du restaurant ou du commerce n'apparaît que si un second réglage technique est activé sur le serveur.
- Commande de repas : disponible sur le site et dans l'application. Le client est invité à préparer le montant exact.
- Commande groupant plusieurs restaurants : la case d'un restaurant ne suffit pas, il faut le réglage général.
- Pays : à l'installation, ce moyen de paiement n'est actif que pour le Mexique et l'Argentine. Ailleurs, avec le seul réglage général, le site propose l'option puis la refuse ; la case du restaurant lève ce blocage.
- Livraison B2B : le choix se fait à la création de la livraison. Le montant à encaisser est le prix de la livraison, pas la valeur de la marchandise.
- Repas : le paiement passe à « effectué » quand la commande est terminée, sans confirmation d'encaissement.
- Aucun plafond de montant n'a été trouvé.
- Remboursement : à faire en dehors de CoopCycle, aucun traitement propre aux espèces n'a été trouvé.
- Part de la coopérative : elle est calculée, mais n'est pas prélevée automatiquement puisque rien ne passe par la banque.
- La documentation mentionne les espèces, sans expliquer comment les activer.

**Sources :**
- Réglages : `.env.dist:70` et `78` ; `src/Form/RestaurantType.php:95` et `137-144` ; `src/Form/StoreType.php:33` et `164-171` ; `src/Entity/LocalBusiness.php:316` ; `src/Entity/Store.php:210`
- Choix proposé : `src/Form/Checkout/CheckoutPaymentType.php:119-121` ; `src/Action/Order/PaymentMethods.php:37-39` ; `src/Action/Order/Pay.php:189-213` ; `src/Entity/Sylius/Order.php:1689-1697`
- Pays : `src/Command/SetupCommand.php:252-256` et `288-294` ; `src/Controller/Utils/SelectPaymentMethodTrait.php:47-55`
- B2B : `src/Service/DeliveryOrderManager.php:161-170` ; `src/Api/State/DeliveryCreateOrUpdateProcessor.php:252-282` ; `js/app/components/delivery-form/components/order/Order.tsx:185-187`
- Pas de passage par la banque : `src/MessageHandler/Order/Command/CheckoutHandler.php:104-107` ; `src/MessageHandler/Order/CapturePayment.php:42-49` ; état : `src/MessageHandler/Order/UpdateState.php:82-88`
- Coursier : `src/Entity/TaskListRepository.php:225-226` ; `coopcycle-app/src/navigation/task/components/Details.tsx:94-107`
- Part de la coopérative : `src/Sylius/OrderProcessing/OrderFeeProcessor.php:191-209` ; `src/Api/State/InvoiceLineItemAmountCalculator.php:52-62`
- `coopcycle-docs/docs/_essentials/activities.md:24` ; `coopcycle-app/src/i18n/locales/fr.json:492-493`

**Confiance :** Sûr

## 14. Que doit faire un coursier si le client est absent ?

**Réponse :** Dans l'application, le coursier peut d'abord appeler le client depuis la fiche de la tâche. S'il ne peut pas livrer, il choisit « Signaler un incident » avec le motif « Client absent », et ajoute si besoin une note et une photo. Il ne doit pas cocher « Valider la tâche », sauf si le colis a réellement été livré, par exemple remis à un voisin avec l'accord du client. Le dispatcher est prévenu et décide de la suite : reprogrammer, annuler ou classer l'incident.

**Conditions et exceptions :**
- Accès au signalement : glisser la tâche vers la gauche, puis toucher le bouton jaune.
- Le logiciel n'impose que le motif. L'appel, la photo et la note sont facultatifs pour ce motif.
- Le signalement ne change pas l'état de la tâche : elle reste à faire tant que le dispatcher n'a pas agi.
- Si « Valider la tâche » est coché, la livraison compte comme réussie. Pour un repas payé par carte, le client est alors débité.
- Un administrateur peut donner à un commerce ou à un restaurant sa propre liste de motifs : « Client absent » peut alors ne pas y figurer.
- Sans connexion : la fiche affiche « Vous êtes déconnecté·e » à la place du bouton. Un signalement qui échoue n'est pas renvoyé automatiquement.
- Plusieurs tâches au même endroit : il faut un signalement par tâche. La sélection multiple sert seulement à les terminer.
- Aucun message automatique de CoopCycle au client pour ce signalement n'a été trouvé.
- Le temps d'attente, le nombre d'appels, le dépôt chez un voisin ou le retour du colis ne sont pas définis par le logiciel : ils dépendent des consignes de la coopérative.
- La page de documentation destinée aux coursiers est périmée : elle décrit encore un bouton « Mark task as failed ».

**Sources :**
- Parcours : `coopcycle-app/src/navigation/courier/TaskListPage.tsx:98-106`, `120-129` et `149-155` ; `coopcycle-app/src/navigation/task/components/CompleteButton.tsx:71-105` ; `coopcycle-app/src/navigation/task/Task.tsx:135-147` et `222-232` ; `coopcycle-app/src/navigation/task/components/Details.tsx:71-77` (appel)
- Formulaire : `coopcycle-app/src/navigation/task/CompleteTab.tsx:230-307` ; `coopcycle-app/src/navigation/task/components/SubmitButton.tsx:96-153` ; `coopcycle-app/src/navigation/task/utils/taskFormHelpers.ts:45-49` ; `coopcycle-app/src/redux/Courier/taskActions.ts:474-508`
- Libellés : `coopcycle-app/src/i18n/locales/fr.json:168`, `423`, `589` et `663` ; `translations/messages.fr.yml:1526`
- Motifs : `src/Action/Task/FailureReasons.php:37-72` ; `src/Resources/config/failure_reasons.yml:3-24` ; `src/Form/StoreType.php:33` et `72` ; `src/Form/RestaurantType.php:95` et `118`
- Suite côté serveur : `src/Action/Incident/CreateIncident.php:77-89` ; `src/MessageHandler/Task/Command/IncidentHandler.php:19-32` ; `src/MessageHandler/Task/PublishLiveUpdate.php:33-54` ; `src/MessageHandler/Task/PickOrDrop.php:45-57`
- Suite côté dispatcher : `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:119-149`
- `coopcycle-docs/docs/_admin/Incidents.md:49`, `114` et `120-124` ; `coopcycle-docs/docs/_app/courier.md:113-117`

**Confiance :** Sûr pour l'application ; Impossible à établir pour les consignes propres à chaque coopérative.

## 15. Comment relivrer une course échouée, et est-elle refacturée ?

**Réponse :** Un dispatcher clique sur « Replannifier » dans le tableau de dispatch, ou sur « Reprogrammer la tâche » dans l'incident, puis choisit un nouveau créneau. La même tâche redevient « à faire », sans coursier : il faut la réattribuer. Le prix ne change pas et la commande n'est comptée qu'une fois, donc le second passage n'est pas refacturé automatiquement. Pour le facturer à un commerce B2B, le dispatcher doit le faire lui-même : différence de prix depuis l'incident, supplément sur la commande, ou nouvelle livraison.

**Conditions et exceptions :**
- « Cloner » la commande (B2B) crée une nouvelle commande, avec son propre prix : elle est donc facturée en plus.
- « Dupliquer » une tâche crée une tâche isolée, sans commande ni prix : elle n'est pas facturée.
- « Restaurer » ne concerne que les tâches annulées, pas les tâches échouées.
- La commande n'est facturable qu'une fois terminée, donc après une livraison réussie, ou si un administrateur la termine à la main.
- Période de facturation : la commande garde sa date de livraison d'origine, même si la relivraison a lieu plus tard. Une course relivrée le mois suivant peut donc être oubliée si l'export du mois d'origine est déjà fait (Probable).
- Tâche annulée puis reprogrammée : si l'annulation avait baissé le prix, l'ancien prix n'est pas rétabli tout seul. Si toutes les tâches avaient été annulées, la commande reste annulée.
- Repas : la reprogrammation est possible sans supplément. La différence de prix et « Cloner » ne sont pas proposés.
- Application mobile : aucune fonction de reprogrammation trouvée.
- La documentation parle bien de reprogrammer, mais pas de la facturation du second passage.

**Sources :**
- Reprogrammer : `src/MessageHandler/Task/Command/RescheduleHandler.php:24-41` ; `src/Entity/Task.php:177-202` ; `js/app/dashboard/components/TaskModalContent.js:199-209` ; `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:119-130` ; `src/Action/Incident/IncidentAction.php:118-149` ; `js/app/i18n/locales/fr.json:153` et `603`
- Différence de prix : `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:42-56` et `149-162` ; `src/Action/Incident/IncidentAction.php:287-341` ; suppléments : `src/Api/State/DeliveryCreateOrUpdateProcessor.php:222-234`
- Cloner : `templates/order/_partials/navbar.html.twig:29-44` ; `src/Controller/Utils/StoreTrait.php:356-369` ; `src/Pricing/PricingManager.php:289-324`
- Dupliquer : `src/Entity/Task.php:874-892` ; restaurer : `js/app/dashboard/components/context-menus/TasksContextMenu.js:270-272`
- Facturation : `src/MessageHandler/Task/PickOrDrop.php:45-57` ; `src/Api/State/InvoiceLineItemStateFilter.php:29-41` ; `src/Sylius/Order/OrderFactory.php:52-62` ; `src/Api/Filter/OrderDateFilter.php:33-38`
- `coopcycle-docs/docs/_admin/Incidents.md:82` et `123`

**Confiance :** Sûr

## 16. Un incident peut-il modifier le prix, et la TVA est-elle incluse ?

**Réponse :** Signaler un incident ne change pas le prix. C'est ensuite un dispatcher ou un administrateur qui peut le modifier, à la hausse ou à la baisse, avec l'action « Appliquer une différence de prix » de la page de l'incident. L'écran propose deux champs, « Montant HT » et « Montant TTC » : remplir l'un calcule l'autre. En France, le montant enregistré est TTC, donc TVA incluse.

**Exemple :** à 20 %, une différence de 3,00 € TTC correspond à 2,50 € HT et 0,50 € de TVA. Une commande à 4,99 € passe à 7,99 €.

**Conditions et exceptions :**
- La différence de prix est réservée aux livraisons d'un commerce (B2B). Elle est grisée pour un repas, où l'écran renvoie vers un avoir ou un remboursement, et pour une commande annulée.
- Trois autres actions depuis l'incident peuvent changer le prix en B2B : accepter la suggestion d'un coursier, corriger l'adresse d'un incident « adresse à vérifier », ou annuler la tâche. Reprogrammer ne change pas le prix.
- Baisse : possible, tant que le total de la commande ne passe pas sous zéro.
- Incident fermé : le bouton « Prendre des mesures » est grisé.
- Coopérative non assujettie à la TVA : un seul champ, sans distinction HT/TTC.
- Colombie-Britannique (Canada) : la taxe s'ajoute au montant au lieu d'être incluse.
- Facturation B2B : elle reprend le prix modifié, une fois la commande terminée. L'action ne déclenche ni débit ni remboursement bancaire.
- La documentation se contredit : la page sur les incidents dit qu'un incident ne change pas le prix, celle sur la facturation dit que c'est possible. Le code confirme la seconde.

**Sources :**
- Signalement sans effet sur le prix : `src/Action/Incident/CreateIncident.php:56-92`
- Actions : `src/Action/Incident/IncidentAction.php:287-341` (différence de prix, dont refus sous zéro `307-309`), `151-182` et `223-279` (adresse), `280-285` (annulation), `395-424` (suggestion)
- Écran : `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:42-56`, `149-162` et `220-231` ; `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/ApplyPriceDiffTask.tsx:28-69` et `157-203` ; `js/app/i18n/locales/fr.json:1014-1017`
- Taxe : `src/Sylius/OrderProcessing/OrderTaxesProcessor.php:81-122` ; `src/Sylius/Taxation/TaxesProvider.php:58-66` ; `src/Resources/config/taxation.yml:7-14`
- Tests (lus, non exécutés) : `features/incidents.feature:870-924` ; `tests/AppBundle/Sylius/OrderProcessing/OrderTaxesProcessorTest.php:320-376`
- Facturation : `src/Api/State/InvoiceLineItemAmountCalculator.php:32-43` ; `src/Api/State/InvoiceLineItemStateFilter.php:29-41`
- `coopcycle-docs/docs/_admin/Incidents.md:73-74` ; `coopcycle-docs/docs/_admin/invoicing.md:69`

**Confiance :** Sûr

## 17. Le client est-il prévenu quand le coursier approche ?

**Réponse :** Pour une commande de repas, le logiciel prévoit une notification sur le téléphone quand le coursier arrive à moins de 300 mètres : « Votre livreur·se … est tout·e proche ». Elle ne concerne que les clients qui ont un compte et l'application, et elle dépend d'un programme que la coopérative doit faire tourner sur son serveur. Pour une livraison B2B, il n'y a pas d'alerte de proximité : si les SMS sont activés, le destinataire reçoit un SMS avec un lien de suivi quand le coursier démarre la course vers lui, quelle que soit la distance.

**Conditions et exceptions :**
- Alerte à 300 m : elle n'est active qu'après le retrait du repas, et le coursier attribué doit partager sa position. Aucun SMS ni e-mail n'est prévu à ce moment.
- Android, application ouverte à l'écran : d'après le code, l'alerte ne s'affiche pas.
- Non établi : si ce programme tourne chez une coopérative donnée. Aucun démarrage automatique n'a été trouvé dans les sources.
- SMS : jamais pour les repas. Il faut que la coopérative ait activé les SMS et configuré Mailjet ou Twilio, et qu'un numéro figure sur l'adresse.
- SMS : si le coursier termine la tâche sans la « démarrer » d'abord, aucun SMS ne part. Au démarrage du retrait, c'est le contact du lieu de retrait qui le reçoit.
- Suivi d'un repas : le client voit les étapes en direct, dont « Votre livreur arrive ! » dès que le coursier a récupéré la commande. Il n'y a pas de carte.
- Suivi d'une livraison B2B : la page de suivi montre la position du coursier sur une carte, une fois le retrait et le dépôt attribués. Elle ne calcule pas d'heure d'arrivée.
- La documentation ne mentionne ni l'alerte, ni ces SMS, ni la page de suivi.

**Sources :**
- Alerte à 300 m : `src/Entity/Task.php:400` ; `src/MessageHandler/Order/CreateGeofencingChannel.php:19-30` ; `src/Command/GeofencingCommand.php:56-70` (s'arrête après 10 messages par défaut) et `155-202` ; `translations/messages.fr.yml:882-883`
- Affichage Android : `coopcycle-app/src/redux/middlewares/PushNotificationMiddleware/index.ts:98-148`
- SMS : `src/MessageHandler/Task/SendSms.php:30-77` ; `src/Service/SettingsManager.php:298-326` ; `src/MessageHandler/Task/Command/StartHandler.php:23-35` ; `translations/messages.fr.yml:1167-1173`
- Suivi d'un repas : `js/app/order/details/Timeline.js:17-60` ; `js/app/i18n/locales/fr.json:190-191`
- Suivi d'une livraison : `src/Controller/PublicController.php:124-166` ; `js/app/delivery/tracking.js:43-66` ; `templates/delivery/tracking.html.twig:16-34`

**Confiance :** Sûr pour les règles et les conditions ; Probable pour la réception réelle de l'alerte à 300 m, qui dépend de l'installation.

## 18. L'attribution des courses est-elle automatique ou manuelle ?

**Réponse :** Elle est manuelle par défaut : le dispatcher choisit le coursier, dans le tableau de dispatch ou dans l'application. Aucun mécanisme choisissant tout seul le meilleur coursier selon sa position, sa disponibilité ou sa charge n'a été trouvé. Il existe une exception automatique : si un « Livreur·euse par défaut » est réglé sur un commerce, les nouvelles livraisons de ce commerce lui sont attribuées dès leur création.

**Conditions et exceptions :**
- Livreur par défaut : le réglage est vide au départ. Il concerne les livraisons B2B, pas les repas, dont l'attribution reste manuelle.
- Scan d'étiquette : un coursier qui scanne une livraison non attribuée se l'attribue. Le scan est désactivé par défaut dans l'application.
- Tâches liées : glisser une tâche d'une liste vers un coursier emmène toute la commande. Le menu permet aussi de n'attribuer que la tâche.
- Tournée : une tâche ajoutée à une tournée déjà attribuée va au même coursier.
- Import de tâches : une colonne du fichier permet d'indiquer le coursier ; c'est donc l'auteur du fichier qui choisit.
- Le bouton d'optimisation du tableau de dispatch réordonne les tâches d'un coursier déjà choisi ; il n'attribue pas de course.
- Le planning ajoute les coursiers prévus au tableau de dispatch, avec une liste vide.
- La documentation décrit un dispatch manuel ; ni le livreur par défaut ni le scan n'y ont été trouvés.

**Sources :**
- Attribution manuelle : `js/app/dashboard/redux/handleDrag.js:120-133` et `165-178` ; `js/app/dashboard/components/context-menus/TasksContextMenu.js:397-424` ; `coopcycle-app/src/navigation/dispatch/PickUser.tsx:38-59`
- Livreur par défaut : `src/Entity/Listener/DeliveryListener.php:78-96` ; `src/Resources/config/doctrine/Delivery.orm.xml:16-21` ; `src/Form/StoreType.php:223-232` ; `translations/messages.fr.yml:1457-1459` ; livraison de repas créée sans commerce : `src/Service/DeliveryManager.php:71-94`
- Scan : `src/Controller/BarcodeController.php:39-66` et `149-165` ; `coopcycle-app/src/redux/App/reducers.ts:169` ; `coopcycle-app/src/navigation/navigators/CourierNavigator.tsx:107-108`
- Tournée : `src/Doctrine/EventSubscriber/TourSubscriber.php:87-99` ; import : `src/Import/TaskImportHandler.php:134-141`
- Optimisation : `js/app/dashboard/redux/actions.js:1509-1536` ; planning : `src/Service/ShiftManager.php:61-100` ; tâches planifiées (aucune attribution) : `src/Scheduler/BaseProvider.php:29-56`
- `coopcycle-docs/docs/_web/admin/dashboard.md:12` et `42-57`

**Confiance :** Sûr

## 19. Jusqu'à quelle heure un commerçant peut-il commander pour une livraison le jour même ?

**Réponse :** Il n'y a pas d'heure limite unique : elle dépend de la « tranche horaire » que l'administrateur de la coopérative rattache au commerce. Deux réglages facultatifs jouent : une heure limite pour le jour même (« Cutoff pour le jour même »), après laquelle plus rien n'est proposé pour aujourd'hui, et un « Délai de prévenance » en heures. C'est la limite la plus précoce qui s'applique. Sans aucun de ces réglages, un créneau du jour reste proposé jusqu'à son heure de fin.

**Exemple :** créneaux 9h-12h et 14h-18h, prévenance de 2 heures, limite du jour à 11h. Le créneau 9h-12h disparaît à 10h (12h moins 2 heures), et celui de 14h-18h disparaît après 11h. La dernière commande pour le jour même se fait donc à 11h.

**Conditions et exceptions :**
- Le délai de prévenance se compte à partir de la fin du créneau, et non de son début.
- Valeurs par défaut : pas d'heure limite, pas de délai de prévenance, créneaux proposés sur 2 jours, jours ouvrés seulement.
- Week-ends et jours fériés : ils sont sautés si la tranche est limitée aux jours ouvrés, comme par défaut.
- Commerce sans tranche horaire : il choisit librement la date et l'heure, sans heure limite. L'application impose toutefois environ 1 h 30 de délai pour la livraison.
- Un dispatcher peut passer en saisie libre et ignorer ces limites.
- Si la page a été ouverte avant l'heure limite et envoyée après, le serveur refuse le créneau : « La tranche horaire sélectionnée n'est pas valide ».
- Ce contrôle ne s'applique pas aux heures saisies librement, notamment quand on modifie sur le site une livraison existante.
- La documentation est périmée sur le délai de prévenance, annoncé « COMING SOON » alors qu'il existe.
- Non établi : les heures réelles d'une coopérative donnée, enregistrées dans sa base de données.

**Sources :**
- Règle : `src/Form/Type/TimeSlotChoiceLoader.php:62-92`, `119-128` et `149-152` ; `src/Form/Type/TimeSlotChoice.php:58-76`
- Valeurs par défaut et champs : `src/Entity/TimeSlot.php:70-94` ; `src/Form/TimeSlotType.php:52-63` et `85-99` ; `translations/messages.fr.yml:699-702` et `1195-1197`
- Droits et écrans : `src/Controller/AdminController.php:2586-2589` ; `templates/store/form/_partials/settings.html.twig:61-67`
- Refus par le serveur : `src/Api/State/DeliveryProcessor.php:255-307` ; test (lu, non exécuté) : `features/deliveries.feature:1961-1999`
- Saisie libre : `js/app/components/delivery-form/components/task/TaskDateTime.tsx:55-85` ; `coopcycle-app/src/navigation/delivery/utils.tsx:114-124` ; `coopcycle-app/src/navigation/delivery/components/DateTimePicker.tsx:66`
- Test du délai (lu, non exécuté) : `tests/AppBundle/Form/Type/TimeSlotChoiceLoaderTest.php:187-213`
- `coopcycle-docs/docs/_web/admin/deliveries/timeslots.md:28-34`

**Confiance :** Sûr pour la règle ; Impossible à établir pour les heures d'une coopérative donnée.

## 20. Peut-on limiter le nombre de commandes d'un restaurant par créneau ?

**Réponse :** Oui. Un administrateur de la coopérative peut fixer, pour chaque restaurant, un nombre maximal de commandes par durée, par exemple 5 commandes toutes les 10 minutes. Le réglage se trouve dans la fiche du restaurant, onglet « Exécution », sous « Gestion des limites de commande ». Quand un horaire est plein, il n'est plus proposé et le client doit en choisir un autre. Ce n'est pas un plafond strict : dans certains cas, il peut être dépassé.

**Conditions et exceptions :**
- Par défaut, aucune limite. Le restaurateur et le dispatcher ne voient pas ce réglage.
- La limite n'agit que si le restaurant propose ses horaires en mode « au plus tôt », le mode par défaut. En mode « tranche horaire », elle est sans effet.
- Ce qui compte est l'heure prévue de retrait au restaurant, pas l'heure de la commande ni celle de la livraison.
- Une commande compte dès qu'elle est passée, même si le restaurant ne l'a pas encore acceptée. Le retrait sur place est inclus. Elle ne compte plus si elle est refusée, annulée ou déjà récupérée par le coursier.
- Le calcul regarde seulement les minutes qui suivent l'horaire visé, pas celles qui précèdent : le nombre réel peut donc dépasser un peu la limite.
- Deux clients qui paient au même moment peuvent prendre la dernière place tous les deux (Probable, non testé).
- Commande groupant plusieurs restaurants d'un hub : elle n'est ni limitée ni comptée.
- Si l'horaire choisi vient de se remplir, le client voit « L'horaire de livraison n'est plus disponible ».
- Autres moyens de ralentir les commandes : le mode rush, qui allonge le temps de préparation sans fixer de maximum, ou la fermeture jusqu'au lendemain depuis l'application.
- La documentation ne parle pas de ce réglage.

**Sources :**
- Réglage et droits : `src/Form/Restaurant/FulfillmentMethodsTrait.php:31-37` ; `templates/restaurant/form.html.twig:95-99` et `173-175` ; `translations/messages.fr.yml:160` et `167-168` ; `js/app/components/OrdersRateLimiter.js:29-60` ; `js/app/i18n/locales/fr.json:483-488`
- Calcul : `src/Utils/OrdersRateLimit.php:27-43`, `84-97` et `165-181` ; `src/MessageHandler/Order/OrdersRateLimitReactor.php:14-26` ; heure de retrait : `src/Entity/Sylius/OrderTimeline.php:142-161`
- Horaires proposés : `src/Utils/ShippingDateFilter.php:134-136` ; `src/Utils/OrderTimeHelper.php:131-145` et `167-171`
- Contrôle à la commande : `src/Validator/Constraints/ShippingTimeRangeValidator.php:67-77` ; `translations/validators.fr.yml:18` ; paiement : `src/Controller/OrderController.php:382` et `417-430` ; `src/MessageHandler/Order/Command/CheckoutHandler.php:51-72`
- Autres moyens : `config/services.yaml:786-795` ; `src/Action/Restaurant/Close.php:10-24` ; `coopcycle-app/src/i18n/locales/fr.json:233` et `249`

**Confiance :** Sûr pour l'existence, les droits et le calcul ; Probable pour le dépassement par commandes simultanées.
