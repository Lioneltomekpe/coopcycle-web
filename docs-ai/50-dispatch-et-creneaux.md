# Dispatch et créneaux

> Basé sur le commit f54da230c du 2026-12-17.

## En bref
L'affectation des tâches aux coursiers se fait à la main, par les régulateurs. Le logiciel peut ensuite calculer l'ordre des arrêts d'un coursier (optimisation), mais il n'affecte rien tout seul.
Les créneaux fixent les fenêtres horaires proposées : pour les stores, selon des réglages de délai et de jours ouvrés ; pour les restaurants, selon les horaires, la préparation et le trajet.

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Coursier | Voir sa liste de tâches du jour. Prendre une tâche libre. Se désaffecter d'une tâche. Prendre une tâche déjà affectée à un autre seulement en scannant le code du colis (src/Entity/TaskList.php, src/Entity/Task.php, src/Action/Task/AssignTrait.php). |
| Régulateur | Affecter et désaffecter les tâches. Ordonner la liste de chaque coursier. Créer et gérer les tournées. Reprogrammer, annuler, dupliquer des tâches. Lancer la création des livraisons récurrentes d'une date. Régler le délai de dispatch des repas (src/Entity/TaskList.php, src/Entity/Tour.php, src/Entity/Task/RecurrenceRuleGeneration.php, src/Controller/AdminController.php). |
| Administrateur | Tout ce que fait le régulateur, plus l'**optimisation automatique** d'une liste de tâches. Créer et modifier les créneaux et les attribuer aux stores (src/Entity/TaskList.php, src/Form/TimeSlotType.php). |
| Store | Choisir un créneau parmi ceux proposés quand il commande une livraison (src/Api/State/DeliveryProcessor.php). |
| Restaurateur | Régler ses horaires et, selon les droits donnés par l'administrateur, ses délais de commande (src/Form/Restaurant/FulfillmentMethodType.php). |

## Comment ça marche

### Le dispatch
1. Les tâches du jour arrivent sur le tableau de dispatch : repas acceptés, livraisons des stores, livraisons récurrentes, imports (js/app/dashboard/).
2. Le régulateur affecte une tâche à un coursier. **Affecter une tâche affecte toute sa livraison** : la collecte et la remise vont au même coursier (src/Entity/Delivery.php).
3. Le régulateur peut regrouper des tâches dans une tournée enregistrée, puis l'affecter d'un bloc (src/Entity/Tour.php).
4. L'ordre des arrêts de chaque coursier se règle à la main, ou par optimisation automatique (administrateur seulement) (src/Entity/TaskList.php).
5. Le coursier voit sa liste du jour dans l'application et réalise ses tâches (voir la page Livraison et incidents).

### Les créneaux des stores
1. Un administrateur crée un créneau. Il définit les jours et les plages horaires (par exemple lundi à vendredi, 10h-12h et 14h-16h), puis les règles de délai (src/Entity/TimeSlot.php, src/Form/TimeSlotType.php).
2. Le créneau est attribué à un ou plusieurs stores. Un store peut avoir plusieurs créneaux (src/Entity/Store.php, src/Service/TimeSlotManager.php).
3. Quand le store commande, le logiciel lui propose les plages encore possibles. Il choisit une plage, qui devient la fenêtre de collecte ou de remise (src/Form/Type/TimeSlotChoiceLoader.php, src/Form/Type/TimeSlotChoice.php).

### Les créneaux des restaurants
- Pour chaque mode (livraison, à emporter), le restaurant fonctionne soit en « dès que possible », soit en créneaux fixes (src/Utils/OrderTimeHelper.php).
- En « dès que possible », les plages proposées au client sont calculées à partir des horaires d'ouverture, du temps de préparation, du temps de trajet et du délai de commande. Les plages durent 10 minutes par défaut (src/Utils/OrderTimeHelper.php, src/Form/Restaurant/FulfillmentMethodType.php).

## Règles et cas particuliers

