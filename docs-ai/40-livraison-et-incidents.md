# Livraison et incidents

> Basé sur le commit f54da230c du 2026-12-17.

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
5. **Approche.** Quand le coursier arrive à moins de **300 m** de la remise, le client de la commande reçoit une notification sur son téléphone, s'il a un compte. Pas de notification si la commande a été passée par un administrateur ou un régulateur pour le compte du client (src/Entity/Task.php, src/Command/GeofencingCommand.php).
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

> **Non vérifié :** déclarer un échec avec un motif enregistre un signalement dans l'historique de la tâche, mais le code lu ne crée pas de fiche incident à traiter. Seule la déclaration explicite d'un incident en crée une (src/MessageHandler/Task/Command/MarkAsFailedHandler.php, src/Action/Incident/CreateIncident.php). À confirmer dans l'application coursier.

**Incidents**
- Un incident est rattaché à une tâche. Il a un titre (par défaut le libellé du motif), une priorité (haute, moyenne, basse) et un statut : ouvert ou fermé (src/Entity/Incident/Incident.php, src/Action/Incident/CreateIncident.php).
- Déclarer un incident ne change pas le statut de la tâche (src/MessageHandler/Task/Command/IncidentHandler.php).
- Le logiciel crée lui-même un incident « prix à revoir » quand le prix d'une livraison de colis n'a pas pu être calculé (src/Pricing/PriceReviewIncidents.php).
- Actions possibles sur un incident, pour un régulateur (src/Action/Incident/IncidentAction.php) :
  - **reprogrammer** la tâche à de nouveaux horaires. La tâche est désaffectée et revient à « à faire ». L'incident peut être fermé dans le même geste ;
  - **appliquer une différence de prix** à la commande, en plus ou en moins. Le total ne peut pas devenir négatif ;
  - **annuler la tâche**, avec recalcul du trajet et du prix pour une livraison de colis. Si c'était la dernière tâche active, la commande est annulée ;
  - **corriger l'adresse**, uniquement pour un incident « adresse à vérifier ». On choisit une adresse du carnet du store ou une adresse géolocalisée. Le prix est recalculé, sauf prix saisi à la main ou commande de repas ;
  - **accepter ou refuser une suggestion** de modification de la livraison jointe à l'incident. L'acceptation applique la modification et recalcule le prix ;
  - **envoyer un rapport au transporteur**, pour les stores reliés à DB Schenker uniquement.
- Depuis l'incident, un régulateur peut aussi rembourser, si au moins un paiement de la commande a été débité (src/Controller/Utils/IncidentTrait.php). Voir la page Paiement et remboursement.

**Annulation d'une livraison par le store**
- Impossible dès qu'une tâche est affectée à un coursier (src/Action/Delivery/Cancel.php).

## Ce qui dépend de votre coopérative

| Réglage | Où | Source |
|---|---|---|
| Listes de motifs d'échec personnalisées, par store ou restaurant | Fiche store ou restaurant | src/Form/StoreType.php, src/Form/RestaurantType.php |
| Envoi de SMS (activation et prestataire) | Réglages | src/Service/SettingsManager.php |
| Liaison à un transporteur (DB Schenker) | Fiche store | src/Action/Incident/IncidentAction.php |

> **Non vérifié :** la prise de photos, la signature et le scan de colis se font dans l'application mobile des coursiers (autre dépôt). Ce dépôt ne fait que les recevoir (src/Entity/TaskImage.php).

## Questions fréquentes

**Le coursier ne peut pas valider la remise, pourquoi ?**
La collecte n'est pas encore terminée ou en échec, ou la tâche n'est pas affectée à ce coursier.

**Le client était absent, que se passe-t-il ?**
Le coursier déclare l'échec avec le motif « client absent ». Pour un repas, la commande n'est pas terminée et le client n'est pas débité. Le régulateur décide ensuite : reprogrammer, ou annuler la commande.

**Un incident ferme-t-il la tâche ?**
Non. La tâche garde son statut. Le régulateur choisit l'action à mener.

**Comment corriger une mauvaise adresse ?**
Avec un incident « adresse à vérifier », le régulateur peut remplacer l'adresse. Le prix de la livraison de colis est recalculé.

**Le client reçoit-il un SMS ?**
Pour une livraison de colis, oui au démarrage de la tâche, si les SMS sont activés et le téléphone connu. Pour un repas, non. Un client qui a un compte reçoit une notification sur l'application à l'approche du coursier.

**Un store peut-il annuler une livraison en cours ?**
Non, plus dès qu'un coursier est affecté. Il doit contacter la coopérative.

## Sources
- config/packages/workflow.yaml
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
- src/Resources/config/failure_reasons.yml
- src/Security/IncidentVoter.php
- src/Service/SettingsManager.php
