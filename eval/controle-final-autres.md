# Contrôle final : glossaire, commandes, livraison, dispatch

**Périmètre.** Les lignes ajoutées depuis `8b989bf` dans quatre pages : `01-glossaire.md`, `10-commandes-et-annulation.md`, `40-livraison-et-incidents.md`, `50-dispatch-et-creneaux.md`.

**Sources consultées.** Le code serveur (`src/`, `config/`), les écrans du site (`js/`, `templates/`, `translations/`), l'application mobile (`../coopcycle-app`, version 0de4b8859) et la doc officielle (`../coopcycle-docs`, version e3dcfe7). Tous les dossiers étaient présents.

**Méthode.** Lecture du code seulement : rien n'a été lancé ni testé. Un verdict porte sur une ligne ajoutée entière. Une ligne est « Incomplète » dès qu'une de ses phrases peut tromper le lecteur. Les huit lignes qui ne font que citer un fichier source ne reçoivent pas de verdict.

Les numéros de ligne (L30, L40…) sont ceux des pages actuelles.

---

## Page 01 : Glossaire

### L30. Libellés d'une commande terminée : Exacte
- **Argent :** non.
- **Preuve :** « Réalisée » : `translations/messages.fr.yml:325`. « Livrée » : `js/app/i18n/locales/fr.json:20`. « Terminée » : `coopcycle-app/src/i18n/locales/fr.json:337`.
- **À noter :** dans l'historique de sa commande, le client lit « Commande livrée » (`js/app/i18n/locales/fr.json:184`, `js/app/order/details/Timeline.js:47`). C'est l'étape de remise, pas le statut.

### L40. Mode rush : Exacte
- **Argent :** non.
- **Preuve :** `config/services.yaml:789-794`, `src/Utils/PreparationTimeCalculator.php`, arrêt à minuit dans `src/Scheduler/BaseProvider.php:31`.
- **Écart avec la doc officielle :** elle annonce un délai fixe, et deux valeurs différentes : 10 minutes (`_app/restaurant.md:61`) et 25 minutes (`_web/admin/foodtech_dashboard.md:13`). Dans le code, le délai dépend du montant. Par défaut, la préparation passe de 10 à 20, de 15 à 30 ou de 30 à 45 minutes.

### L52. Créneau : Exacte
- **Argent :** non.
- **Preuve :** `src/Entity/TimeSlot.php`, `src/Entity/DeliveryForm.php:311`, `translations/messages.fr.yml:400` et `:1004`, `src/Utils/OrderTimeHelper.php:131`.
- **À noter :** à l'écran, « créneau » désigne aussi les plages de travail de l'équipe (« Planning des créneaux », `translations/messages.fr.yml:24`).
- **Écart avec la doc officielle :** elle dit que ces créneaux servent aussi aux restaurants (`_web/admin/deliveries/timeslots.md:11`). Dans le code, ceux d'un restaurant sont fabriqués à partir de ses horaires.

### L82. Jeu de règles de prix : Exacte
- **Argent :** oui.
- **Preuve :** 0 € sans incident quand il n'y a pas de jeu de règles : `src/Pricing/PricingManager.php:138-150`. Le 0 € est conservé ensuite : `src/Entity/Sylius/Order.php:2126`, `src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php:81`.
- **« Jamais recalculé tout seul » :** vérifié. Seule une action explicite le change : recalcul demandé, autre jeu de règles, prix saisi, ou suggestion d'incident acceptée.

### L88. Autorisation et capture : Incomplète
- **Argent :** oui.
- **Preuve :** Stripe réserve d'abord : `src/Service/StripeManager.php:187`. Mercado Pago débite dans les deux cas : `src/Service/MercadopagoManager.php:86` et `:106-114`. Pawapay est débité dès la commande : `src/Controller/PawapayController.php:84-85`.
- **Ce qui manque :** Pawapay n'est pas un paiement par carte mais un paiement par téléphone (mobile money), proposé au Ghana seulement (`src/Form/Checkout/CheckoutPaymentType.php:109-113`, `src/Payment/GatewayResolver.php:48`).
- **Ce que le lecteur ferait de travers :** il dirait au client de vérifier le relevé de sa carte, alors que l'argent est parti de son compte mobile. La règle sur le moment du débit est juste.
- **Même formule ailleurs :** pages 10 (L7, L27, L106, L112) et 40 (L25, L37, L92). La remarque vaut pour toutes. Je ne la recompte pas.

