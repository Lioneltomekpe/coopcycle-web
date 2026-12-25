# Tarification et frais

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Il y a deux systèmes de prix. Pour un **repas**, le contrat du restaurant fixe ce que paie le client pour la livraison et ce que garde la coopérative (commission et autres frais). Pour une **livraison de colis** (store), un jeu de règles calcule le prix.
Attention : pour un store **sans jeu de règles**, une livraison est créée à 0 € **sans incident**, sauf si un régulateur choisit un jeu de règles ou saisit un prix. S'il a un jeu de règles mais qu'aucune règle ne donne de prix, le prix est aussi 0 €, mais un incident « Prix à vérifier » est ouvert. Dans les deux cas, ce 0 € ne se corrige jamais tout seul.

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Administrateur | Créer et modifier les jeux de règles de prix. Choisir le jeu de règles d'un store. Modifier le contrat d'un restaurant, y compris qui paie les frais de paiement en ligne (src/Form/StoreType.php, src/Form/RestaurantType.php, src/Form/ContractType.php). |
| Régulateur | Sur une livraison de colis rattachée à un store : choisir un autre jeu de règles, ajouter des suppléments manuels, saisir un prix arbitraire, demander un recalcul (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Pricing/PricingManager.php). Appliquer une différence de prix depuis un incident (src/Action/Incident/IncidentAction.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx). |
| Store | Créer ses livraisons, et les modifier tant qu'aucune tâche n'est affectée à un coursier. Le prix est alors recalculé avec les règles, sauf s'il a été saisi à la main, s'il est resté au prix provisoire de 0 €, ou s'il vient d'un formulaire public ou d'un devis confirmé par l'API. Il ne peut ni choisir le jeu de règles, ni ajouter de supplément, ni saisir de prix (src/Api/State/DeliveryCreateOrUpdateProcessor.php). |
| Restaurateur | Voir le contrat de son restaurant, sans pouvoir le modifier : seul un administrateur le peut (src/Form/RestaurantType.php, templates/restaurant/form/_partials/contract_readonly.html.twig). |

## Comment ça marche

