# Tarification et frais

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Il y a deux systèmes de prix. Pour un **repas**, le contrat du restaurant fixe ce que paie le client pour la livraison et ce que garde la coopérative (commission et autres frais). Pour une **livraison de colis** (store), un jeu de règles calcule le prix.
Attention : un store **sans jeu de règles** obtient des livraisons à 0 €, **sans aucune alerte**. S'il a un jeu de règles mais qu'aucune règle ne correspond, le prix est aussi 0 €, mais un incident « prix à revoir » est ouvert.

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Administrateur | Créer et modifier les jeux de règles de prix. Choisir le jeu de règles d'un store. Modifier le contrat d'un restaurant, y compris qui paie les frais de paiement en ligne (src/Form/StoreType.php, src/Form/RestaurantType.php, src/Form/ContractType.php). |
| Régulateur | Sur une livraison de colis : choisir un autre jeu de règles, ajouter des suppléments manuels, saisir un prix arbitraire, demander un recalcul (src/Api/State/DeliveryCreateOrUpdateProcessor.php). Appliquer une différence de prix depuis un incident (src/Action/Incident/IncidentAction.php). |
| Store | Créer et modifier ses livraisons. Le prix est toujours recalculé avec les règles. Il ne peut ni choisir le jeu de règles, ni ajouter de supplément, ni saisir de prix (src/Api/State/DeliveryCreateOrUpdateProcessor.php). |
| Restaurateur | Ne voit pas le contrat : il est réservé à l'administrateur (src/Form/RestaurantType.php). |

## Comment ça marche

