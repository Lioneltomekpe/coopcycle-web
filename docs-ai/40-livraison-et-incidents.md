# Livraison et incidents

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Une livraison est faite de tâches : au moins une collecte et une remise. Le coursier affecté démarre et termine chacune de ses tâches ; en cas de problème, il signale un incident depuis l'application, ou un échec depuis le site web (coopcycle-app : src/navigation/task/components/SubmitButton.tsx ; templates/profile/complete_task.html.twig). Quand la remise d'un repas est terminée, la commande est terminée et le client débité, sauf s'il paie en espèces, ou s'il a déjà été débité à la commande avec Mercado Pago ou Pawapay (src/Controller/PawapayController.php, src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php).
Un incident signale un problème sur une tâche. Il reste ouvert jusqu'à ce qu'on le ferme : à l'écran, c'est un régulateur qui le fait. Le régulateur peut d'abord agir : reprogrammer, annuler la tâche, corriger l'adresse ou le prix. Ces actions ne ferment pas l'incident toutes seules. En reprogrammant ou en corrigeant l'adresse, il peut choisir de le fermer en même temps (src/Action/Incident/IncidentAction.php).

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Coursier | Dans l'application, un coursier n'agit que sur les tâches qui lui sont affectées. Il peut les démarrer, les terminer et y déclarer un incident. En scannant un colis, il peut prendre une livraison libre ou se désaffecter d'une livraison entière (voir « Scan de colis »). À l'écran, déclarer un échec se fait depuis le site web, pas dans l'application (pour l'API et Cyke, voir « Échec d'une tâche ») (src/Entity/Task.php, src/Controller/BarcodeController.php, templates/profile/complete_task.html.twig, coopcycle-app : src/navigation/task/components/SubmitButton.tsx, src/navigation/courier/barcode/Barcode.tsx). |
| Régulateur, administrateur | Toutes les actions sur toutes les tâches, plus : annuler, restaurer (une tâche annulée), reprogrammer, dupliquer une tâche. Traiter et fermer tous les incidents (src/Entity/Task.php, src/Security/IncidentVoter.php). |
| Store | Annuler sa livraison tant qu'aucune tâche n'est affectée. Par l'API seulement : la marquer comme collectée ou remise, et consulter tous les incidents de ses tâches. Sur le site, le bouton « Preuves de Livraison » télécharge aussi les incidents des remises, mais seulement pour les livraisons qui ont une photo ou une signature sur la période choisie (src/Entity/Delivery.php, src/Action/Delivery/Cancel.php, src/Security/IncidentVoter.php, src/Action/Delivery/PODExport.php). |
| Client | Reçoit un SMS de suivi ou une notification à l'approche du coursier, selon les cas décrits plus bas. |

## Comment ça marche

1. **Création des tâches.** Pour un repas, la collecte et la remise sont créées quand la commande est acceptée. Rien n'est créé pour l'emporter (src/MessageHandler/Order/CreateTasks.php). Pour un store, les tâches sont créées avec la livraison.
2. **Affectation.** Un régulateur affecte la tâche à un coursier. Si le store a un « Livreur·euse par défaut », ses livraisons sont affectées à ce coursier dès leur création, sauf les tâches déjà placées dans une tournée. Un coursier peut aussi prendre une livraison libre en scannant un colis. Une tâche peut enfin arriver déjà affectée, par un import ou par un logiciel relié par l'API (src/Entity/Listener/DeliveryListener.php, src/Controller/BarcodeController.php, src/Import/TaskImportHandler.php, src/Api/State/DeliveryProcessor.php). Voir la page Dispatch et créneaux.
3. **Démarrage.** Le coursier démarre la tâche, qui passe « en cours ». Pour une livraison de colis, un SMS avec un lien de suivi part au téléphone de l'adresse de cette tâche, s'il est connu et si l'envoi de SMS est activé. Au démarrage de la collecte, c'est donc le contact du lieu de collecte qui le reçoit ; le destinataire ne le reçoit qu'au démarrage de la remise. Pas de SMS pour les commandes de repas (src/MessageHandler/Task/SendSms.php).
4. **Collecte.** Le coursier termine la collecte. Pour un store, ses responsables reçoivent un e-mail (src/MessageHandler/Task/SendEmail.php). Si la livraison est liée à une commande, le logiciel commence à surveiller l'approche du point de remise (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CreateGeofencingChannel.php).
5. **Approche.** Quand le coursier arrive à moins de **300 m** de la remise, le client de la commande reçoit une notification dans l'application (pas de SMS), s'il a un compte et si la tâche est toujours affectée à un coursier. Une livraison créée par un store n'a pas de client enregistré : personne ne reçoit cette notification. Pour un formulaire public, le client est la personne qui l'a rempli (src/Command/GeofencingCommand.php, src/Service/DeliveryOrderManager.php, src/Controller/EmbedController.php). La surveillance commence quand la collecte est terminée : si le coursier est déjà à moins de 300 m à ce moment, la notification peut ne pas partir. Pas de notification non plus si la commande a été passée par un régulateur pour le compte du client (src/Entity/Task.php, src/Command/GeofencingCommand.php).
6. **Remise.** Le coursier termine la remise. Il peut ajouter une note et le nom de la personne qui a reçu. Pour un repas, la commande passe à « terminée » et le paiement est débité, sauf avec Mercado Pago ou Pawapay, où le client est en pratique débité dès la commande. Un paiement en espèces est seulement marqué comme payé (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php, src/Service/MercadopagoManager.php). Pour un store, ses responsables reçoivent un nouvel e-mail (src/MessageHandler/Task/Command/MarkAsDoneHandler.php, src/MessageHandler/Task/SendEmail.php).