**Affectation**
- Un coursier ne peut pas prendre une tâche déjà affectée à quelqu'un d'autre, sauf avec le code scanné sur le colis. Un régulateur peut toujours réaffecter (src/Action/Task/AssignTrait.php).
- Un coursier ne peut agir que sur les tâches qui lui sont affectées (src/Entity/Task.php).
- Reprogrammer une tâche (depuis un incident) la **désaffecte** et la remet à « à faire » : il faut la réaffecter (src/MessageHandler/Task/Command/RescheduleHandler.php).
- Dès qu'une tâche est affectée, le store ne peut plus ni modifier ni annuler sa livraison (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php).
- Le code lu ne contient aucune affectation automatique (recherche dans src/ et js/app/dashboard/).

**Optimisation**
- L'optimisation calcule le meilleur ordre pour la liste d'**un** coursier. Les tâches qui n'ont pas pu entrer dans la solution sont retirées de sa liste : le nombre de tâches ainsi laissées de côté est affiché. L'opération peut être annulée (src/Service/RouteOptimizer.php, js/app/dashboard/redux/actions.js).
- Pour une livraison multi-points d'au moins 3 tâches, le logiciel peut suggérer un meilleur ordre des arrêts. Il ne suggère rien s'il ne trouve pas de solution complète (src/Action/Delivery/SuggestOptimizations.php).

> **Non vérifié :** l'optimisation passe par un service externe de calcul d'itinéraires. Son comportement en cas de panne n'est pas traité dans le code (commentaire « à faire » dans src/Service/RouteOptimizer.php).

**Livraisons récurrentes**
- Un régulateur lance la création des commandes d'une date future. Seules les récurrences actives, non en pause et actives ce jour-là sont prises en compte. Une date ne peut pas être traitée deux fois en même temps (src/Action/Task/GenerateOrders.php, src/MessageHandler/GenerateOrdersForDateHandler.php).
- Si le prix d'une récurrence ne se calcule pas, la commande est créée à 0 € avec un incident « prix à revoir » (src/Service/DeliveryOrderManager.php).

> **Non vérifié :** le code lu ne montre pas de lancement automatique planifié de cette création. Elle semble déclenchée depuis l'interface par un régulateur.

**Règles d'un créneau store** (src/Form/Type/TimeSlotChoiceLoader.php, src/Form/Type/TimeSlotChoice.php)
- **Intervalle** : jusqu'où dans le futur on propose des créneaux. 2 jours par défaut.
- **Jours ouvrés seulement** (activé par défaut) : les week-ends et les jours fériés du pays de l'instance sont sautés.
- **Délai de prévenance** : une plage n'est plus proposée quand l'heure actuelle dépasse la **fin** de la plage moins ce délai. Exemple : plage 10h-12h, délai 2 h, elle reste proposée jusqu'à 10h. Le délai se compte depuis la fin de la plage, pas depuis son début.
- **Heure limite pour le jour même** : passé cette heure, plus aucune plage du jour n'est proposée.
- Une plage déjà terminée n'est jamais proposée.

**Créneau envoyé par un store via l'API**
- Si le store indique un créneau, la plage demandée doit faire partie des plages proposées à ce moment-là. Sinon la livraison est refusée (src/Api/State/DeliveryProcessor.php).
- S'il n'indique pas de créneau, il peut envoyer des horaires libres. Le logiciel cherche alors un créneau du store qui correspond exactement, pour le prix. S'il n'en trouve pas, la livraison est acceptée sans créneau (src/Pricing/PricingManager.php).

> **Non vérifié :** pour une livraison de store, les fermetures exceptionnelles ne sont pas prises en compte dans les plages proposées : aucune n'est transmise au calcul. Seuls les restaurants en tiennent compte (src/Service/TimeSlotManager.php, src/Utils/OrderTimeHelper.php).

**Créneaux des restaurants** (src/Utils/ShippingDateFilter.php, src/Utils/OrderTimeHelper.php)
- Une plage est retirée si : sa fin est passée ; la préparation devrait commencer avant « maintenant + délai de commande » ; la collecte devrait avoir lieu avant « maintenant + délai de dispatch » ; le restaurant est fermé à l'heure de préparation (horaires ou fermeture exceptionnelle) ; elle est à 7 jours ou plus.
- Le **délai de dispatch** est un réglage global posé par un régulateur depuis le tableau des commandes repas. Il repousse toutes les heures de collecte possibles, pour tous les restaurants (src/Controller/AdminController.php).
- Le temps de préparation dépend de règles qui peuvent tenir compte du montant de la commande et du mode rush du restaurant. Pour une commande multi-restaurants, c'est le plus long qui compte (src/Utils/PreparationTimeCalculator.php).
- Si aucune plage n'est disponible au moment du paiement, la commande est refusée (src/MessageHandler/Order/Command/CheckoutHandler.php).