### Commande de repas
1. Le client paie : le total des produits, plus les frais de livraison, plus le pourboire éventuel, plus les éventuels frais de contenants réutilisables, moins les promotions (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
2. Les **frais de livraison payés par le client** viennent du contrat : un montant fixe, ou un montant calculé par un jeu de règles si l'option variable est activée. Pour une commande à emporter, ils valent 0 (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
3. La coopérative calcule ses **frais de plateforme** :
   - total des produits × taux de commission (taux « livraison » ou taux « à emporter » selon le mode),
   - plus le **montant facturé au restaurant pour la livraison** (fixe, ou calculé par règles ; 0 pour l'emporter),
   - moins les promotions qui réduisent la commission,
   - plus le pourboire, pour une commande livrée seulement,
   - plus les frais de contenants Loopeat, et ceux « En boîte le plat » si le restaurant l'a prévu ainsi.

   Le résultat n'est jamais négatif : s'il l'est, il est ramené à 0 (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
4. Le restaurant reçoit le total payé par le client moins les frais de plateforme. S'il n'a pas de compte de paiement relié, l'argent payé par carte reste sur le compte de la coopérative et sa part se règle en dehors du logiciel, sauf pour une commande payée en partie par carte cadeau (src/Service/StripeManager.php, src/Service/GiftCard/GiftCardSettlement.php). Voir la page Paiement et remboursement.

**Exemple** (valeurs fictives) : produits 30 €, commission 20 %, livraison facturée au restaurant 3 €, pourboire 2 €. Frais de plateforme = 30 × 20 % + 3 + 2 = 11 €.

### Livraison de colis (store)
1. Le jeu de règles utilisé est, par ordre de priorité : celui choisi par un régulateur pour cette livraison, puis celui déjà choisi pour la commande, puis celui du store (src/Pricing/PricingManager.php).
2. Chaque règle a une **condition** et un **prix**. Les conditions peuvent porter sur la distance, le poids, le type de véhicule, les colis, les adresses de collecte et de remise (zone, horaires, remise à la porte), le créneau et le total de la commande (src/ExpressionLanguage/ExpressionLanguage.php, src/ExpressionLanguage/DeliveryExpressionLanguageVisitor.php, src/ExpressionLanguage/TaskExpressionLanguageVisitor.php).
3. Une règle s'applique soit à la **livraison entière**, soit à **chaque point** (chaque collecte ou remise) (src/Entity/Delivery/PricingRule.php, src/Pricing/PriceCalculationVisitor.php).
4. Deux modes de calcul existent : « la première règle qui correspond » ou « toutes les règles qui correspondent » (additionnées). Les règles sont lues de haut en bas (src/Pricing/PriceCalculationVisitor.php, src/Form/PricingRuleSetType.php).
5. Quatre formes de prix sont possibles (src/Pricing/PriceExpressionParser.php) :
   - **fixe** ;
   - **par palier** : un prix pour chaque tranche entamée au-delà d'un seuil. Par exemple 4,50 € par tranche de 2 km entamée au-delà de 2,5 km. Jusqu'au seuil inclus, la règle vaut 0. La règle peut aussi être multipliée, par exemple par le nombre de colis (src/ExpressionLanguage/PriceRangeExpressionLanguageProvider.php) ;
   - **par colis** : un prix par colis d'un type donné, avec un prix réduit à partir d'un certain nombre de colis (src/ExpressionLanguage/PricePerPackageExpressionLanguageProvider.php) ;
   - **pourcentage** : une majoration ou une remise appliquée au sous-total déjà calculé par les lignes précédentes (src/Pricing/OnDemandDeliveryProductProcessor.php).
6. Une **grille de prix (matrice)** n'est qu'un outil de saisie : chaque case devient une règle ordinaire du jeu (src/Entity/Delivery/PricingMatrix.php).

## Règles et cas particuliers

**Quand le prix ne peut pas être calculé**
- Si aucun jeu de règles n'est configuré (ni pour la livraison, ni pour le store), la livraison est créée à **0 €**, avec le libellé « Contactez-nous pour plus de détails ». **Aucun incident n'est ouvert.** Elle peut donc être facturée 0 € sans que personne ne soit alerté : vérifiez que chaque store a un jeu de règles (src/Pricing/PricingManager.php, translations/messages.fr.yml).
- Si un jeu de règles existe mais qu'aucune règle ne correspond, la livraison est créée quand même, au prix provisoire de **0**. Un incident « prix à revoir » est ouvert sur la collecte pour qu'un régulateur fixe le prix. Si l'incident ne peut pas être créé, l'erreur est seulement notée dans les journaux : la livraison reste à 0 € sans alerte (src/Pricing/PricingManager.php, src/Pricing/PriceReviewIncidents.php).
- Pour une livraison récurrente, l'écran des récurrences signale celles dont le prix ne se calcule plus. À la création des commandes, le même mécanisme s'applique : prix 0, avec un incident seulement si un jeu de règles existe (src/Controller/Utils/StoreTrait.php, src/Service/DeliveryOrderManager.php).
- Pour un repas avec frais variables : si le calcul échoue, le logiciel utilise le montant fixe du contrat (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

**Quand le prix est recalculé**
- Quand un store modifie sa livraison, le prix est toujours recalculé. Les suppléments ajoutés par un régulateur sont conservés. Un prix saisi à la main reste inchangé (src/Api/State/DeliveryCreateOrUpdateProcessor.php).
- Quand un régulateur modifie une livraison, le prix ne change que s'il le demande : changement de jeu de règles, demande de recalcul, prix arbitraire ou changement de suppléments. Sinon l'ancien prix est gardé (src/Api/State/DeliveryCreateOrUpdateProcessor.php).
- Quand un régulateur annule une tâche, ou corrige une adresse depuis un incident, le trajet et le prix sont recalculés. Un prix saisi à la main est conservé. Cela ne s'applique pas aux commandes de repas (src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php, src/Action/Incident/IncidentAction.php).
- Les tâches annulées ne comptent plus dans le calcul (src/Pricing/PriceCalculationVisitor.php).

**Créneaux et prix**
- Si une livraison n'a pas de créneau explicite, le logiciel cherche un créneau du store qui correspond exactement à ses horaires, pour que les règles basées sur le créneau fonctionnent. S'il n'en trouve pas, il continue sans créneau. Les règles qui dépendent du créneau ne s'appliquent alors pas (src/Pricing/PricingManager.php).

**Différence de prix appliquée depuis un incident**
- Un régulateur peut ajouter ou retirer un montant sur la commande liée à un incident. Le total ne peut pas devenir négatif (src/Action/Incident/IncidentAction.php).

**Promotions sur un repas**
- Une promotion est supportée soit par la coopérative (elle réduit ses frais de plateforme), soit par le restaurant (src/Sylius/OrderProcessing/OrderFeeProcessor.php).
- Promotion créée depuis la fiche d'un restaurant : le **restaurant** la supporte, sauf si la case « Diminuer les frais de plateforme » est cochée. Elle est décochée par défaut, et seuls les régulateurs et administrateurs la voient (src/Form/Sylius/Promotion/RestaurantPromotionType.php).
- Avoir, ou autre promotion sans ce réglage : la **coopérative** la supporte (src/Sylius/OrderProcessing/OrderFeeProcessor.php, src/Api/State/CreateCreditNoteProcessor.php).

**Contenants réutilisables**
- Ils entrent dans le total payé par le client : une consigne par contenant si le restaurant utilise le système de consignes, ou des frais de traitement par commande avec Loopeat, si ces frais sont configurés. Rien n'est ajouté pour une commande multi-restaurants (src/Sylius/OrderProcessing/OrderDepositRefundProcessor.php).

**Pourboire**
- Pour une commande livrée, le pourboire est compté dans les frais de plateforme, donc gardé par la coopérative. Pour une commande à emporter, il ne l'est pas : il reste dans la part du restaurant (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

- **Reversement au coursier : le logiciel ne le fait pas, cela se règle en dehors.** Il fournit seulement le montant, dans la colonne « Pourboire » de l'export des commandes (src/Utils/RestaurantStats.php). L'export de paie n'en tient pas compte (src/Service/Shift/PayrollExporter.php). Recherche faite dans src/, js/app/ et l'application mobile. Certaines coopératives versent chaque pourboire au coursier concerné, d'autres les mettent en commun ([doc officielle, Data analytics](https://docs.coopcycle.org/en/admin/data-analytics/)).

**TVA**
- Repas : chaque produit est taxé selon la catégorie de taxe choisie sur sa fiche ([doc officielle, Products](https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/)).
- Frais de livraison d'un repas et différences de prix appliquées depuis un incident : taxés au taux « service », ou exonérés si le réglage « Assujetti à la TVA » est désactivé (src/Sylius/OrderProcessing/OrderTaxesProcessor.php, src/Form/SettingsType.php).
- Stores facturés avec Odoo : seuls les prix hors taxes sont exportés. La TVA est calculée dans Odoo ([doc officielle, Invoicing](https://docs.coopcycle.org/en/admin/invoicing/)).

## Ce qui dépend de votre coopérative

| Réglage | Où | Source |
|---|---|---|
| Montant de livraison payé par le client (fixe ou par règles) | Contrat du restaurant | src/Form/ContractType.php |
| Montant de livraison facturé au restaurant (fixe ou par règles) | Contrat du restaurant | src/Form/ContractType.php |
| Taux de commission, livraison et à emporter | Contrat du restaurant | src/Form/ContractType.php |
| Qui paie les frais de paiement en ligne : restaurant (par défaut) ou coopérative | Contrat, réglages avancés | src/Entity/Contract.php, src/Form/ContractType.php |
| Jeux de règles de prix, leurs règles, matrices et suppléments manuels | Administration | src/Form/PricingRuleSetType.php |
| Jeu de règles attribué à chaque store | Fiche store (administrateur) | src/Form/StoreType.php |
| Méthode de facturation : à l'unité ou en pourcentage du montant. Simple indication reprise dans l'export des commandes, sans effet sur les prix | Fiche restaurant ou store | src/Form/LocalBusinessType.php, src/Utils/RestaurantStats.php |
| Assujetti à la TVA ou non | Réglages (administrateur) | src/Form/SettingsType.php |

Par défaut, un nouveau contrat a tous ses montants et taux à 0, et c'est le restaurant qui paie les frais de paiement en ligne (src/Entity/Contract.php).

## Questions fréquentes

**Une livraison est à 0 €, est-ce normal ?**
Soit le store n'a pas de jeu de règles : rien ne vous alerte, il faut lui en attribuer un et corriger le prix de la livraison. Soit aucune règle ne correspond : un incident « prix à revoir » doit exister. Corrigez le prix depuis la livraison ou l'incident.

**Le store a modifié sa livraison et le prix a changé, pourquoi ?**
Chaque modification par le store relance le calcul. Seul un prix saisi à la main par un régulateur reste fixe.

**Comment faire un prix spécial pour un client ?**
Un régulateur peut saisir un prix arbitraire sur la livraison, ou choisir un autre jeu de règles pour cette livraison.

**Qui supporte une promotion sur un repas ?**
Le restaurant, si la promotion a été créée depuis sa fiche sans cocher « Diminuer les frais de plateforme ». La coopérative, si la case est cochée ou s'il s'agit d'un avoir.

**Que paie le client pour une commande à emporter ?**
Les produits, moins les promotions, plus le pourboire et les frais de contenants réutilisables éventuels. Aucun frais de livraison. La commission « à emporter » est prise sur la part du restaurant.

**Le calcul variable d'un contrat repas a échoué, que paie le client ?**
Le montant fixe du contrat.

## Sources
- src/Action/Incident/IncidentAction.php
- src/Api/State/CreateCreditNoteProcessor.php
- src/Api/State/DeliveryCreateOrUpdateProcessor.php
- src/Controller/Utils/StoreTrait.php
- src/Entity/Contract.php
- src/Entity/Delivery/PricingMatrix.php
- src/Entity/Delivery/PricingRule.php
- src/Entity/Delivery/PricingRuleSet.php
- src/ExpressionLanguage/DeliveryExpressionLanguageVisitor.php
- src/ExpressionLanguage/ExpressionLanguage.php
- src/ExpressionLanguage/PricePerPackageExpressionLanguageProvider.php
- src/ExpressionLanguage/PriceRangeExpressionLanguageProvider.php
- src/ExpressionLanguage/TaskExpressionLanguageVisitor.php
- src/Form/ContractType.php
- src/Form/LocalBusinessType.php
- src/Form/PricingRuleSetType.php
- src/Form/RestaurantType.php
- src/Form/SettingsType.php
- src/Form/StoreType.php
- src/Form/Sylius/Promotion/RestaurantPromotionType.php
- src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php
- src/Pricing/OnDemandDeliveryProductProcessor.php
- src/Pricing/PriceCalculationVisitor.php
- src/Pricing/PriceExpressionParser.php
- src/Pricing/PriceReviewIncidents.php
- src/Pricing/PricingManager.php
- src/Service/DeliveryOrderManager.php
- src/Service/GiftCard/GiftCardSettlement.php
- src/Service/Shift/PayrollExporter.php
- src/Service/StripeManager.php
- src/Sylius/OrderProcessing/OrderDepositRefundProcessor.php
- src/Sylius/OrderProcessing/OrderFeeProcessor.php
- src/Sylius/OrderProcessing/OrderTaxesProcessor.php
- src/Utils/RestaurantStats.php
- translations/messages.fr.yml

Documentation officielle :
- https://docs.coopcycle.org/en/admin/invoicing/
- https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/
- https://docs.coopcycle.org/en/admin/data-analytics/