## Règles et cas particuliers

**Ordre et statuts des tâches**
- Une tâche passe de « à faire » à « en cours », puis à « terminée », « échouée » ou « annulée ». On peut terminer une tâche sans l'avoir démarrée (config/packages/workflow.yaml).
- Une remise ne peut être terminée ou déclarée en échec que si la collecte de la livraison est elle-même terminée ou en échec. S'il y a plusieurs remises, chacune dépend de la collecte, pas de la remise précédente. Trois exceptions, d'après le code : une livraison créée avec plusieurs collectes n'a aucun ordre imposé ; une remise ajoutée après la création de la livraison ne dépend pas de la collecte ; si un régulateur envoie la livraison vers un entrepôt, les étapes se suivent une à une : collecte, dépôt à l'entrepôt, enlèvement à l'entrepôt, remise finale (src/Entity/Delivery.php, src/Entity/Listener/DeliveryListener.php, src/Api/State/DeliveryProcessor.php, src/Api/State/WarehouseRelayProcessor.php). Exemple, avec une seule collecte : impossible de valider la remise avant la collecte (src/MessageHandler/Task/Command/MarkAsDoneHandler.php, src/MessageHandler/Task/Command/MarkAsFailedHandler.php).
- Une tâche déjà terminée, en échec ou annulée ne peut plus être terminée ni déclarée en échec (src/MessageHandler/Task/Command/MarkAsDoneHandler.php).
- Un régulateur peut restaurer une tâche annulée, sur le site : elle revient à « à faire ». Si la commande a été annulée aussi, la commande reste annulée. Une tâche en échec se reprogramme, elle ne se restaure pas (js/app/dashboard/components/TaskModalContent.js, src/MessageHandler/Task/Command/RestoreHandler.php).

**Échec d'une tâche**
- Celui qui déclare l'échec sur le site peut ajouter une note, mais aucun motif ne lui est demandé : le motif se choisit en signalant un incident (src/Form/TaskCompleteType.php, js/app/dashboard/redux/actions.js ; coopcycle-app : src/navigation/task/components/SubmitButton.tsx). La tâche passe au statut « échouée » (« Échec » dans l'application) (src/MessageHandler/Task/Command/MarkAsFailedHandler.php).
- L'échec de la remise d'un repas ne termine pas la commande. Le client n'est donc **pas débité** tant que personne n'agit, sauf avec Mercado Pago ou Pawapay, où le client est en pratique débité dès la commande (src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php). Ensuite, la commande peut être annulée ou la tâche reprogrammée (src/Domain/Order/Workflow/Guard.php, src/MessageHandler/Task/PickOrDrop.php).
- Pour une livraison de colis, un échec envoie un e-mail aux responsables du store, comme une réussite (src/MessageHandler/Task/SendEmail.php).