### L90. Remboursement : Exacte
- **Argent :** oui.
- **Preuve :** `js/app/i18n/locales/fr.json:1459-1460`, bouton affiché si un paiement a été débité et si la commande n'est pas annulée (`src/Controller/Utils/IncidentTrait.php:47-53`, `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:195`).
- **Écart avec la doc officielle :** elle demande de cliquer sur « Refund » dans la page de la commande (`_food_tech/refunds.md:27`). Dans le code, ce bouton n'affiche qu'une bulle d'aide (`templates/order/_partials/payments.html.twig:32-35`).

---

## Page 10 : Commandes et annulation

### L7. À l'annulation, pas de débit : Exacte
- **Argent :** oui.
- **Preuve :** `src/MessageHandler/Order/CapturePayment.php:34-37`. Le motif « non présenté » est refusé pour une livraison : `src/MessageHandler/Order/Command/CancelOrderHandler.php:38`.

### L21. Contrôles du panier : Incomplète
- **Argent :** non.
- **Preuve :** les contrôles cités existent : `src/Validator/Constraints/OrderValidator.php:43-93`, `src/Validator/Constraints/ShippingTimeRangeValidator.php:46-75`.
- **Ce qui manque :**
  - L'adresse est contrôlée aussi. Le panier est bloqué si elle manque ou si elle est hors de la zone de livraison (`src/Validator/Constraints/ShippingAddressValidator.php:61` et `:76`).
  - Un créneau est refusé dès que son **début** est passé, même s'il n'est pas terminé (`ShippingTimeRangeValidator.php:57`).
  - Le contrôle « dès que possible » lit le réglage de la **livraison**, même pour une commande à emporter (`ShippingTimeRangeValidator.php:69`, `src/Entity/LocalBusiness/FulfillmentMethodsTrait.php:121`).
- **Ce que le lecteur ferait de travers :** pour un panier bloqué, il ne penserait pas à vérifier l'adresse, alors que c'est une cause possible.

### L27. Fin de commande et débit : Exacte
- **Argent :** oui.
- **Preuve :** `src/MessageHandler/Task/PickOrDrop.php:44-56`, `src/MessageHandler/Order/CapturePayment.php:42-53`.

### L41. Le motif « non présenté » disparaît sur le site : Incomplète
- **Argent :** oui.
- **Preuve :** condition sur le site : `js/app/foodtech/dashboard/components/ModalContent.js:44`. L'application propose encore le motif : `coopcycle-app/src/navigation/restaurant/Order.tsx:105-108`, `OrderCancel.tsx:69`.
- **Ce qui manque :** « annulez depuis l'application » ne marche pas pour tout le monde.
  - Un régulateur n'a pas la partie Restaurant dans l'application, sauf s'il est aussi administrateur ou restaurateur (`coopcycle-app/src/redux/App/selectors.ts:133-139`).
  - Une commande passée chez plusieurs restaurants n'y a aucun bouton (`Order.tsx:54`).
  - Le bouton s'affiche en anglais, « No show », dans l'application en français : la traduction manque.
- **Ce que le lecteur ferait de travers :** un régulateur chercherait un bouton qu'il n'a pas. Faute de mieux, il pourrait annuler sur le site avec un autre motif, et le client ne serait pas débité.
- **Solution à ajouter :** sur le site, marquer la commande à emporter comme terminée déclenche aussi le débit (`ModalContent.js:250`, `CapturePayment.php:27`).

### L45. Le paiement passe à « annulé » : Exacte
- **Argent :** oui.
- **Preuve :** `src/MessageHandler/Order/UpdateState.php:91-94`, `src/MessageHandler/Order/CapturePayment.php:34-37`.
- **À noter :** avec Mercado Pago, le paiement s'affiche « annulé » alors que le client a été débité. Avec Pawapay, il reste « Terminé ».

### L77. Restaurer après 7 jours : Exacte
- **Argent :** oui.
- **Preuve :** Stripe ne débite rien si la somme n'est plus disponible, sans signaler d'erreur (`src/Service/StripeManager.php:261`). Le paiement passe quand même à « Terminé » (`src/MessageHandler/Order/UpdateState.php:85-86`, `translations/messages.fr.yml:337`).
- **À noter :** le délai de 7 jours n'est pas dans le code. C'est une règle de Stripe, que la doc officielle confirme (`_food_tech/restaurants/_includes/planning.md:27`).

### L80. Annulation de toutes les tâches : Exacte
- **Argent :** non.
- **Preuve :** `src/MessageHandler/Task/Command/CancelHandler.php:70-88`, `src/Api/State/CancelTasksProcessor.php:126`.

