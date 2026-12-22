# Livraison et incidents

> Basé sur le commit a55369a68 du 2026-12-22.

## En bref
Une livraison est faite de tâches : au moins une collecte et une remise. Le coursier affecté démarre, termine ou déclare en échec chacune de ses tâches. Quand la remise d'un repas est terminée, la commande est terminée et le client débité.
Un incident signale un problème sur une tâche. Il reste ouvert jusqu'à ce qu'un régulateur le traite : reprogrammer, annuler la tâche, corriger l'adresse ou le prix.

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Coursier | Sur les tâches qui lui sont affectées : démarrer, terminer, déclarer en échec, se désaffecter. Prendre une tâche libre. Déclarer un incident. Voir et suivre les incidents de ses tâches ou ceux qu'il a déclarés (src/Entity/Task.php, src/Action/Task/AssignTrait.php, src/Security/IncidentVoter.php). |
| Régulateur, administrateur | Toutes les actions sur toutes les tâches, plus : annuler, restaurer, reprogrammer, dupliquer une tâche. Traiter et fermer tous les incidents (src/Entity/Task.php, src/Security/IncidentVoter.php). |
| Store | Marquer sa livraison comme collectée ou remise, l'annuler tant qu'aucune tâche n'est affectée. Consulter les incidents de ses tâches par l'API (src/Entity/Delivery.php, src/Action/Delivery/Cancel.php, src/Security/IncidentVoter.php). |
| Client | Reçoit un SMS de suivi ou une notification à l'approche du coursier, selon les cas décrits plus bas. |

## Comment ça marche

1. **Création des tâches.** Pour un repas, la collecte et la remise sont créées quand la commande est acceptée. Rien n'est créé pour l'emporter (src/MessageHandler/Order/CreateTasks.php). Pour un store, les tâches sont créées avec la livraison.
2. **Affectation.** Un régulateur affecte la tâche à un coursier. Voir la page Dispatch et créneaux.
3. **Démarrage.** Le coursier démarre la tâche, qui passe « en cours ». Pour une livraison de colis, le destinataire reçoit alors un SMS avec un lien de suivi, si l'adresse a un téléphone et si l'envoi de SMS est activé. Pas de SMS pour les commandes de repas (src/MessageHandler/Task/SendSms.php).
4. **Collecte.** Le coursier termine la collecte. Si la livraison est liée à une commande, le logiciel commence à surveiller l'approche du point de remise (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CreateGeofencingChannel.php).
5. **Approche.** Quand le coursier arrive à moins de **300 m** de la remise, le client de la commande reçoit une notification dans l'application (pas de SMS), s'il a un compte et si la tâche est toujours affectée à un coursier. Pas de notification si la commande a été passée par un administrateur ou un régulateur pour le compte du client (src/Entity/Task.php, src/Command/GeofencingCommand.php).
6. **Remise.** Le coursier termine la remise. Il peut ajouter une note et le nom de la personne qui a reçu. Pour un repas, la commande passe à « terminée » et le paiement est débité. Pour un store, les responsables du store reçoivent un e-mail (src/MessageHandler/Task/Command/MarkAsDoneHandler.php, src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Task/SendEmail.php).

## Règles et cas particuliers

**Ordre et statuts des tâches**
- Une tâche passe de « à faire » à « en cours », puis à « terminée », « échouée » ou « annulée ». On peut terminer une tâche sans l'avoir démarrée (config/packages/workflow.yaml).
- Une tâche ne peut être terminée ou déclarée en échec que si la tâche précédente de la livraison est elle-même terminée ou en échec. Exemple : impossible de valider la remise avant la collecte (src/MessageHandler/Task/Command/MarkAsDoneHandler.php, src/MessageHandler/Task/Command/MarkAsFailedHandler.php).
- Une tâche déjà terminée, en échec ou annulée ne peut plus être terminée ni déclarée en échec (src/MessageHandler/Task/Command/MarkAsDoneHandler.php).
- Un régulateur peut restaurer une tâche : elle revient à « à faire » (src/MessageHandler/Task/Command/RestoreHandler.php).