### Commande de repas
1. Le client paie : le total des produits, plus les frais de livraison, plus le pourboire éventuel, plus les éventuels frais de contenants réutilisables, moins les promotions (src/Sylius/OrderProcessing/OrderFeeProcessor.php). Les taxes sont déjà comprises dans les prix, sauf en Colombie-Britannique (Canada), où elles s'ajoutent (src/Sylius/Taxation/TaxesProvider.php, src/Sylius/OrderProcessing/OrderTaxesProcessor.php).
2. Les **frais de livraison payés par le client** viennent du contrat : un montant fixe, ou un montant calculé par un jeu de règles si l'option variable est activée. Pour une commande à emporter, ils valent 0 (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
3. La coopérative calcule ses **frais de plateforme** :
   - total des produits × taux de commission (taux « livraison » ou taux « à emporter » selon le mode),
   - plus le **montant facturé au restaurant pour la livraison** (fixe, ou calculé par règles ; 0 pour l'emporter),
   - moins les promotions qui réduisent la commission,
   - plus le pourboire, pour une commande livrée seulement,
   - plus les frais de contenants Loopeat, et ceux « En boîte le plat » si un administrateur l'a prévu ainsi sur la fiche du restaurant (src/Form/RestaurantType.php).

   Le résultat n'est jamais négatif : s'il l'est, il est ramené à 0 (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
4. Le restaurant reçoit le total payé par le client moins les frais de plateforme. Avec Mercado Pago, vérifiez que l'argent lui est bien arrivé (voir « Répartition » dans la page Paiement et remboursement). Avec Stripe, il faut aussi retirer les frais de paiement en ligne si le contrat dit que le restaurant les paie, ce qui est le choix par défaut. Pour une commande multi-restaurants, c'est toujours la coopérative qui les paie (src/Service/StripeManager.php, src/Entity/Contract.php). Exceptions : pour un paiement tout en espèces, le logiciel ne verse et ne prélève rien. La part payée en titre-restaurant est encaissée directement par le restaurant, et la coopérative lui facture ses frais à part. Avec Paygreen, les frais peuvent aussi ne pas être prélevés dans un cas particulier (voir « Répartition » dans la page Paiement et remboursement). Pour le complément par carte, voir la page Paiement et remboursement (src/Sylius/Payment/MealVoucherPaymentMethods.php).

   Le circuit de l'argent selon le prestataire, et le cas d'un restaurant sans compte de paiement relié, sont décrits dans la page Paiement et remboursement.

**Exemple** (valeurs fictives) : produits 30 €, commission 20 %, livraison facturée au restaurant 3 €, pourboire 2 €. Frais de plateforme = 30 × 20 % + 3 + 2 = 11 €.

### Livraison de colis (store)
1. Le jeu de règles utilisé est, par ordre de priorité : celui choisi par un régulateur pour cette livraison, puis celui déjà choisi pour la commande, puis celui du store (src/Pricing/PricingManager.php).
2. Chaque règle a une **condition** et un **prix**. Les conditions peuvent porter sur la distance, le poids, les colis, les adresses de collecte et de remise (zone, horaires) et le créneau. Dans une règle « par point », elles peuvent aussi porter sur le type de point (collecte ou remise) et sur son rang, par exemple à partir de la 2e remise. « Type de vélo » et « Dépôt au pas de la porte » sont classés « Obsolète » (sauf dans les « Règles héritées », décrites au point 3) : ne les utilisez plus. Le véhicule compte toujours comme un vélo. Le total des produits de la commande est aussi proposé, mais il ne sert que pour un repas, quand le contrat calcule les frais de livraison (client ou restaurant) par des règles. Pour un colis, il vaut toujours 0. Utilisez-le seulement dans une règle « livraison entière » : dans une règle ou une matrice « par point », il n'est pas lu, même pour un repas (js/app/components/pricing-rule-set-form/components/RulePickerLine/RulePickerTypeSelect.tsx, src/ExpressionLanguage/DeliveryExpressionLanguageVisitor.php, src/ExpressionLanguage/TaskExpressionLanguageVisitor.php, src/Sylius/OrderProcessing/OrderFeeProcessor.php).
3. Une règle s'applique soit à la **livraison entière**, soit à **chaque point** (chaque collecte ou remise) (src/Entity/Delivery/PricingRule.php, src/Pricing/PriceCalculationVisitor.php). Il peut rester d'anciennes « Règles héritées », déconseillées : en mode « toutes les règles », elles comptent une fois jusqu'à deux points, et une fois par point au-delà. La distance ne s'utilise que dans une règle « livraison entière », ou dans une règle héritée quand elle compte une seule fois. Dans une règle ou une grille « par point », la vraie distance n'est pas lue, même si l'écran d'une grille la propose. Le créneau ne s'utilise que dans une règle « par point » (js/app/components/pricing-rule-set-form/components/RulePickerLine/RulePickerTypeSelect.tsx, src/ExpressionLanguage/TaskExpressionLanguageVisitor.php).
4. Deux modes de calcul existent. Les règles sont lues de haut en bas, une fois pour la livraison entière et une fois pour chaque point, puis tous les résultats sont additionnés :
   - « toutes les règles qui correspondent » : chaque règle qui correspond compte ;
   - « la première règle qui correspond » : une règle au plus pour la livraison entière, **et une au plus pour chaque point**. Plusieurs règles peuvent donc s'appliquer à la même livraison. **Écart avec la doc officielle :** elle dit qu'une seule règle s'applique ([Method of calculation](https://docs.coopcycle.org/en/admin/pricing_method_of_calculation)).

   (src/Pricing/PriceCalculationVisitor.php, src/Form/PricingRuleSetType.php).
5. Quatre formes de prix sont possibles (src/Pricing/PriceExpressionParser.php) :
   - **fixe** ;
   - **par palier** : un prix pour chaque tranche entamée au-delà d'un seuil. Par exemple 4,50 € par tranche de 2 km entamée au-delà de 2,5 km. Jusqu'au seuil inclus, la règle ajoute 0 €, **mais compte comme trouvée** : en mode « première règle », les suivantes ne sont pas lues. Si rien d'autre ne donne de prix, la livraison est à 0 €, avec ou sans incident selon le cas (voir les questions fréquentes). Prévoyez une règle de base. La règle peut aussi être multipliée par le nombre d'unités de volume des colis. Ce n'est le nombre de colis que si chaque type de colis vaut 1 unité de volume. Sans colis, la règle ajoute alors 0 €. **Non vérifié car nécessitant un test :** d'après le code, le choix « par unité de volume (toute la livraison) » n'ajoute aucun prix ; choisissez « par unité de volume » (src/ExpressionLanguage/PriceRangeExpressionLanguageProvider.php, src/ExpressionLanguage/PackagesResolver.php, src/ExpressionLanguage/ExpressionLanguage.php, js/app/components/pricing-rule-set-form/components/PriceRangeEditor.tsx) ;
   - **par colis** : un prix par colis d'un type donné, avec un prix réduit à partir d'un certain nombre de colis (src/ExpressionLanguage/PricePerPackageExpressionLanguageProvider.php) ;
   - **pourcentage** : une majoration ou une remise. Dans une règle « livraison entière », elle porte sur le prix de tous les points et des règles « livraison entière » placées avant. Dans une règle « par point », elle ne porte que sur le prix de ce point, et seulement sur les règles placées avant (src/Pricing/OnDemandDeliveryProductProcessor.php). **Non vérifié car nécessitant un test :** d'après le code, un pourcentage appliqué à un prix de 0 € donne un montant faux : +10 % ajouterait 110 €. Placez toujours un prix avant un pourcentage, et ajoutez une condition pour qu'il ne touche pas un point sans prix (src/Entity/Sylius/ProductVariant.php).
6. Une **grille de prix (matrice)** n'est qu'un outil de saisie : chaque case remplie devient une règle du jeu, modifiable seulement depuis la grille. Une case vide ne crée aucune règle. Les règles d'une grille sont placées avant toutes les autres (src/Entity/Delivery/PricingMatrix.php, src/Pricing/Matrix/PricingMatrixRuleGenerator.php).

## Règles et cas particuliers

**Quand le prix ne peut pas être calculé**
- Si aucun jeu de règles n'est configuré (ni pour la livraison, ni pour le store), la livraison est créée à **0 €**, avec le libellé « Contactez-nous pour plus de détails ». **Aucun incident n'est ouvert.** Le formulaire de livraison affiche « Le prix n'a pas pu être calculé », et la fiche du store signale à un administrateur, et à lui seul, qu'il n'a pas de tarification. Une livraison créée sans ce formulaire (API, import, récurrence) n'affiche rien et peut être facturée 0 € : vérifiez que chaque store a un jeu de règles (src/Pricing/PricingManager.php, translations/messages.fr.yml, js/app/components/delivery-form/components/order/OrderOnCheckout.tsx, templates/store/form/_partials/settings.html.twig).
- Si un jeu de règles existe mais qu'aucune règle ne donne de prix, la livraison est créée quand même, au prix provisoire de **0**. Un incident « Prix à vérifier » est ouvert sur la collecte pour qu'un régulateur fixe le prix. Si l'incident ne peut pas être créé, l'erreur est seulement notée dans les journaux : la livraison reste à 0 € sans incident (src/Pricing/PricingManager.php, src/Pricing/PriceReviewIncidents.php). Exception, dans ce cas comme sans jeu de règles : un formulaire public de livraison refuse la demande, sans créer ni livraison ni incident (src/Controller/EmbedController.php).
- **Ce prix provisoire de 0 € n'est jamais recalculé tout seul.** Dans les deux cas ci-dessus, le logiciel l'enregistre comme un prix saisi à la main. Il reste donc à 0 € quand le store modifie la livraison, quand une tâche est annulée ou quand une adresse est corrigée, même si le store a reçu un jeu de règles entre-temps (src/Pricing/PricingManager.php, src/Entity/Sylius/Order.php, src/Api/State/DeliveryCreateOrUpdateProcessor.php).
- Pour le corriger, un régulateur ouvre la livraison. Il choisit « Appliquer le nouveau prix » (proposé quand les règles donnent maintenant un autre prix), ou une autre tarification, ou il saisit un prix (js/app/components/delivery-form/components/order/OrderEditing.tsx, js/app/components/delivery-form/components/order/PriceAdjustments.tsx). Il peut aussi appliquer une différence de prix depuis un incident (voir plus bas).
- **Livraison récurrente** : elle peut avoir son propre prix fixe ou son propre jeu de règles, utilisé à la place de celui du store. Sinon, les règles ci-dessus s'appliquent à chaque commande créée (src/Service/DeliveryOrderManager.php). L'écran des récurrences affiche un avertissement seulement quand un jeu de règles est utilisé mais qu'aucune règle ne donne de prix. S'il n'y a ni prix fixe ni jeu de règles (pour la récurrence comme pour le store), il affiche seulement 0 €, sans avertissement : les commandes seront créées à 0 € sans incident (src/Controller/Utils/StoreTrait.php, templates/_partials/recurrence_rule/list.html.twig, src/Service/DeliveryOrderManager.php, src/Pricing/PricingManager.php). **Non vérifié :** d'après le code, si une autre récurrence de la même date échoue pendant la création, l'incident « Prix à vérifier » peut ne pas être ouvert. Vérifiez alors les commandes à 0 € (src/MessageHandler/GenerateOrdersForDateHandler.php, src/EventSubscriber/PriceReviewIncidentsSubscriber.php).
- Pour un repas avec frais variables : si le calcul échoue, le logiciel utilise le montant fixe du contrat (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

**Quand le prix est recalculé**
- Quand un store modifie sa livraison, le prix est recalculé. Les suppléments ajoutés par un régulateur sont conservés. Exception, d'après le code : si un administrateur a depuis modifié le nom ou le prix du supplément, ou l'a supprimé, il disparaît du prix au recalcul. Vérifiez alors le prix (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Entity/Sylius/Order.php, src/Service/PricingRuleSetManager.php).
- Quand un régulateur modifie une livraison, le prix ne change que s'il le demande : changement de jeu de règles, demande de recalcul, prix arbitraire ou changement de suppléments. **Non vérifié car nécessitant un test :** d'après le code, changer seulement les suppléments peut fausser le prix dans trois cas : si le jeu de règles contient un pourcentage ; si une règle « livraison entière » qui avait servi au calcul a depuis été modifiée ou supprimée (sa part disparaît) ; si le prix a été saisi à la main, ou vient d'un formulaire public ou d'un devis confirmé par l'API (il est effacé, il ne reste que les suppléments). Vérifiez le total après l'enregistrement (src/Pricing/PriceUpdateVisitor.php, src/Pricing/OnDemandDeliveryProductProcessor.php). Si le régulateur ne demande aucun de ces changements, l'ancien prix est gardé. Saisir un prix efface le jeu de règles choisi pour cette livraison (src/Api/State/DeliveryCreateOrUpdateProcessor.php).
- Quand un régulateur annule une tâche, ou corrige une adresse depuis un incident, le trajet et le prix sont recalculés. Cela ne s'applique pas aux commandes de repas (src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php, src/Action/Incident/IncidentAction.php).
- Dans tous ces cas, trois prix ne bougent pas d'eux-mêmes : un prix saisi à la main, le prix provisoire de 0 €, et le prix d'une commande venue d'un formulaire public ou d'un devis confirmé par l'API (src/Entity/Sylius/Order.php, src/Controller/EmbedController.php, src/Action/Delivery/ConfirmQuote.php). Deux exceptions. Changer seulement les suppléments peut effacer un prix saisi à la main ou venu d'un formulaire public ou d'un devis (voir plus haut). Et accepter une suggestion de modification depuis un incident force le recalcul et remplace ces trois prix. Attention, d'après le code : pour une livraison sans store, le prix passe alors à 0 €, avec un incident « Prix à vérifier ». Pour un store sans jeu de règles, il passe aussi à 0 €, sans incident, sauf si un jeu de règles a été choisi pour cette livraison. Vérifiez le prix après avoir accepté (src/Action/Incident/IncidentAction.php, src/Pricing/PricingManager.php).
- Les tâches annulées ne comptent plus dans le calcul (src/Pricing/PriceCalculationVisitor.php).

**Créneaux et prix**
- Si une livraison n'a pas de créneau explicite, le logiciel cherche un créneau du store qui correspond exactement à ses horaires, pour que les règles basées sur le créneau fonctionnent. S'il n'en trouve pas, il continue sans créneau. Une règle « créneau égal à » ne s'applique alors pas, mais une règle « créneau différent de » s'applique : la doc officielle la conseille en secours ([Pricing rule](https://docs.coopcycle.org/en/admin/pricing_rule)) (src/ExpressionLanguage/TaskExpressionLanguageVisitor.php, src/Pricing/PricingManager.php).

**Différence de prix appliquée depuis un incident**
- Pour une **livraison de colis** rattachée à un store et dont la commande n'est pas annulée, un régulateur peut ajouter ou retirer un montant sur la commande liée à l'incident. Le total ne peut pas devenir négatif (src/Action/Incident/IncidentAction.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx).
- **Si le client a déjà payé en ligne** (lien de paiement, formulaire public), changer le prix ne change pas la somme prise sur sa carte. Pour une baisse, remboursez aussi la différence depuis l'incident (avec un formulaire public, attendez que la commande soit terminée). Un second paiement, au nouveau prix, peut apparaître dans la liste : il n'a rien encaissé. Choisissez celui qui porte la somme payée par le client. **Pour ramener le prix à 0 €, remboursez avant de changer le prix :** ensuite, le remboursement n'est plus proposé. Pour une hausse, réglez la différence en dehors du logiciel : le lien n'accepte pas de second paiement (src/Sylius/OrderProcessing/OrderPaymentProcessor.php, src/Controller/PublicController.php, src/Controller/Utils/IncidentTrait.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).
- Pour un repas, ou une livraison sans store (formulaire public non rattaché), le bouton est grisé. Pour un repas, faites un avoir ou un remboursement. Pour une livraison sans store, faites un remboursement, une fois la commande terminée : l'écran propose aussi un avoir mais, d'après le code, sa création échoue. Voir la page Paiement et remboursement (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx, src/Controller/Utils/IncidentTrait.php, src/Api/State/CreateCreditNoteProcessor.php).

**Promotions sur un repas**
- Une promotion est à la charge soit du restaurant, soit de la coopérative. Dans ce second cas, elle réduit les frais de plateforme, qui s'arrêtent à 0. **Au-delà, le surplus réduit la part du restaurant** (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
- Promotion créée depuis la fiche d'un restaurant : le **restaurant** la supporte, sauf si la case « Diminuer les frais de plateforme » est cochée. Elle est décochée par défaut, et seuls les régulateurs et administrateurs la voient. Attention : d'après le code, si le restaurateur modifie ensuite cette promotion et l'enregistre, la case est décochée sans avertissement. C'est alors le restaurant qui la supporte (src/Form/Sylius/Promotion/RestaurantPromotionType.php, src/Controller/Utils/RestaurantTrait.php).
- Avoir, ou autre promotion sans ce réglage : la **coopérative** la supporte, dans la même limite (src/Sylius/OrderProcessing/OrderFeeProcessor.php, src/Api/State/CreateCreditNoteProcessor.php).

**Contenants réutilisables**
- Ils entrent dans le total payé par le client : une consigne par contenant si le restaurant utilise le système de consignes, ou des frais de traitement par commande avec Loopeat, si ces frais sont configurés. Selon la configuration, ces frais Loopeat s'appliquent à chaque commande avec contenants, ou seulement quand le client en rend. Par défaut, le client choisit s'il veut ces contenants : sinon, rien n'est ajouté. Le restaurant peut aussi les rendre obligatoires (src/Entity/LocalBusiness.php). Rien n'est ajouté pour une commande multi-restaurants (src/Sylius/OrderProcessing/OrderDepositRefundProcessor.php).

**Pourboire**
- Pour une commande livrée, le pourboire est compté dans les frais de plateforme, donc gardé par la coopérative. Pour une commande à emporter, il ne l'est pas : il reste dans la part du restaurant (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

- **Reversement au coursier : le logiciel ne le fait pas, cela se règle en dehors.** Il fournit seulement le montant : dans le détail de la commande (templates/_partials/order/items.html.twig), dans la colonne « Pourboire » de l'export des commandes (src/Utils/RestaurantStats.php) et dans la colonne « Tips » du fichier de facturation standard (src/Api/Dto/InvoiceLineItem.php). L'export de paie n'en tient pas compte (src/Service/Shift/PayrollExporter.php). Recherche faite dans src/, js/app/ et l'application mobile. Certaines coopératives versent chaque pourboire au coursier concerné, d'autres les mettent en commun ([doc officielle, Data analytics](https://docs.coopcycle.org/en/admin/data-analytics/)).

**TVA**
- Repas : chaque produit est taxé selon la catégorie de taxe choisie sur sa fiche ([doc officielle, Products](https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/)). Un menu importé de la caisse Zelty peut être réparti sur plusieurs taux, sans changer le total payé (src/Integration/Zelty/ZeltyMenuVatVentilator.php).
- Frais de livraison d'un repas et différences de prix appliquées depuis un incident : taxés au taux « service », ou exonérés si le réglage « Assujetti à la TVA » est désactivé (src/Sylius/OrderProcessing/OrderTaxesProcessor.php, src/Form/SettingsType.php).
- Stores facturés avec Odoo : seuls les prix hors taxes sont exportés. La TVA est calculée dans Odoo ([doc officielle, Invoicing](https://docs.coopcycle.org/en/admin/invoicing/)).

## Ce qui dépend de votre coopérative

| Réglage | Où | Source |
|---|---|---|
| Montant de livraison payé par le client (fixe ou par règles) | Contrat du restaurant | src/Form/ContractType.php |
| Montant de livraison facturé au restaurant (fixe ou par règles) | Contrat du restaurant | src/Form/ContractType.php |
| Taux de commission, livraison et à emporter | Contrat du restaurant | src/Form/ContractType.php |
| Qui paie les frais de paiement en ligne : restaurant (par défaut) ou coopérative. Pris en compte seulement avec Stripe | Contrat, réglages avancés | src/Entity/Contract.php, src/Form/ContractType.php, src/Service/StripeManager.php |
| Jeux de règles de prix, leurs règles, matrices et suppléments manuels | Administration | src/Form/PricingRuleSetType.php |
| Jeu de règles attribué à chaque store | Fiche store (administrateur) | src/Form/StoreType.php |
| Méthode de facturation : à l'unité ou en pourcentage du montant. Simple indication, sans effet sur les prix. Elle n'est reprise que dans l'export technique des commandes, lancé sur le serveur, pas dans l'export téléchargé depuis le site | Fiche restaurant ou store (administrateur). Visible seulement si l'option de facturation est activée sur l'instance, ce qui n'est pas le cas par défaut | src/Form/LocalBusinessType.php, .env.dist, src/Utils/RestaurantStats.php, src/Command/ExportOrdersCommand.php |
| Assujetti à la TVA ou non | Réglages (administrateur) | src/Form/SettingsType.php |

**Écart avec la doc officielle :** elle demande d'activer ou non le montant variable pour le client et pour le restaurant en même temps ([Settlement](https://docs.coopcycle.org/en/food-tech/restaurants/general-settings/#settlement)). Le logiciel accepte deux choix différents (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

Pour une commande multi-restaurants, les montants de livraison et les taux de commission viennent du contrat du hub, pas de ceux des restaurants. Pour une commande passée avec un compte entreprise, même chez un seul restaurant, ils viennent du contrat du groupe de restaurants lié à ce compte (src/Entity/Sylius/Order.php, src/Sylius/OrderProcessing/OrderFeeProcessor.php, src/Form/HubType.php).

Par défaut, un nouveau contrat a tous ses montants et taux à 0. Remplissez aussi celui du hub ou du groupe de restaurants : ceux des restaurants n'y sont pas repris. Pour une commande d'un seul restaurant, c'est par défaut le restaurant qui paie les frais de paiement en ligne (src/Entity/Contract.php, src/Service/StripeManager.php).

## Questions fréquentes

**Une livraison est à 0 €, est-ce normal ?**
Les causes les plus fréquentes : le store n'a pas de jeu de règles, et aucun incident n'est créé. Ou aucune règle ne donne de prix (aucune ne correspond, ou seulement une règle par palier sous son seuil), et un incident « Prix à vérifier » doit exister. Ou bien les règles ont donné 0 €, par exemple une règle fixe à 0 € ou un palier exactement à son seuil, et aucun incident n'est créé (src/Pricing/PriceCalculationVisitor.php). Dans tous les cas, corriger les règles ne suffit pas à changer les livraisons déjà créées. Un régulateur doit corriger le prix de chacune, depuis la livraison ou depuis un incident.

**Le store a modifié sa livraison et le prix a changé, pourquoi ?**
Le logiciel a recalculé le prix avec les règles, d'après la livraison modifiée. Trois prix ne changent pas : un prix saisi à la main par un régulateur, le prix provisoire de 0 €, et le prix d'une commande venue d'un formulaire public ou d'un devis confirmé par l'API.

**Comment faire un prix spécial pour un client ?**
Un régulateur peut saisir un prix arbitraire sur la livraison, ou choisir un autre jeu de règles pour cette livraison.

**Qui supporte une promotion sur un repas ?**
Le restaurant, si la promotion a été créée depuis sa fiche sans cocher « Diminuer les frais de plateforme ». La coopérative, si la case est cochée, ou s'il s'agit d'un avoir, d'une récompense de fidélité ou de parrainage, ou d'une promotion créée pour toute la plateforme, mais seulement jusqu'au montant de ses frais de plateforme. Le surplus est pour le restaurant.

**Que paie le client pour une commande à emporter ?**
Les produits, moins les promotions, plus le pourboire et les frais de contenants réutilisables éventuels. En Colombie-Britannique (Canada), les taxes s'ajoutent. Aucun frais de livraison. La commission « à emporter » est prise sur la part du restaurant.

**Le calcul variable d'un contrat repas a échoué, que paie le client ?**
Le montant fixe du contrat.

## Sources
- .env.dist
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx
- js/app/components/delivery-form/components/order/OrderEditing.tsx
- js/app/components/delivery-form/components/order/OrderOnCheckout.tsx
- js/app/components/delivery-form/components/order/PriceAdjustments.tsx
- js/app/components/pricing-rule-set-form/components/PriceRangeEditor.tsx
- js/app/components/pricing-rule-set-form/components/RulePickerLine/RulePickerTypeSelect.tsx
- src/Action/Delivery/ConfirmQuote.php
- src/Action/Incident/IncidentAction.php
- src/Api/Dto/InvoiceLineItem.php
- src/Api/State/CreateCreditNoteProcessor.php
- src/Api/State/DeliveryCreateOrUpdateProcessor.php
- src/Command/ExportOrdersCommand.php
- src/Controller/EmbedController.php
- src/Controller/PublicController.php
- src/Controller/Utils/IncidentTrait.php
- src/Controller/Utils/RestaurantTrait.php
- src/Controller/Utils/StoreTrait.php
- src/Entity/Contract.php
- src/Entity/Delivery/PricingMatrix.php
- src/Entity/Delivery/PricingRule.php
- src/Entity/Delivery/PricingRuleSet.php
- src/Entity/LocalBusiness.php
- src/Entity/Sylius/Order.php
- src/Entity/Sylius/ProductVariant.php
- src/EventSubscriber/PriceReviewIncidentsSubscriber.php
- src/ExpressionLanguage/DeliveryExpressionLanguageVisitor.php
- src/ExpressionLanguage/ExpressionLanguage.php
- src/ExpressionLanguage/PackagesResolver.php
- src/ExpressionLanguage/PricePerPackageExpressionLanguageProvider.php
- src/ExpressionLanguage/PriceRangeExpressionLanguageProvider.php
- src/ExpressionLanguage/TaskExpressionLanguageVisitor.php
- src/Form/ContractType.php
- src/Form/HubType.php
- src/Form/LocalBusinessType.php
- src/Form/PricingRuleSetType.php
- src/Form/RestaurantType.php
- src/Form/SettingsType.php
- src/Form/StoreType.php
- src/Form/Sylius/Promotion/RestaurantPromotionType.php
- src/Integration/Zelty/ZeltyMenuVatVentilator.php
- src/MessageHandler/GenerateOrdersForDateHandler.php
- src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php
- src/Pricing/Matrix/PricingMatrixRuleGenerator.php
- src/Pricing/OnDemandDeliveryProductProcessor.php
- src/Pricing/PriceCalculationVisitor.php
- src/Pricing/PriceExpressionParser.php
- src/Pricing/PriceReviewIncidents.php
- src/Pricing/PriceUpdateVisitor.php
- src/Pricing/PricingManager.php
- src/Service/DeliveryOrderManager.php
- src/Service/PricingRuleSetManager.php
- src/Service/Shift/PayrollExporter.php
- src/Service/StripeManager.php
- src/Sylius/OrderProcessing/OrderDepositRefundProcessor.php
- src/Sylius/OrderProcessing/OrderFeeProcessor.php
- src/Sylius/OrderProcessing/OrderPaymentProcessor.php
- src/Sylius/OrderProcessing/OrderTaxesProcessor.php
- src/Sylius/Payment/MealVoucherPaymentMethods.php
- src/Sylius/Taxation/TaxesProvider.php
- src/Utils/RestaurantStats.php
- templates/_partials/order/items.html.twig
- templates/_partials/recurrence_rule/list.html.twig
- templates/restaurant/form/_partials/contract_readonly.html.twig
- templates/store/form/_partials/settings.html.twig
- translations/messages.fr.yml

Documentation officielle :
- https://docs.coopcycle.org/en/admin/invoicing/
- https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/
- https://docs.coopcycle.org/en/admin/data-analytics/
- https://docs.coopcycle.org/en/admin/pricing_method_of_calculation
- https://docs.coopcycle.org/en/admin/pricing_rule
- https://docs.coopcycle.org/en/food-tech/restaurants/general-settings/