### L106. Le client veut annuler : Exacte
- **Argent :** oui.
- **Preuve :** `coopcycle-app/src/navigation/restaurant/OrderRefuse.tsx:34-57` (trois motifs, sans la demande du client), `OrderCancel.tsx:38`, `src/Security/OrderActionsVoter.php`. La doc officielle dit la même chose (`_app/restaurant.md:67-69`).
- **À noter :** les libellés à l'écran sont « Demande client » sur le site (`js/app/i18n/locales/fr.json:288`) et « Annulée par le client » dans l'application (`fr.json:248`).

### L112. Client absent, peut-on facturer : Incomplète
- **Argent :** oui.
- **Preuve :** le choix « Valider la tâche » et ses effets sont justes : `coopcycle-app/src/navigation/task/components/SubmitButton.tsx:112-121`, `src/MessageHandler/Task/PickOrDrop.php:44-56`.
- **Ce qui manque :** « Tout dépend de ce que fait le coursier » est trop catégorique. Un régulateur peut terminer la remise plus tard depuis le tableau de dispatch, ce qui termine la commande et débite le client (`src/Entity/Task.php:106`, `js/app/dashboard/components/TaskCompleteForm.js`).
- **Ce que le lecteur ferait de travers :** si le coursier n'a pas coché la case, il croirait la facturation perdue.

### L124. Restaurant débordé : Exacte
- **Argent :** non.
- **Preuve :** `js/app/i18n/locales/fr.json:286`, `coopcycle-app/src/i18n/locales/fr.json:224`, e-mail de retard dans `src/MessageHandler/Order/SendEmail.php:65`.
- **À noter :** une commande à emporter ne peut être retardée que depuis l'application (`js/app/foodtech/dashboard/components/ModalContent.js:245`).

---

## Page 40 : Livraison et incidents