## Ce qui dépend de votre coopérative

| Réglage | Qui | Source |
|---|---|---|
| Créneaux : jours, plages, intervalle, jours ouvrés, délai de prévenance, heure limite du jour | Administrateur | src/Form/TimeSlotType.php |
| Créneaux attribués à chaque store | Administrateur | src/Entity/Store.php |
| Délai de dispatch des repas (minutes) | Régulateur | src/Controller/AdminController.php |
| Horaires, délai de commande, précommande, mode « dès que possible » ou créneaux, par restaurant | Administrateur ; le restaurateur selon les droits accordés | src/Form/Restaurant/FulfillmentMethodType.php |
| Durée des plages « dès que possible » (10 min par défaut) | Administrateur | src/Form/Restaurant/FulfillmentMethodType.php |
| Règles de temps de préparation : celles du restaurant si elles existent, sinon celles par défaut de l'instance | Écran du restaurant (restaurateur ou administrateur) | src/Utils/PreparationTimeCalculator.php, src/Controller/Utils/RestaurantTrait.php |

## Questions fréquentes

**Le logiciel affecte-t-il les courses tout seul ?**
Non. Un régulateur affecte. L'optimisation ne fait que réordonner la liste d'un coursier.

**Pourquoi des tâches ont disparu de la liste d'un coursier après une optimisation ?**
Elles ne rentraient pas dans la solution calculée. Elles sont revenues dans les tâches non affectées. On peut annuler l'optimisation.

**Pourquoi un store ne voit plus le créneau de ce matin ?**
Le délai de prévenance se compte depuis la fin de la plage, ou l'heure limite du jour même est passée.

**Pourquoi aucun créneau le samedi ?**
L'option « jours ouvrés seulement » est probablement activée. Elle est activée par défaut et exclut aussi les jours fériés.

**Un coursier peut-il prendre la course d'un collègue ?**
Seulement en scannant le code du colis. Sinon il faut un régulateur.

**Les restaurants sont débordés de commandes, comment ralentir ?**
Augmenter le délai de dispatch depuis le tableau des commandes repas : les créneaux proposés aux clients reculent pour tous les restaurants. Un restaurant peut aussi passer en mode rush.

**Faut-il réaffecter une tâche reprogrammée ?**
Oui, la reprogrammation la désaffecte.

## Sources
- js/app/dashboard/redux/actions.js
- src/Action/Delivery/Cancel.php
- src/Action/Delivery/SuggestOptimizations.php
- src/Action/Task/AssignTrait.php
- src/Action/Task/GenerateOrders.php
- src/Api/State/DeliveryCreateOrUpdateProcessor.php
- src/Api/State/DeliveryProcessor.php
- src/Controller/AdminController.php
- src/Entity/Delivery.php
- src/Entity/Restaurant/PreparationTimeRule.php
- src/Entity/Store.php
- src/Entity/Task.php
- src/Entity/Task/RecurrenceRuleGeneration.php
- src/Entity/TaskList.php
- src/Entity/TimeSlot.php
- src/Entity/Tour.php
- src/Form/Restaurant/FulfillmentMethodType.php
- src/Form/TimeSlotType.php
- src/Form/Type/TimeSlotChoice.php
- src/Form/Type/TimeSlotChoiceLoader.php
- src/MessageHandler/GenerateOrdersForDateHandler.php
- src/MessageHandler/Order/Command/CheckoutHandler.php
- src/MessageHandler/Task/Command/RescheduleHandler.php
- src/Pricing/PricingManager.php
- src/Service/DeliveryOrderManager.php
- src/Service/RouteOptimizer.php
- src/Service/TimeSlotManager.php
- src/Utils/OrderTimeHelper.php
- src/Utils/PreparationTimeCalculator.php
- src/Utils/ShippingDateFilter.php
