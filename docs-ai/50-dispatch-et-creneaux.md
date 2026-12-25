# Dispatch et créneaux

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
L'affectation des tâches aux coursiers se fait à la main, par les régulateurs, avec quatre exceptions : un import peut indiquer le coursier (import de tâches) ou une tournée déjà affectée à un coursier (import de livraisons) (src/Import/TaskImportHandler.php, src/Import/DeliveryImportHandler.php, src/Doctrine/EventSubscriber/TourSubscriber.php), un logiciel relié par l'API aussi (src/Api/State/DeliveryProcessor.php), les nouvelles livraisons d'un store qui a un « Livreur·euse par défaut » sont affectées automatiquement à ce coursier (src/Entity/Listener/DeliveryListener.php), et un coursier peut prendre une livraison libre en scannant un colis (src/Controller/BarcodeController.php). Le logiciel peut ensuite calculer l'ordre des arrêts d'un coursier (optimisation). Ce calcul n'affecte aucune tâche, mais il peut en retirer de la liste et, d'après le code, le nouvel ordre n'est pas appliqué (voir « Optimisation ») (src/Service/RouteOptimizer.php). **Écart avec la doc officielle :** elle dit que créer des tâches isolées est obsolète. Le tableau de dispatch le permet pourtant toujours : bouton « Importer », menu « … » puis « Créer une tâche autonome (obsolète) », ou bouton « Dupliquer » d'une tâche, dont la copie n'est rattachée à aucune livraison ([Dispatch dashboard](https://docs.coopcycle.org/en/web/admin/dashboard/), js/app/dashboard/components/Navbar.js, js/app/dashboard/components/TaskModalContent.js, js/app/i18n/locales/fr.json, src/Entity/Task.php).
Les créneaux fixent les fenêtres horaires proposées : pour les stores, selon des réglages de délai et de jours ouvrés ; pour les restaurants, selon les horaires et, en mode « dès que possible », la préparation et le trajet.

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Coursier | Voir sa liste de tâches du jour. L'application ne lui montre pas les tâches libres. **En scannant un colis** seulement, il peut : prendre une livraison libre ; prendre celle d'un autre ou se désaffecter de la sienne, une fois la collecte faite et avant le début de la remise (src/Entity/TaskList.php, src/Controller/BarcodeController.php ; coopcycle-app : src/navigation/courier/barcode/Barcode.tsx). |
| Régulateur | Affecter et désaffecter les tâches. Ordonner la liste de chaque coursier. Créer et gérer les tournées. Reprogrammer, annuler, dupliquer des tâches. Déclencher la création des livraisons récurrentes d'une date en ouvrant le dispatch. Régler le délai de dispatch des repas (src/Entity/TaskList.php, src/Entity/Tour.php, src/Entity/Task/RecurrenceRuleGeneration.php, src/Controller/AdminController.php). |
| Administrateur | Tout ce que fait le régulateur, plus l'**optimisation automatique** d'une liste de tâches. Créer et modifier les créneaux et les attribuer aux stores (src/Entity/TaskList.php, src/Form/TimeSlotType.php). |
| Store | Choisir un créneau parmi ceux proposés quand il commande une livraison. Si aucun créneau ne lui est attribué, il saisit des horaires libres (js/app/components/delivery-form/components/task/TaskDateTime.tsx). |
| Restaurateur | Régler ses horaires, le choix « dès que possible » ou créneaux fixes, le délai de commande et la précommande : toujours pour l'emporter, et pour la livraison seulement si l'administrateur l'y autorise (src/Form/Restaurant/FulfillmentMethodType.php, templates/form/restaurant.html.twig). |

## Comment ça marche

### Le dispatch
1. Les tâches du jour arrivent sur le tableau de dispatch : repas acceptés (sauf à emporter), livraisons des stores, livraisons demandées par un formulaire public, livraisons récurrentes, imports (js/app/dashboard/, src/MessageHandler/Order/CreateTasks.php, src/Controller/EmbedController.php).
2. Le régulateur affecte une tâche à un coursier, sauf si elle l'est déjà (voir les quatre exceptions en haut de page). En général, **toute la livraison suit** : la collecte et la remise vont au même coursier. C'est le cas quand on fait glisser une livraison sur le tableau, avec le menu « Assigner la livraison/la commande », ou quand un coursier prend une livraison en scannant un colis. Avec le menu « Assigner la tâche », seule la tâche choisie est affectée : la collecte et la remise peuvent alors aller à deux coursiers différents (js/app/dashboard/components/context-menus/TasksContextMenu.js, js/app/dashboard/redux/handleDrag.js, src/Action/Task/AssignTrait.php).
3. Le régulateur peut regrouper des tâches dans une tournée enregistrée, puis l'affecter d'un bloc (src/Entity/Tour.php).
4. L'ordre des arrêts de chaque coursier se règle à la main, ou par optimisation automatique (administrateur seulement ; voir ses limites dans « Optimisation ») (src/Entity/TaskList.php).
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
- Un coursier ne peut pas prendre une tâche déjà affectée à quelqu'un d'autre, sauf avec le code scanné sur le colis : l'application le lui propose une fois la collecte faite, tant que la remise n'est pas démarrée (src/Controller/BarcodeController.php ; coopcycle-app : src/navigation/courier/barcode/Barcode.tsx). Un régulateur peut toujours réaffecter (src/Action/Task/AssignTrait.php).
- Dans l'application, un coursier n'agit que sur les tâches qui lui sont affectées (src/Entity/Task.php).
- Reprogrammer une tâche (depuis un incident, ou avec « Replannifier » dans le tableau de dispatch) la **désaffecte** et la remet à « à faire » : il faut la réaffecter (src/MessageHandler/Task/Command/RescheduleHandler.php, js/app/dashboard/components/context-menus/TasksContextMenu.js).
- Dès qu'une tâche est affectée, le store ne peut plus ni modifier ni annuler sa livraison dans CoopCycle (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php). Exceptions, d'après le code : pour un store relié à Shopify, Urbantz ou RDC, une annulation faite dans ce service annule la livraison, même avec un coursier affecté (src/Api/State/ShopifyWebhookProcessor.php, src/Api/State/UrbantzWebhookProcessor.php, src/Integration/Rdc/Coopcycle/RdcServiceRequestUpdater.php). Une modification envoyée par Woopit passe aussi (src/Api/State/Woopit/UpdateProcessor.php).
- **Il existe une affectation automatique, par store.** Si la fiche d'un store indique un « Livreur·euse par défaut », chaque nouvelle livraison de ce store lui est affectée dès sa création, sauf les tâches déjà placées dans une tournée (src/Entity/Listener/DeliveryListener.php, src/Form/StoreType.php). Avec un import de livraisons qui indique une tournée, d'après le code, les tâches vont d'abord au livreur par défaut, puis au coursier de la tournée si elle est déjà affectée ; sinon elles restent au livreur par défaut (src/Import/DeliveryImportHandler.php, src/Doctrine/EventSubscriber/TourSubscriber.php). Par défaut, ce champ est vide. Conséquence : ce store ne peut ni modifier ni annuler lui-même ces livraisons dans CoopCycle, sauf si leurs tâches sont désaffectées (src/Entity/Listener/DeliveryListener.php, src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php). Aucun autre mécanisme ne choisit un coursier tout seul (recherche dans src/, js/app/dashboard/ et l'application mobile).

**Optimisation**
- L'optimisation calcule le meilleur ordre pour la liste d'**un** coursier. **Attention, d'après le code, ce nouvel ordre n'est pas appliqué :** la liste revient dans son ancien ordre, même si l'écran annonce que l'optimisation est faite. Si une livraison a plusieurs remises dans la liste (hors tournée), l'enregistrement peut aussi être refusé. **Non vérifié car nécessitant un test.** Contrôlez l'ordre et corrigez-le à la main (src/Service/RouteOptimizer.php, src/Action/TaskList/Optimize.php, src/Serializer/TaskListNormalizer.php, src/Service/TaskListManager.php). Les tâches qui n'ont pas pu entrer dans la solution sont retirées de sa liste et redeviennent non affectées. Leur nombre s'affiche mais, d'après le code, ce message disparaît dès que le retrait est enregistré. L'opération peut être annulée tant que ce message est affiché. Il disparaît aussi dès qu'une liste est modifiée : il faut alors réaffecter les tâches retirées à la main (src/Service/RouteOptimizer.php, js/app/dashboard/redux/actions.js, js/app/dashboard/components/TaskList.js, js/app/dashboard/redux/middlewares.js).
- **Certaines tâches retirées ne sont pas comptées :** le calcul ne garde que la première collecte de chaque livraison, et seulement si une remise de cette livraison est dans la même liste. Les autres collectes sont retirées **sans être comptées**. Vérifiez la liste après l'optimisation (src/Service/RouteOptimizer.php, js/app/dashboard/components/TaskList.js).
- Pour une livraison multi-points d'au moins 3 tâches, le logiciel peut suggérer un meilleur ordre des arrêts. Il ne suggère rien s'il ne trouve pas de solution complète (src/Action/Delivery/SuggestOptimizations.php).

- Le bouton s'affiche aussi pour un régulateur, mais le calcul lui est refusé : pour lui, le résultat est le même que la panne décrite ci-dessous (src/Entity/TaskList.php, js/app/dashboard/components/TaskList.js, js/app/dashboard/redux/actions.js).
- L'optimisation passe par un service externe de calcul d'itinéraires. S'il est en panne, la liste reste inchangée, **aucun message d'erreur** ne s'affiche et l'indicateur de chargement reste visible. Rechargez la page, puis réessayez ou ordonnez à la main (js/app/dashboard/redux/actions.js, js/app/dashboard/redux/uiReducers.js, src/Service/RouteOptimizer.php).

**Livraisons récurrentes**
- Les commandes d'une date sont créées quand un régulateur **ouvre le dispatch sur cette date**, aujourd'hui ou plus tard, sur le site ou dans l'application. Si personne ne l'ouvre, rien n'est créé : aucune tâche automatique ne le fait la nuit (js/app/dashboard/components/RightPanel.js, src/Scheduler/BaseProvider.php ; coopcycle-app : src/navigation/dispatch/components/GroupedTasks.tsx).
- Seules les récurrences actives ce jour-là et non en pause sont prises en compte. Une récurrence peut avoir une date de début et une date de fin (src/Entity/Task/RecurrenceRule.php). Une date ne peut pas être traitée deux fois en même temps (src/Action/Task/GenerateOrders.php, src/MessageHandler/GenerateOrdersForDateHandler.php).
- Une récurrence peut avoir son propre prix fixe ou son propre jeu de règles, utilisé à la place de celui du store. Attention au prix, sauf s'il est fixe : si aucune règle du jeu utilisé ne donne de prix, la commande est créée à 0 € avec un incident « Prix à vérifier » (il peut manquer si une autre récurrence de la même date échoue) ; s'il n'y a aucun jeu de règles, elle est créée à 0 € **sans incident**. Voir la page Tarification et frais (src/Service/DeliveryOrderManager.php, src/Pricing/PricingManager.php, src/EventSubscriber/PriceReviewIncidentsSubscriber.php).

- Une récurrence créée depuis le tableau de dispatch (méthode obsolète) ne crée rien automatiquement ([doc officielle, Recurrence rules](https://docs.coopcycle.org/en/package-delivery/local-commerce/recurrence-rules/)). Il faut ouvrir la règle et cliquer sur « Générer les tâches » pour la date affichée. Si la règle commence par une collecte et compte au moins deux tâches, une livraison et sa commande sont créées. Sinon, les tâches restent isolées (js/app/dashboard/components/RecurrenceRuleModalContent.js, src/Action/Task/RecurrenceRuleBetween.php).
- **Écart avec la doc officielle :** elle présente la création comme automatique, et propose une astuce de saisie pour mettre en pause ([Recurrence rules](https://docs.coopcycle.org/en/package-delivery/local-commerce/recurrence-rules/)). Dans le logiciel, il faut ouvrir le dispatch, et un bouton de pause existe (src/Controller/Utils/StoreTrait.php).

**Règles d'un créneau store** (src/Form/Type/TimeSlotChoiceLoader.php, src/Form/Type/TimeSlotChoice.php)
- **Intervalle** : jusqu'où dans le futur on propose des créneaux. 2 jours par défaut.
- **Jours ouvrés seulement** (activé par défaut) : les week-ends et les jours fériés du pays de l'instance sont sautés. Exception : si le logiciel n'a pas le calendrier du pays (par exemple la Colombie ou le Ghana), cette option n'a aucun effet.
- **Délai de prévenance** : une plage n'est plus proposée quand l'heure actuelle dépasse la **fin** de la plage moins ce délai. Exemple : plage 10h-12h, délai 2 h, elle reste proposée jusqu'à 10h. Le délai se compte depuis la fin de la plage, pas depuis son début.
- **Heure limite pour le jour même** : passé cette heure, plus aucune plage du jour n'est proposée.
- Une plage déjà terminée n'est jamais proposée.
- **Écart avec la doc officielle :** elle annonce le délai de prévenance comme « bientôt disponible » ([Time slots](https://docs.coopcycle.org/en/web/admin/deliveries/timeslots/)). Il existe déjà.

**Créneau envoyé par un store via l'API**
- Si le store indique un créneau (champ « timeSlotUrl »), la plage demandée doit faire partie des plages proposées à ce moment-là. Sinon la livraison est refusée (src/Api/State/DeliveryProcessor.php). Attention : s'il envoie seulement une plage (champ « timeSlot » seul, comme dans l'exemple de la [doc officielle](https://docs.coopcycle.org/en/developer/deliveries/)), elle est acceptée sans contrôle, même si elle n'est pas proposée (src/Api/State/DeliveryProcessor.php).
- S'il n'indique pas de créneau, il peut envoyer des horaires libres. Le logiciel cherche alors un créneau du store qui correspond exactement, pour le prix. S'il n'en trouve pas, la livraison est acceptée sans créneau (src/Pricing/PricingManager.php).

**Fermetures exceptionnelles**
- Elles ne bloquent que les créneaux des restaurants. Les plages proposées aux stores n'en tiennent pas compte : si la coopérative ferme un jour ouvré, prévenez vos stores ou adaptez le créneau (src/Service/TimeSlotManager.php, src/Form/Type/TimeSlotChoiceType.php, src/Utils/OrderTimeHelper.php).

**Créneaux des restaurants** (src/Utils/ShippingDateFilter.php, src/Utils/OrderTimeHelper.php)
- En mode « dès que possible », une plage est retirée si : sa fin est passée ; la préparation devrait commencer avant « maintenant + délai de commande » ; la collecte devrait avoir lieu avant « maintenant + délai de dispatch » ; le restaurant est fermé à l'heure de préparation (horaires ou fermeture exceptionnelle) ; la limite de commandes du restaurant est atteinte ; elle est à 7 jours ou plus. Si la précommande est désactivée, seules les plages du jour même sont proposées (src/Form/Type/AsapChoiceLoader.php).
- La **limite de commandes** est un nombre maximum de commandes sur une durée, comptées selon leur heure de collecte. Elle est réglée par restaurant et ne s'applique pas aux commandes multi-restaurants (src/Utils/OrdersRateLimit.php).
- En mode créneaux fixes, seuls comptent le délai de commande, les fermetures et la limite de 7 jours. La préparation, le délai de dispatch et la limite de commandes ne retirent aucune plage de la liste (src/Utils/OrderTimeHelper.php). Exception, d'après le code : si l'emporter est en créneaux fixes mais que la livraison du même restaurant est en « dès que possible » (réglage par défaut, même si elle est désactivée), ces trois règles sont quand même vérifiées sur le créneau choisi. Le client voit le créneau, mais il peut être refusé. Pour l'éviter, mettez aussi la livraison en créneaux fixes (src/Validator/Constraints/ShippingTimeRangeValidator.php, src/Entity/LocalBusiness/FulfillmentMethodsTrait.php).
- Le **délai de dispatch** est un réglage global posé par un régulateur depuis le tableau des commandes repas. Il repousse les heures de collecte possibles de tous les restaurants en mode « dès que possible ». Il ne s'ajoute pas au temps de préparation : c'est l'attente la plus longue qui compte (src/Entity/Sylius/OrderTimeline.php). Il ne retire aucun des créneaux proposés par ceux à créneaux fixes (voir l'exception ci-dessus pour l'emporter) (src/Controller/AdminController.php, src/Utils/ShippingDateFilter.php, src/Utils/OrderTimeHelper.php).
- Le temps de préparation dépend de règles qui peuvent tenir compte du montant de la commande et du mode rush du restaurant. Pour une commande multi-restaurants, c'est le plus long qui compte (src/Utils/PreparationTimeCalculator.php).
- Le **mode rush** s'active depuis le tableau de bord du restaurant ou son application, et s'arrête tout seul chaque nuit à minuit. Il ne change rien si le restaurant a ses propres règles de préparation sans cas « rush » (js/app/foodtech/dashboard/components/Dashboard.js, src/Scheduler/BaseProvider.php, src/MessageHandler/ResetRushModeHandler.php, src/Utils/PreparationTimeCalculator.php ; coopcycle-app : src/navigation/restaurant/Settings.tsx).
- Si le client a choisi « dès que possible » et qu'aucune plage n'est disponible au moment du paiement, le paiement échoue et la commande n'est pas passée. **Mais l'argent peut déjà être bloqué ou pris, et le logiciel ne le rend pas.** Avec Stripe, ou avec Paygreen (dans l'application, ou par carte sur le site), la somme peut rester réservée. Avec Pawapay, le client est déjà débité : remboursez-le chez le prestataire. Avec Mercado Pago, sur le site, rien n'est encore débité à ce stade. La carte cadeau et Edenred ne sont pas encore débités à ce stade, et en espèces rien n'est pris. Exception : pour Conecs, Swile et Restoflash, payés depuis le site sur la page de Paygreen, ce refus ne s'applique pas, et la somme est déjà au moins réservée. À cette dernière étape, une commande gratuite n'est pas refusée non plus. **Non vérifié :** dans ces deux cas, d'après le code, le client voit une page d'erreur et la commande peut être enregistrée sans créneau. Vérifiez la commande et le paiement. Voir « Échec du paiement » dans la page Paiement et remboursement (src/MessageHandler/Order/Command/CheckoutHandler.php, src/MessageHandler/Order/UpdateState.php, src/Entity/Sylius/OrderTimeline.php, src/Controller/OrderController.php, js/app/components/Payment/paygreen.js, src/Controller/StripeController.php, src/Controller/PaygreenController.php, src/Controller/PawapayController.php, src/Action/Order/Pay.php).

## Ce qui dépend de votre coopérative

| Réglage | Qui | Source |
|---|---|---|
| Créneaux : jours, plages, intervalle, jours ouvrés, délai de prévenance, heure limite du jour | Administrateur | src/Form/TimeSlotType.php |
| Créneaux attribués à chaque store | Administrateur | src/Entity/Store.php |
| Délai de dispatch des repas (minutes) | Régulateur | src/Controller/AdminController.php |
| Horaires, mode « dès que possible » ou créneaux, par restaurant | Administrateur. Le restaurateur aussi : toujours pour l'emporter, sur autorisation pour la livraison | src/Form/Restaurant/FulfillmentMethodType.php, templates/form/restaurant.html.twig |
| Délai de commande et précommande, par restaurant | Administrateur. Le restaurateur aussi : toujours pour l'emporter, sur autorisation pour la livraison | src/Form/Restaurant/FulfillmentMethodType.php |
| Durée des plages « dès que possible », pour la livraison (10 min par défaut). Pour l'emporter, elle reste à 10 min | Administrateur | src/Form/Restaurant/FulfillmentMethodType.php, templates/form/restaurant.html.twig |
| Limite de commandes sur une durée, par restaurant | Administrateur | src/Form/Restaurant/FulfillmentMethodsTrait.php |
| Règles de temps de préparation : celles du restaurant si elles existent, sinon celles par défaut de l'instance | Écran du restaurant (restaurateur ou administrateur) | src/Utils/PreparationTimeCalculator.php, src/Controller/Utils/RestaurantTrait.php |

Temps de préparation par défaut, selon le total des articles (config/services.yaml) :

| Total des articles | Normal | Mode rush |
|---|---|---|
| Moins de 20 € | 10 min | 20 min |
| De 20 à 50 € | 15 min | 30 min |
| Plus de 50 € | 30 min | 45 min |

**Écart avec la doc officielle :** elle annonce que le mode rush ajoute 10 minutes ([application restaurant](https://docs.coopcycle.org/en/app/restaurant/)) ou 25 minutes ([tableau des repas](https://docs.coopcycle.org/en/web/admin/foodtech_dashboard/)). Les valeurs par défaut du logiciel sont celles du tableau ci-dessus.

## Questions fréquentes

**Le logiciel affecte-t-il les courses tout seul ?**
Seulement pour un store qui a un « Livreur·euse par défaut » : chaque nouvelle livraison de ce store est affectée à ce coursier, sauf les tâches déjà placées dans une tournée (src/Entity/Listener/DeliveryListener.php, src/Form/StoreType.php). Dans les autres cas, non : le choix du coursier vient d'une personne ou d'un autre logiciel. C'est le régulateur qui affecte, ou le coursier qui scanne un colis, ou bien le choix est indiqué dans un import ou par un logiciel relié par l'API. L'optimisation n'affecte aucune tâche : elle calcule un ordre pour la liste d'un coursier (voir ses limites dans « Optimisation »), et peut en retirer les tâches qui n'entrent pas dans la solution (src/Service/RouteOptimizer.php, js/app/dashboard/redux/actions.js).

**Pourquoi des tâches ont disparu de la liste d'un coursier après une optimisation ?**
Elles ne rentraient pas dans la solution calculée, ou bien ce sont des collectes que le calcul ne prend pas en compte (voir « Optimisation »). Elles sont revenues dans les tâches non affectées. D'après le code, le bouton « Annuler » disparaît presque aussitôt quand des tâches sont retirées : réaffectez-les alors à la main (js/app/dashboard/redux/actions.js, js/app/dashboard/redux/middlewares.js, js/app/dashboard/components/TaskList.js).

**Pourquoi un store ne voit plus le créneau de ce matin ?**
Le délai de prévenance se compte depuis la fin de la plage, ou l'heure limite du jour même est passée.

**Pourquoi aucun créneau le samedi ?**
Trois causes possibles : l'option « jours ouvrés seulement » est activée (c'est le cas par défaut, et elle exclut aussi les jours fériés) ; le créneau n'a pas de plage le samedi ; ou ce samedi est au-delà de l'intervalle, 2 jours par défaut (src/Form/Type/TimeSlotChoiceLoader.php).

**Un coursier peut-il prendre la course d'un collègue ?**
Seulement en scannant le code du colis, une fois la collecte faite et avant le début de la remise. Le scan doit être activé sur son téléphone : il ne l'est pas par défaut (src/Controller/BarcodeController.php ; coopcycle-app : src/navigation/courier/barcode/Barcode.tsx, src/redux/App/reducers.ts). Sinon il faut un régulateur.

**Les restaurants sont débordés de commandes, comment ralentir ?**
Augmenter le délai de dispatch depuis le tableau des commandes repas : les créneaux proposés aux clients reculent pour les restaurants en mode « dès que possible ». Ce délai n'a d'effet sur un restaurant que s'il dépasse son temps de préparation plus son délai de commande (src/Utils/ShippingDateFilter.php, src/Entity/Sylius/OrderTimeline.php). Un restaurant peut aussi passer en mode rush, à réactiver chaque jour, mais ce mode ne change pas les créneaux proposés en créneaux fixes, et n'a aucun effet si le restaurant a ses propres règles de préparation sans cas « rush ». Pour une commande déjà passée, voir la page Commandes et annulation.

**Faut-il réaffecter une tâche reprogrammée ?**
Oui, la reprogrammation la désaffecte.

**Pourquoi les livraisons récurrentes de demain n'apparaissent-elles pas ?**
Elles sont créées à l'ouverture du dispatch (site ou application) sur la date de demain. Ouvrez cette date, et vérifiez que la récurrence n'est pas en pause ni terminée. Si elle a été créée depuis le tableau de dispatch, ouvrez la règle et cliquez sur « Générer les tâches ».

## Sources
- config/services.yaml
- js/app/components/Payment/paygreen.js
- js/app/components/delivery-form/components/task/TaskDateTime.tsx
- js/app/dashboard/components/Navbar.js
- js/app/dashboard/components/RecurrenceRuleModalContent.js
- js/app/dashboard/components/RightPanel.js
- js/app/dashboard/components/TaskList.js
- js/app/dashboard/components/TaskModalContent.js
- js/app/dashboard/components/context-menus/TasksContextMenu.js
- js/app/dashboard/redux/actions.js
- js/app/dashboard/redux/handleDrag.js
- js/app/dashboard/redux/middlewares.js
- js/app/dashboard/redux/uiReducers.js
- js/app/foodtech/dashboard/components/Dashboard.js
- js/app/i18n/locales/fr.json
- src/Action/Delivery/Cancel.php
- src/Action/Delivery/SuggestOptimizations.php
- src/Action/Order/Pay.php
- src/Action/Task/AssignTrait.php
- src/Action/Task/GenerateOrders.php
- src/Action/Task/RecurrenceRuleBetween.php
- src/Action/TaskList/Optimize.php
- src/Api/State/DeliveryCreateOrUpdateProcessor.php
- src/Api/State/DeliveryProcessor.php
- src/Api/State/ShopifyWebhookProcessor.php
- src/Api/State/UrbantzWebhookProcessor.php
- src/Api/State/Woopit/UpdateProcessor.php
- src/Controller/AdminController.php
- src/Controller/BarcodeController.php
- src/Controller/EmbedController.php
- src/Controller/OrderController.php
- src/Controller/PawapayController.php
- src/Controller/PaygreenController.php
- src/Controller/StripeController.php
- src/Controller/Utils/RestaurantTrait.php
- src/Controller/Utils/StoreTrait.php
- src/Doctrine/EventSubscriber/TourSubscriber.php
- src/Entity/Delivery.php
- src/Entity/Listener/DeliveryListener.php
- src/Entity/LocalBusiness/FulfillmentMethodsTrait.php
- src/Entity/Restaurant/PreparationTimeRule.php
- src/Entity/Store.php
- src/Entity/Sylius/OrderTimeline.php
- src/Entity/Task.php
- src/Entity/Task/RecurrenceRule.php
- src/Entity/Task/RecurrenceRuleGeneration.php
- src/Entity/TaskList.php
- src/Entity/TimeSlot.php
- src/Entity/Tour.php
- src/EventSubscriber/PriceReviewIncidentsSubscriber.php
- src/Form/Restaurant/FulfillmentMethodType.php
- src/Form/Restaurant/FulfillmentMethodsTrait.php
- src/Form/StoreType.php
- src/Form/TimeSlotType.php
- src/Form/Type/AsapChoiceLoader.php
- src/Form/Type/TimeSlotChoice.php
- src/Form/Type/TimeSlotChoiceLoader.php
- src/Form/Type/TimeSlotChoiceType.php
- src/Import/DeliveryImportHandler.php
- src/Import/TaskImportHandler.php
- src/Integration/Rdc/Coopcycle/RdcServiceRequestUpdater.php
- src/MessageHandler/GenerateOrdersForDateHandler.php
- src/MessageHandler/Order/Command/CheckoutHandler.php
- src/MessageHandler/Order/CreateTasks.php
- src/MessageHandler/Order/UpdateState.php
- src/MessageHandler/ResetRushModeHandler.php
- src/MessageHandler/Task/Command/RescheduleHandler.php
- src/Pricing/PricingManager.php
- src/Scheduler/BaseProvider.php
- src/Serializer/TaskListNormalizer.php
- src/Service/DeliveryOrderManager.php
- src/Service/RouteOptimizer.php
- src/Service/TaskListManager.php
- src/Service/TimeSlotManager.php
- src/Utils/OrderTimeHelper.php
- src/Utils/OrdersRateLimit.php
- src/Utils/PreparationTimeCalculator.php
- src/Utils/ShippingDateFilter.php
- src/Validator/Constraints/ShippingTimeRangeValidator.php
- templates/form/restaurant.html.twig

Application mobile (dépôt coopcycle-app, commit 0de4b8859) :
- coopcycle-app : src/navigation/courier/barcode/Barcode.tsx
- coopcycle-app : src/navigation/dispatch/components/GroupedTasks.tsx
- coopcycle-app : src/navigation/restaurant/Settings.tsx
- coopcycle-app : src/redux/App/reducers.ts

Documentation officielle :
- https://docs.coopcycle.org/en/app/restaurant/
- https://docs.coopcycle.org/en/package-delivery/local-commerce/recurrence-rules/
- https://docs.coopcycle.org/en/web/admin/dashboard/
- https://docs.coopcycle.org/en/web/admin/deliveries/timeslots/
- https://docs.coopcycle.org/en/web/admin/foodtech_dashboard/
- https://docs.coopcycle.org/en/developer/deliveries/