- Un échec et un incident sont deux choses différentes. L'échec change le statut de la tâche et s'inscrit dans son historique, mais n'ouvre pas à lui seul de fiche incident (src/MessageHandler/Task/Command/MarkAsFailedHandler.php, src/Action/Incident/CreateIncident.php). La doc officielle dit encore que le coursier déclare un échec depuis l'application ([Courier](https://docs.coopcycle.org/en/app/courier/)) : ce n'est plus le cas, il y signale un incident (coopcycle-app : src/navigation/courier/TaskListPage.tsx, src/navigation/task/components/SubmitButton.tsx).

- **L'application des coursiers déclare un incident, pas un échec.** Glisser la tâche vers la gauche ouvre « Signaler un incident ». La tâche garde son statut, sauf si le coursier coche « Valider la tâche » : elle passe alors à « terminée ». Si c'est la remise d'un repas, la commande est terminée et le client débité, comme pour une remise réussie (coopcycle-app : src/navigation/courier/TaskListPage.tsx, src/navigation/task/components/SubmitButton.tsx ; src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php). Remplacer l'échec par un incident est voulu : le régulateur décide ensuite de la suite ([demande d'origine](https://github.com/coopcycle/coopcycle-app/issues/1694)).
- Un échec se déclare depuis le site web : par un régulateur dans le tableau de dispatch, si la tâche est affectée à un coursier, ou par un coursier dans sa page de tâches. Il peut aussi venir de l'API, mais seulement avec un compte de régulateur ou de coursier, pas avec la clé d'un store. Il peut enfin venir de Cyke, pour un store relié à ce service (js/app/dashboard/components/TaskModalContent.js, js/app/dashboard/redux/actions.js, templates/profile/complete_task.html.twig, src/Entity/Task.php, src/Api/State/CykeWebhookProcessor.php).

**Incidents**
- Un incident est rattaché à une tâche. Il a un titre (par défaut le libellé du motif), une priorité (haute, moyenne, basse) et un statut : ouvert ou fermé (src/Entity/Incident/Incident.php, src/Action/Incident/CreateIncident.php).
- Déclarer un incident ne change pas le statut de la tâche, sauf si l'on choisit en même temps de valider la tâche : elle passe alors à « terminée ». Le coursier a ce choix dans l'application. Le régulateur l'a sur le site, dans le tableau de dispatch et sur la page de la commande (menu « Plus »), et dans l'application (src/MessageHandler/Task/Command/IncidentHandler.php, js/app/components/ReportIncidentModalContent.js, templates/order/_partials/navbar.html.twig ; coopcycle-app : src/navigation/task/components/SubmitButton.tsx, src/navigation/dispatch/TaskActionsMenu.tsx).
- En signalant un incident, on choisit un motif dans une liste : la liste propre au store ou au restaurant si elle existe, sinon la liste par défaut. Le transporteur DB Schenker a sa propre liste, mais elle n'apparaît que dans le rapport au transporteur rempli par un régulateur (src/Action/Task/FailureReasons.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/TransporterReport.tsx).
- Liste par défaut : endommagé, perdu, en retard, client absent, commerce fermé, adresse incorrecte, refusé par le client, article manquant, article incorrect, météo, panne de véhicule, circulation, problème d'itinéraire, douane, rupture de stock, adresse inaccessible, fonds insuffisants, erreur de saisie, emballage, fermeture pour congés, adresse à vérifier, prix à vérifier (src/Resources/config/failure_reasons.yml).
- Le logiciel crée lui-même un incident dans deux cas :
  - « Prix à vérifier », quand un jeu de règles est utilisé mais qu'aucune règle ne donne de prix, ou quand une suggestion est acceptée sur une livraison sans store (voir plus bas). Pour un store sans jeu de règles, la livraison est à 0 € et **aucun incident n'est créé** (src/Pricing/PriceReviewIncidents.php, src/Pricing/PricingManager.php) ;
  - « Adresse à vérifier », quand l'adresse d'un colis reçu d'un transporteur est introuvable, ou trouvée à plus de 50 km du point central de l'instance. Dans ce second cas, l'adresse trouvée est gardée : elle peut être juste (src/Transporter/ImportFromPoint.php).
- Sur un incident fermé, le menu « Prendre des mesures » est désactivé. Une suggestion en attente peut quand même encore être appliquée ou refusée, et l'appliquer recalcule le prix. L'incident peut être rouvert. Par l'API seulement, un coursier peut aussi fermer un incident de ses tâches ou qu'il a déclaré (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx, js/app/admin/incidents/ux-react-controllers/Incident/IncidentHeader.tsx, js/app/admin/incidents/[id]/components/OrderDetailsSuggestion.tsx, src/Security/IncidentVoter.php).
- Actions possibles sur un incident, pour un régulateur. Si la tâche est déjà « terminée », reprogrammer, annuler la tâche et corriger l'adresse ne sont plus proposés. Si elle est « annulée », on peut encore la reprogrammer, mais une commande annulée n'est pas rétablie et le prix n'est pas recalculé (src/Action/Incident/IncidentAction.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx) :
  - **reprogrammer** la tâche à de nouveaux horaires. La tâche est désaffectée et revient à « à faire ». L'incident peut être fermé dans le même geste ;
  - **appliquer une différence de prix**, en plus ou en moins, pour une livraison de colis rattachée à un store et dont la commande n'est pas annulée. Pour un repas ou une livraison sans store, le bouton est grisé (js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx). Voir la page Tarification et frais ;
  - **annuler la tâche**. Pour une livraison de colis, le trajet et le prix sont recalculés. Si toutes les tâches de la livraison sont alors annulées, la commande l'est aussi. Si la commande est déjà terminée, l'annulation n'est refusée que si toutes les autres tâches de la livraison sont déjà annulées. Sinon, la tâche est annulée et le prix est recalculé. Exemple : une seconde remise, car la commande est « terminée » dès la première remise faite (src/MessageHandler/Task/Command/CancelHandler.php, src/MessageHandler/Task/PickOrDrop.php) ;
  - **corriger l'adresse**, uniquement pour un incident « Adresse à vérifier ». On choisit une adresse du carnet du store ou une adresse géolocalisée. Pour une livraison de colis, le trajet et le prix sont recalculés ;
  - **accepter ou refuser une suggestion** de modification de la livraison jointe à l'incident. L'acceptation applique la modification. Pour une livraison de colis, elle force le recalcul du prix : elle remplace aussi un prix saisi à la main. Attention, d'après le code : si la livraison n'a pas de store, le prix passe à 0 €, avec un incident « Prix à vérifier ». Si aucun jeu de règles n'est choisi, ni pour le store ni pour la livraison, il passe aussi à 0 €, sans incident. Le prix d'un repas ne change pas (src/Action/Incident/IncidentAction.php, src/Pricing/PricingManager.php) ;
  - **envoyer un rapport au transporteur**, pour les stores reliés à DB Schenker uniquement.
- Annuler une tâche ou corriger une adresse ne change ni un prix saisi à la main, ni un prix provisoire de 0 €, ni le prix d'une commande venue d'un formulaire public ou d'un devis confirmé par l'API. Le prix provisoire de 0 € se corrige à part. Voir la page Tarification et frais (src/Entity/Sylius/Order.php, src/Controller/EmbedController.php, src/Action/Delivery/ConfirmQuote.php).
- Depuis l'incident, un régulateur peut aussi rembourser, si au moins un paiement de la commande a été débité et si la commande n'est pas annulée. Pour un repas, il peut aussi créer un avoir (src/Controller/Utils/IncidentTrait.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx). Voir la page Paiement et remboursement.
- **Écart avec la doc officielle :** elle dit qu'un incident ne peut pas encore changer le prix ([Incidents](https://docs.coopcycle.org/en/admin/Incidents/)). Le logiciel le permet pour une livraison de colis (src/Action/Incident/IncidentAction.php).

**Annulation d'une livraison par le store**
- Impossible dès qu'une tâche est affectée à un coursier (src/Action/Delivery/Cancel.php). Exception, d'après le code : pour un store relié à Shopify, Urbantz ou RDC, une annulation faite dans ce service annule la livraison, même avec un coursier affecté (src/Api/State/ShopifyWebhookProcessor.php, src/Api/State/UrbantzWebhookProcessor.php, src/Integration/Rdc/Coopcycle/RdcServiceRequestUpdater.php).

## Ce qui dépend de votre coopérative

| Réglage | Où | Source |
|---|---|---|
| Listes de motifs d'échec personnalisées, par store ou restaurant | Fiche store ou restaurant | src/Form/StoreType.php, src/Form/RestaurantType.php |
| Envoi de SMS (activation et prestataire) | Réglages | src/Service/SettingsManager.php |
| Liaison à un transporteur (DB Schenker) | Fiche store | src/Form/StoreType.php, src/Action/Incident/IncidentAction.php |

**Preuve de livraison.** Avant de valider une tâche, le coursier peut ajouter une photo, une signature, ou les deux. Dans l'application, chaque coursier peut choisir d'ouvrir directement l'écran de signature ([doc officielle, Courier](https://docs.coopcycle.org/en/app/courier/)). Le logiciel conserve ces images avec la tâche (src/Entity/TaskImage.php).

**Scan de colis.** Le coursier scanne l'étiquette du colis dans l'application. Le bouton de scan est désactivé par défaut : chaque coursier l'active sur son téléphone, dans un écran caché qui s'ouvre en appuyant plusieurs fois sur le numéro de version, dans le menu (coopcycle-app : src/navigation/components/DrawerContent.tsx, src/navigation/home/FeatureFlags.tsx, src/redux/App/reducers.ts). Le scan ne valide jamais la tâche à lui seul, mais il s'inscrit dans son historique. Selon le cas (src/Controller/BarcodeController.php, coopcycle-app : src/navigation/courier/barcode/Barcode.tsx) :
- tâche affectée à personne : toute la livraison est affectée au coursier, **sans confirmation**. Exception, d'après le code : pour une tâche isolée (sans livraison), le scan échoue et la tâche n'est pas affectée ;
- collecte à faire : l'application propose de la démarrer. Collecte en cours : elle ouvre l'écran de validation ;
- collecte faite, remise en cours : elle ouvre l'écran de validation de la remise ;
- collecte faite, remise pas démarrée : elle propose au coursier de s'affecter la livraison si elle est à un autre, ou de démarrer la remise ou de s'en désaffecter si elle est à lui.

Depuis l'écran de scan, le coursier peut aussi appeler le destinataire, ajouter une note ou signaler un incident (coopcycle-app : src/navigation/courier/barcode/Barcode.tsx, src/navigation/courier/barcode/BarcodeReport.tsx). **Non vérifié car nécessitant un test :** d'après le code, le serveur refuse d'enregistrer cette note (src/Entity/Task.php, src/Security/TaskOperationsVoter.php).

## Questions fréquentes

**Le coursier ne peut pas valider la remise, pourquoi ?**
La collecte (ou l'enlèvement à l'entrepôt, si la livraison passe par un entrepôt) n'est pas encore terminée ou en échec, ou la tâche n'est pas affectée à ce coursier. Une livraison créée avec plusieurs collectes n'a pas ce blocage.

**Le client était absent, que se passe-t-il ?**
Dans l'application, le coursier signale un incident avec le motif « client absent », sans cocher « Valider la tâche » (coopcycle-app : src/navigation/task/components/SubmitButton.tsx). Pour un repas, la commande n'est alors pas terminée et le client n'est pas débité, sauf avec Mercado Pago ou Pawapay, où le client est en pratique débité dès la commande (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php). Le régulateur décide ensuite : reprogrammer, ou annuler la commande.

**Un incident ferme-t-il la tâche ?**
Non, sauf si le coursier (dans l'application) ou le régulateur (dans le tableau de dispatch, sur la page de la commande ou dans l'application) choisit de valider la tâche en le signalant : elle passe alors à « terminée ». Sinon, elle garde son statut (js/app/components/ReportIncidentModalContent.js ; coopcycle-app : src/navigation/task/components/SubmitButton.tsx). Le régulateur choisit l'action à mener.

**Comment corriger une mauvaise adresse ?**
Avec un incident « Adresse à vérifier », le régulateur peut remplacer l'adresse. Le prix d'une livraison de colis est recalculé, sauf s'il a été saisi à la main, s'il est resté au prix provisoire de 0 €, ou si la commande vient d'un formulaire public ou d'un devis confirmé par l'API. Celui d'un repas ne change pas.

**Le client reçoit-il un SMS ?**
Pour une livraison de colis, oui, au démarrage de la remise, si les SMS sont activés et son téléphone connu. Au démarrage de la collecte, c'est le contact du lieu de collecte qui est prévenu. Pour un repas, non. Un client qui a un compte reçoit une notification sur l'application à l'approche du coursier, sauf si un régulateur a passé la commande à sa place. Pour une livraison créée par un store, personne ne la reçoit.

**Un store peut-il annuler une livraison en cours ?**
Non, plus dès qu'un coursier est affecté (exception avec Shopify, Urbantz ou RDC, voir « Annulation d'une livraison par le store »). Il doit contacter la coopérative.

## Sources
- config/packages/workflow.yaml
- js/app/admin/incidents/[id]/components/OrderDetailsSuggestion.tsx
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/TransporterReport.tsx
- js/app/admin/incidents/ux-react-controllers/Incident/IncidentHeader.tsx
- js/app/components/ReportIncidentModalContent.js
- js/app/dashboard/components/TaskModalContent.js
- js/app/dashboard/redux/actions.js
- src/Action/Delivery/Cancel.php
- src/Action/Delivery/ConfirmQuote.php
- src/Action/Delivery/PODExport.php
- src/Action/Incident/CreateIncident.php
- src/Action/Incident/IncidentAction.php
- src/Action/Task/FailureReasons.php
- src/Api/State/CykeWebhookProcessor.php
- src/Api/State/DeliveryProcessor.php
- src/Api/State/ShopifyWebhookProcessor.php
- src/Api/State/UrbantzWebhookProcessor.php
- src/Api/State/WarehouseRelayProcessor.php
- src/Command/GeofencingCommand.php
- src/Controller/BarcodeController.php
- src/Controller/EmbedController.php
- src/Controller/PawapayController.php
- src/Controller/Utils/IncidentTrait.php
- src/Domain/Order/Workflow/Guard.php
- src/Entity/Delivery.php
- src/Entity/Incident/Incident.php
- src/Entity/Listener/DeliveryListener.php
- src/Entity/Sylius/Order.php
- src/Entity/Task.php
- src/Entity/TaskImage.php
- src/Form/RestaurantType.php
- src/Form/StoreType.php
- src/Form/TaskCompleteType.php
- src/Import/TaskImportHandler.php
- src/Integration/Rdc/Coopcycle/RdcServiceRequestUpdater.php
- src/MessageHandler/Order/CapturePayment.php
- src/MessageHandler/Order/CreateGeofencingChannel.php
- src/MessageHandler/Order/CreateTasks.php
- src/MessageHandler/Order/UpdateState.php
- src/MessageHandler/Task/Command/CancelHandler.php
- src/MessageHandler/Task/Command/IncidentHandler.php
- src/MessageHandler/Task/Command/MarkAsDoneHandler.php
- src/MessageHandler/Task/Command/MarkAsFailedHandler.php
- src/MessageHandler/Task/Command/RescheduleHandler.php
- src/MessageHandler/Task/Command/RestoreHandler.php
- src/MessageHandler/Task/PickOrDrop.php
- src/MessageHandler/Task/SendEmail.php
- src/MessageHandler/Task/SendSms.php
- src/Pricing/PriceReviewIncidents.php
- src/Pricing/PricingManager.php
- src/Resources/config/failure_reasons.yml
- src/Security/IncidentVoter.php
- src/Security/TaskOperationsVoter.php
- src/Service/DeliveryOrderManager.php
- src/Service/MercadopagoManager.php
- src/Service/SettingsManager.php
- src/Transporter/ImportFromPoint.php
- templates/order/_partials/navbar.html.twig
- templates/profile/complete_task.html.twig

Application mobile (dépôt coopcycle-app, commit 0de4b8859) :
- coopcycle-app : src/navigation/components/DrawerContent.tsx
- coopcycle-app : src/navigation/courier/TaskListPage.tsx
- coopcycle-app : src/navigation/courier/barcode/Barcode.tsx
- coopcycle-app : src/navigation/courier/barcode/BarcodeReport.tsx
- coopcycle-app : src/navigation/dispatch/TaskActionsMenu.tsx
- coopcycle-app : src/navigation/home/FeatureFlags.tsx
- coopcycle-app : src/navigation/task/components/SubmitButton.tsx
- coopcycle-app : src/redux/App/reducers.ts

Documentation officielle :
- https://docs.coopcycle.org/en/admin/Incidents/
- https://docs.coopcycle.org/en/app/courier/

Autres sources :
- https://github.com/coopcycle/coopcycle-app/issues/1694