**Échec d'une tâche**
- Le coursier choisit un motif d'échec et peut ajouter une note. La tâche passe « en échec » (src/MessageHandler/Task/Command/MarkAsFailedHandler.php).
- L'échec de la remise d'un repas ne termine pas la commande. Le client n'est donc **pas débité** tant que personne n'agit. Ensuite, la commande peut être annulée ou la tâche restaurée puis relancée (src/Domain/Order/Workflow/Guard.php, src/MessageHandler/Task/PickOrDrop.php).
- Pour une livraison de colis, un échec envoie un e-mail aux responsables du store, comme une réussite (src/MessageHandler/Task/SendEmail.php).
- La liste des motifs proposés est, dans l'ordre : la liste propre au store ou au restaurant si elle existe, sinon la liste par défaut. Pour les stores reliés au transporteur DB Schenker, c'est la liste de ce transporteur (src/Action/Task/FailureReasons.php).
- Liste par défaut : endommagé, perdu, en retard, client absent, commerce fermé, adresse incorrecte, refusé par le client, article manquant, article incorrect, météo, panne de véhicule, circulation, problème d'itinéraire, douane, rupture de stock, adresse inaccessible, fonds insuffisants, erreur de saisie, emballage, fermeture pour congés, adresse à vérifier, prix à revoir (src/Resources/config/failure_reasons.yml).