### L6. En bref : Exacte
- **Argent :** oui.
- **Preuve :** `coopcycle-app/src/navigation/task/components/SubmitButton.tsx:95-130` (l'application envoie un incident, pas un échec), `src/Form/TaskCompleteType.php:32-35` (« terminé » ou « échec » sur le site), `src/MessageHandler/Order/CapturePayment.php:42-53`.
- **Écart avec la doc officielle :** elle explique comment déclarer un échec depuis l'application, avec un bouton « Mark task as failed » (`_app/courier.md:113-117`). L'application actuelle ne le permet plus. Cet écart concerne aussi L13, L36 et L92.

### L13. Ce que peut faire un coursier : Exacte
- **Argent :** non.
- **Preuve :** `src/Entity/Task.php:86`, `:106` et `:126`, `src/Controller/BarcodeController.php:136-160` (le scan affecte toute la livraison).

### L24. Notification à l'approche : Incomplète
- **Argent :** non.
- **Preuve :** rayon de 300 m : `src/Entity/Task.php:400`. Conditions citées (tâche affectée, compte client, régulateur) : `src/Command/GeofencingCommand.php:162-187`.
- **Ce qui manque :**
  - La surveillance ne démarre que lorsque la collecte est marquée terminée (`src/MessageHandler/Task/PickOrDrop.php:41`, `src/MessageHandler/Order/CreateGeofencingChannel.php`).
  - Elle réagit seulement à l'**entrée** dans le rayon (`src/Service/Geofencing.php:24-45`). Si le coursier est déjà à moins de 300 m quand il termine la collecte, la notification ne devrait donc pas partir. Je l'ai lu dans le réglage, pas testé.
- **Ce que le lecteur ferait de travers :** pour un client voisin du restaurant qui n'a rien reçu, il chercherait un problème de compte ou d'affectation.

### L25. Remise : Exacte
- **Argent :** oui.
- **Preuve :** note et nom : `src/MessageHandler/Task/Command/MarkAsDoneHandler.php:56-65`, `SubmitButton.tsx:116-121`. E-mail aux responsables du store : `src/MessageHandler/Task/SendEmail.php`.

### L36. Échec sans motif : Exacte
- **Argent :** non.
- **Preuve :** `src/Form/TaskCompleteType.php:24-35`, `js/app/dashboard/redux/actions.js:1125-1140` (seule la note est envoyée), `src/MessageHandler/Task/Command/MarkAsFailedHandler.php:52`.

### L37. Échec de la remise d'un repas, pas de débit : Exacte
- **Argent :** oui.
- **Preuve :** seule une tâche terminée déclenche la fin de la commande (`src/MessageHandler/Task/PickOrDrop.php:25`).

### L53. Incident fermé : Exacte
- **Argent :** oui, car appliquer une suggestion change le prix.
- **Preuve :** menu désactivé : `js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:227`. Suggestion toujours active : `js/app/admin/incidents/[id]/components/OrderDetailsSuggestion.tsx:56`. Réouverture : `IncidentHeader.tsx:54-57`. Droits du coursier : `src/Security/IncidentVoter.php`.

### L54. Actions selon l'état de la tâche : Exacte
- **Argent :** oui.
- **Preuve :** `ActionBox.tsx:116-148`, `src/MessageHandler/Task/Command/RescheduleHandler.php:35-40` (ni la commande ni le prix ne sont touchés).

### L57. Annuler la tâche depuis un incident : Exacte
- **Argent :** oui.
- **Preuve :** `src/MessageHandler/Task/Command/CancelHandler.php:47-107`, `src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php:53-88`.
- **À noter :** lue seule, la phrase « le prix est recalculé » serait trop large, car un prix saisi à la main est conservé. La page le précise quatre lignes plus bas (L61).

### L92. Client absent : Exacte
- **Argent :** oui.
- **Preuve :** `SubmitButton.tsx:112`, case à cocher dans `coopcycle-app/src/navigation/task/CompleteTab.tsx:304`, `src/MessageHandler/Task/PickOrDrop.php:25`.

### L101. Le client est-il prévenu par SMS : Exacte
- **Argent :** non.
- **Preuve :** `src/MessageHandler/Task/SendSms.php:30-69`. Aucun SMS pour un repas : `:40`.
- **À noter :** la dernière phrase, sur la notification à l'approche, a le même manque que L24. Je ne le recompte pas.

---

## Page 50 : Dispatch et créneaux

### L6. Affectation à la main, avec trois exceptions : Incomplète
- **Argent :** non.
- **Preuve :** les trois exceptions existent : `src/Spreadsheet/TaskSpreadsheetParser.php:318`, `src/Entity/Listener/DeliveryListener.php:78-90`, `src/Controller/BarcodeController.php:153-160`.
- **Ce qui manque :**
  - Il y a une quatrième exception. Un logiciel relié par l'API peut indiquer le coursier en créant ou en modifiant une livraison, avec le champ `assignedTo` (`src/Api/Dto/TaskDto.php:89-90`, `src/Api/State/DeliveryProcessor.php:403-406`).
  - Le coursier ne peut figurer que dans l'import de **tâches**. L'import de livraisons n'a pas cette colonne (`src/Spreadsheet/DeliverySpreadsheetParser.php`).
- **Ce que le lecteur ferait de travers :** il ajouterait une colonne « coursier » dans un import de livraisons, sans effet. Ou il ne saurait pas expliquer une livraison affectée par un logiciel relié.

### L7. Ce qui fixe les créneaux : Exacte
- **Argent :** non.
- **Preuve :** stores : `src/Entity/TimeSlot.php:70-89`. Restaurants : `src/Utils/OrderTimeHelper.php:90-145`, `src/Utils/ShippingDateFilter.php`.
- **À noter :** c'est un résumé. Il ne cite ni le délai de commande, ni les fermetures, ni le délai de dispatch.

### L17. Réglages du restaurateur : Exacte
- **Argent :** non.
- **Preuve :** `src/Form/Restaurant/FulfillmentMethodType.php:94-97`, `templates/form/restaurant.html.twig:38-42`. La doc officielle est d'accord (`_food_tech/restaurants/_includes/fulfillment.md`, « Allow editing »).
- **À noter :** aux mêmes conditions, il règle aussi le minimum de commande et l'activation du mode. La durée des plages est réservée à l'administrateur (`FulfillmentMethodType.php:56-74`).

### L48. Optimisation et collectes retirées : Exacte
- **Argent :** non.
- **Preuve :** le calcul part des remises et n'y rattache que la première collecte (`src/Service/RouteOptimizer.php:119-125`). Une collecte non transmise n'est pas dans le compte affiché (`:98`), puis elle est retirée de la liste (`js/app/dashboard/redux/actions.js:590-595`).

### L57. Prix d'une récurrence : Exacte
- **Argent :** oui.
- **Preuve :** `src/Service/DeliveryOrderManager.php:108-145`, `src/Pricing/PricingManager.php:138-150`.

### L81. Délai de dispatch : Exacte
- **Argent :** non.
- **Preuve :** `src/Controller/AdminController.php:475-489`, `src/Utils/ShippingDateFilter.php:81-101`. Les créneaux fixes ne passent pas par ce filtre : `src/Utils/OrderTimeHelper.php:131-145`.
- **À noter :** un cas particulier existe. Si un restaurant a des créneaux fixes à emporter mais « dès que possible » en livraison, un créneau à emporter reste proposé, puis peut être refusé au paiement (`src/Validator/Constraints/ShippingTimeRangeValidator.php:69`).

### L84. Aucune plage disponible au paiement : Incomplète
- **Argent :** oui.
- **Preuve :** la commande échoue sans que la somme soit libérée : `src/MessageHandler/Order/Command/CheckoutHandler.php:48-68`. Une commande gratuite passe : `:60`.
- **Ce qui manque :** la page ne parle que de « Stripe sur le site ». D'autres cas sont touchés, dont deux plus graves :
  - **Pawapay :** le client a déjà été **débité** quand la commande échoue (`src/Controller/PawapayController.php:67-85`). Il est même envoyé sur la page de confirmation.
  - **Mercado Pago dans l'application :** le paiement est déjà accepté avant ce contrôle (`src/Action/Order/Pay.php:160-179`).
  - **Stripe dans l'application :** la somme est réservée avant ce contrôle, comme sur le site (`Pay.php:103-120`).
  - **Paygreen :** le paiement est autorisé avant ce contrôle (`src/Controller/PaygreenController.php:101-116`).
- **Ce que le lecteur ferait de travers :** il dirait à un client Pawapay ou Mercado Pago que rien n'a été pris, alors qu'il faut le rembourser.

### L93. Qui règle les horaires : Exacte
- **Argent :** non.
- **Preuve :** `src/Security/LocalBusinessVoter.php:52-59`, `src/Form/Restaurant/FulfillmentMethodType.php:94-97`. Un régulateur seul n'y a pas accès.

### L115. Tâches disparues après l'optimisation : Exacte
- **Argent :** non.
- **Preuve :** `js/app/dashboard/redux/actions.js:582-602`, bouton d'annulation dans `js/app/dashboard/components/TaskList.js`.
- **À noter :** on ne peut annuler que la dernière optimisation, et seulement tant que la page n'a pas été rechargée (`js/app/dashboard/redux/optimReducers.js`).

### L127. Restaurants débordés : Incomplète
- **Argent :** non.
- **Preuve :** le délai de dispatch et la remise à zéro chaque nuit sont justes : `src/Utils/ShippingDateFilter.php:81-101`, `src/Scheduler/BaseProvider.php:31`. Les règles propres au restaurant remplacent celles par défaut : `src/Utils/PreparationTimeCalculator.php`.
- **Ce qui manque :** « ce mode n'a pas d'effet en créneaux fixes » est trop catégorique. Il ne change pas les créneaux proposés, mais il avance l'heure de début de préparation calculée pour les nouvelles commandes (`src/Utils/OrderTimelineCalculator.php`).
- **Ce que le lecteur ferait de travers :** il dirait au restaurant que ce mode ne sert à rien, puis ne comprendrait pas pourquoi les heures de préparation affichées ont avancé. Impact faible.

---

## Décompte

| Page | Exacte | Incomplète | Fausse | Invérifiable | Total | Dont argent |
|---|---|---|---|---|---|---|
| 01 Glossaire | 5 | 1 | 0 | 0 | 6 | 3 |
| 10 Commandes | 7 | 3 | 0 | 0 | 10 | 7 |
| 40 Livraison | 10 | 1 | 0 | 0 | 11 | 7 |
| 50 Dispatch | 7 | 3 | 0 | 0 | 10 | 2 |
| **Total** | **29** | **8** | **0** | **0** | **37** | **19** |

**Sur l'argent :** 19 lignes, dont 15 exactes et 4 incomplètes. Dans l'ordre d'importance :
1. Page 50, L84 : un client Pawapay ou Mercado Pago peut être débité sans commande.
2. Page 10, L41 : « annulez depuis l'application » ne marche pas pour un régulateur.
3. Page 10, L112 : un régulateur peut encore terminer la remise, et donc débiter.
4. Page 01, L88 : Pawapay n'est pas une carte.

**Incomplètes sans argent :** page 10 L21, page 40 L24, page 50 L6 et L127.

**Écarts avec la doc officielle :**
- la durée du mode rush (page 01, L40) ;
- les créneaux des restaurants (page 01, L52) ;
- le bouton de remboursement (page 01, L90) ;
- l'échec déclaré depuis l'application (page 40, L6).