- Un échec et un incident sont deux choses différentes. L'échec change le statut de la tâche et s'inscrit dans son historique, mais n'ouvre pas à lui seul de fiche incident (src/MessageHandler/Task/Command/MarkAsFailedHandler.php, src/Action/Incident/CreateIncident.php). Dans l'application, le coursier déclare un échec en glissant la tâche vers la gauche ([doc officielle, Courier](https://docs.coopcycle.org/en/app/courier/)).

> **Non vérifié :** l'application des coursiers (autre dépôt) pourrait déclarer un incident en même temps que l'échec. La doc officielle décrit le même geste pour « terminer avec un incident » ([Incidents](https://docs.coopcycle.org/en/admin/Incidents/)).

**Incidents**
- Un incident est rattaché à une tâche. Il a un titre (par défaut le libellé du motif), une priorité (haute, moyenne, basse) et un statut : ouvert ou fermé (src/Entity/Incident/Incident.php, src/Action/Incident/CreateIncident.php).
- Déclarer un incident ne change pas le statut de la tâche (src/MessageHandler/Task/Command/IncidentHandler.php).
- Le logiciel crée lui-même un incident dans deux cas :
  - « prix à revoir », quand le store a un jeu de règles mais qu'aucune règle ne correspond. Sans jeu de règles, la livraison est à 0 € et **aucun incident n'est créé** (src/Pricing/PriceReviewIncidents.php, src/Pricing/PricingManager.php) ;
  - « adresse à vérifier », quand l'adresse d'un colis reçu d'un transporteur est introuvable (src/Transporter/ImportFromPoint.php).
- Un incident fermé peut être rouvert (js/app/admin/incidents/ux-react-controllers/Incident/IncidentHeader.tsx).
- Actions possibles sur un incident, pour un régulateur (src/Action/Incident/IncidentAction.php) :
  - **reprogrammer** la tâche à de nouveaux horaires. La tâche est désaffectée et revient à « à faire ». L'incident peut être fermé dans le même geste ;
  - **appliquer une différence de prix** à la commande, en plus ou en moins. Le total ne peut pas devenir négatif ;
  - **annuler la tâche**, avec recalcul du trajet et du prix pour une livraison de colis. Si c'était la dernière tâche active, la commande est annulée ;
  - **corriger l'adresse**, uniquement pour un incident « adresse à vérifier ». On choisit une adresse du carnet du store ou une adresse géolocalisée. Le prix est recalculé, sauf prix saisi à la main ou commande de repas ;
  - **accepter ou refuser une suggestion** de modification de la livraison jointe à l'incident. L'acceptation applique la modification et recalcule le prix ;
  - **envoyer un rapport au transporteur**, pour les stores reliés à DB Schenker uniquement.
- Depuis l'incident, un régulateur peut aussi rembourser, si au moins un paiement de la commande a été débité (src/Controller/Utils/IncidentTrait.php). Voir la page Paiement et remboursement.
- **Écart avec la doc officielle :** elle dit qu'un incident ne peut pas encore changer le prix ([Incidents](https://docs.coopcycle.org/en/admin/Incidents/)). Le logiciel le permet (src/Action/Incident/IncidentAction.php).

**Annulation d'une livraison par le store**
- Impossible dès qu'une tâche est affectée à un coursier (src/Action/Delivery/Cancel.php).

## Ce qui dépend de votre coopérative

| Réglage | Où | Source |
|---|---|---|
| Listes de motifs d'échec personnalisées, par store ou restaurant | Fiche store ou restaurant | src/Form/StoreType.php, src/Form/RestaurantType.php |
| Envoi de SMS (activation et prestataire) | Réglages | src/Service/SettingsManager.php |
| Liaison à un transporteur (DB Schenker) | Fiche store | src/Action/Incident/IncidentAction.php |

**Preuve de livraison.** Avant de valider une tâche, le coursier peut ajouter une photo, une signature, ou les deux. Dans l'application, chaque coursier peut choisir d'ouvrir directement l'écran de signature ([doc officielle, Courier](https://docs.coopcycle.org/en/app/courier/)). Le logiciel conserve ces images avec la tâche (src/Entity/TaskImage.php).

> **Non vérifié :** le scan de colis se fait dans l'application des coursiers (autre dépôt) et n'est pas décrit dans la doc officielle.

## Questions fréquentes

**Le coursier ne peut pas valider la remise, pourquoi ?**
La collecte n'est pas encore terminée ou en échec, ou la tâche n'est pas affectée à ce coursier.

**Le client était absent, que se passe-t-il ?**
Le coursier déclare l'échec avec le motif « client absent ». Pour un repas, la commande n'est pas terminée et le client n'est pas débité. Le régulateur décide ensuite : reprogrammer, ou annuler la commande.

**Un incident ferme-t-il la tâche ?**
Non. La tâche garde son statut. Le régulateur choisit l'action à mener.

**Comment corriger une mauvaise adresse ?**
Avec un incident « adresse à vérifier », le régulateur peut remplacer l'adresse. Le prix d'une livraison de colis est recalculé, sauf s'il a été saisi à la main. Celui d'un repas ne change pas.

**Le client reçoit-il un SMS ?**
Pour une livraison de colis, oui au démarrage de la tâche, si les SMS sont activés et le téléphone connu. Pour un repas, non. Un client qui a un compte reçoit une notification sur l'application à l'approche du coursier.

**Un store peut-il annuler une livraison en cours ?**
Non, plus dès qu'un coursier est affecté. Il doit contacter la coopérative.

## Sources
- config/packages/workflow.yaml
- js/app/admin/incidents/ux-react-controllers/Incident/IncidentHeader.tsx
- src/Action/Delivery/Cancel.php
- src/Action/Incident/CreateIncident.php
- src/Action/Incident/IncidentAction.php
- src/Action/Task/AssignTrait.php
- src/Action/Task/FailureReasons.php
- src/Command/GeofencingCommand.php
- src/Controller/Utils/IncidentTrait.php
- src/Domain/Order/Workflow/Guard.php
- src/Entity/Delivery.php
- src/Entity/Incident/Incident.php
- src/Entity/Task.php
- src/Entity/TaskImage.php
- src/Form/RestaurantType.php
- src/Form/StoreType.php
- src/MessageHandler/Order/CreateGeofencingChannel.php
- src/MessageHandler/Order/CreateTasks.php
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
- src/Service/SettingsManager.php
- src/Transporter/ImportFromPoint.php

Documentation officielle :
- https://docs.coopcycle.org/en/admin/Incidents/
- https://docs.coopcycle.org/en/app/courier/
