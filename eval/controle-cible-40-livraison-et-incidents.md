# Contrôle ciblé : 40-livraison-et-incidents.md

- Page contrôlée : `docs-ai/40-livraison-et-incidents.md`, version du commit fed6cb108 (2026-12-23).
- Périmètre : A. les points critiques de la vérification précédente, dans leur formulation actuelle ; B. les lignes ajoutées depuis d1d4ffe.
- Méthode : lecture du code (serveur, écrans web, application mobile). Rien n'a été exécuté : ni test, ni écran ouvert.
- Application mobile : `../coopcycle-app` présent, commit 0de4b8859.
- « Livraison de colis » est pris au sens de la page 20 : livraison rattachée à un store. Les livraisons d'un formulaire intégré sans store n'entrent pas dans ce cas (voir la note en fin de rapport).

## A. Points critiques

### A1. Appliquer une différence de prix
- **Affirmation (l. 56)** : en plus ou en moins, pour une livraison de colis dont la commande n'est pas annulée ; pour un repas, le bouton est grisé.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : le bouton est toujours affiché. Il est désactivé sans commande, si la commande est annulée, ou si la livraison n'a pas de store. Le serveur accepte un montant positif ou négatif.
- **« Total jamais négatif »** : la page 40 n'en parle plus, elle renvoie à la page Tarification, qui le dit (l. 74). Le serveur refuse bien si total + différence < 0.
- **Où** : js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:42-56 et 150-163 ; src/Controller/Utils/IncidentTrait.php:43 ; src/Action/Incident/IncidentAction.php:287-340 (refus : 307) ; docs-ai/20-tarification-et-frais.md:74

### A2. Annuler la tâche
- **Affirmation (l. 57 et 61)** : pour un colis, trajet et prix recalculés ; commande annulée si toutes les tâches le sont ; un prix saisi à la main ou un prix provisoire de 0 € ne change pas.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : s'il reste une tâche active, le trajet est recalculé, puis le prix, sauf prix « arbitraire ». Le prix provisoire de 0 € est enregistré comme prix arbitraire, donc gardé. Si toutes les tâches sont annulées, la commande est annulée, sauf si elle était déjà annulée ou refusée.
- **Où** : src/Action/Incident/IncidentAction.php:280-285 ; src/MessageHandler/Task/Command/CancelHandler.php:71-107 ; src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php:53-118 ; src/Entity/Sylius/Order.php:2126-2156 ; src/Pricing/PricingManager.php:236-264

### A3. Corriger l'adresse
- **Affirmation (l. 58 et 61)** : seulement pour « Adresse à vérifier » ; adresse du carnet du store ou adresse géolocalisée ; trajet et prix recalculés pour un colis, sauf prix saisi à la main ou prix provisoire de 0 €.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : le serveur refuse tout autre motif, et l'écran ne montre le bouton que pour ce motif. Le prix est gardé pour un repas, un prix arbitraire ou une livraison sans store.
- **Où** : src/Action/Incident/IncidentAction.php:151-278 ; js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:103-118 ; .../ActionBox/UpdateAddress.tsx:12-32

### A4. Accepter ou refuser une suggestion
- **Affirmation (l. 59)** : l'acceptation applique la modification et force le recalcul du prix ; elle remplace aussi un prix saisi à la main.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : `recalculatePrice` est mis à vrai, et ce chemin ne teste pas si le prix était arbitraire. Précision utile : si le store n'a pas de jeu de règles, le prix saisi à la main est remplacé par 0 €. Pour un repas, le prix ne bouge pas.
- **Où** : src/Action/Incident/IncidentAction.php:396-433 ; src/Api/State/DeliveryCreateOrUpdateProcessor.php:213-218 ; src/Pricing/PricingManager.php:141-151 et 224-227 ; js/app/admin/incidents/[id]/components/OrderDetailsSuggestion.tsx:58-76

### A5. Rembourser depuis l'incident
- **Affirmation (l. 62)** : possible si au moins un paiement a été débité et si la commande n'est pas annulée ; pour un repas, un avoir est aussi possible.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : le bouton exige un paiement qui peut passer à « remboursé », donc « completed » ou « refunded_partially », et une commande non annulée. L'avoir est proposé quand la livraison n'a pas de store et que la commande n'est pas annulée. Les deux actions sont ouvertes au régulateur côté serveur.
- **Où** : src/Controller/Utils/IncidentTrait.php:47-57 ; config/packages/winzou_state_machine.yaml:86-91 ; js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:175-196 ; src/Entity/Sylius/Order.php:470-493 ; src/Entity/Sylius/Payment.php:26-33

### A6. FAQ : corriger une mauvaise adresse
- **Affirmation (l. 98)** : le prix d'un colis est recalculé, sauf s'il a été saisi à la main ou s'il est resté à 0 € provisoire ; celui d'un repas ne change pas.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : même règle qu'en A3.
- **Où** : src/Action/Incident/IncidentAction.php:223-278

## B. Passages ajoutés ou modifiés depuis d1d4ffe

Les lignes 56, 57, 58, 59, 62 et 98 sont aussi modifiées. Elles sont traitées en A1 à A6 et ne sont pas recomptées ici.

### B1. Coursier : tâches affectées seulement (l. 13)
- **Affirmation** : dans l'application, un coursier n'agit que sur ses tâches ; il peut les démarrer, les terminer et y déclarer un incident.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : le serveur exige que la tâche lui soit affectée pour démarrer, terminer et créer un incident.
- **Où** : src/Entity/Task.php:82-107 ; src/Security/IncidentVoter.php:71-80 ; coopcycle-app : src/navigation/task/components/SubmitButton.tsx:92-136

### B2. Coursier : scan d'un colis (l. 13)
- **Affirmation** : en scannant un colis, il peut prendre une livraison libre ou se désaffecter d'une tâche.
- **Verdict** : Incomplète
- **Critique** : non
- **Explication** : se désaffecter retire le coursier de **toute la livraison**, pas seulement de la tâche scannée. La page le précise pour la prise d'une livraison, pas pour la désaffectation.
- **Où** : src/Action/Task/Unassign.php ; src/Entity/Delivery.php:628-637 ; src/Controller/BarcodeController.php:136-165 ; coopcycle-app : src/navigation/courier/barcode/Barcode.tsx:74-86 et 118-146

### B3. Coursier : échec depuis le site web seulement (l. 13)
- **Affirmation** : déclarer un échec se fait depuis le site web seulement.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : la page web a un bouton d'échec. Dans l'application, la fonction existe encore mais elle est marquée obsolète et aucun écran ne l'appelle.
- **Où** : templates/profile/complete_task.html.twig:17 ; src/Controller/ProfileController.php:342-384 ; coopcycle-app : src/redux/Courier/taskActions.ts:516-542

### B4. Store : annuler sa livraison (l. 15)
- **Affirmation** : possible tant qu'aucune tâche n'est affectée.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : le serveur refuse dès qu'une tâche est affectée, et le formulaire masque le bouton dans ce cas.
- **Où** : src/Action/Delivery/Cancel.php:29-33 ; js/app/components/delivery-form/DeliveryForm.tsx:254-277

### B5. Store : actions par l'API seulement (l. 15)
- **Affirmation** : marquer la livraison collectée ou remise, et consulter les incidents, par l'API seulement.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : les routes existent. Je n'ai trouvé aucun bouton ni écran correspondant pour le store, ni sur le site ni dans l'application. L'export des preuves de livraison contient aussi les incidents ; je n'ai trouvé pour lui qu'une route API.
- **Où** : src/Entity/Delivery.php:62-73 ; src/Entity/Task.php:209-215 ; src/Security/IncidentVoter.php:44-58 ; src/Entity/Store.php:83-90 ; src/Action/Delivery/PODExport.php:167-205

### B6. Livreur·euse par défaut (l. 21)
- **Affirmation** : les livraisons du store lui sont affectées dès leur création, sauf les tâches déjà dans une tournée.
- **Verdict** : Exacte
- **Critique** : non
- **Où** : src/Entity/Listener/DeliveryListener.php:78-95 ; translations/messages.fr.yml:1457

### B7. Prendre une livraison libre en scannant (l. 21)
- **Affirmation** : un coursier peut prendre une livraison libre en scannant un colis.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : si la tâche scannée n'est affectée à personne, toutes les tâches de la livraison vont au coursier, sans confirmation.
- **Où** : src/Controller/BarcodeController.php:64-65 et 153-165

### B8. SMS au démarrage (l. 22)
- **Affirmation** : le SMS part au téléphone de l'adresse de la tâche démarrée ; donc le lieu de collecte d'abord, le destinataire à la remise ; rien pour un repas.
- **Verdict** : Exacte
- **Critique** : non
- **Où** : src/MessageHandler/Task/SendSms.php:30-77 ; src/Service/SettingsManager.php:298-318

### B9. Collecte : e-mail et surveillance de l'approche (l. 23)
- **Affirmation** : e-mail aux responsables du store ; si la livraison a une commande, surveillance de l'approche de la remise.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : l'e-mail part pour toute tâche terminée ou en échec, vers les responsables dont le compte est actif.
- **Où** : src/MessageHandler/Task/SendEmail.php:21-57 ; src/MessageHandler/Task/PickOrDrop.php:35-41 ; src/MessageHandler/Order/CreateGeofencingChannel.php:19-30

### B10. Remise d'un repas : commande terminée et paiement débité (l. 25)
- **Affirmation** : la commande passe à « terminée » et le paiement est débité, sauf avec Mercado Pago, où la carte l'est en pratique dès la commande.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : la remise déclenche la fin de commande, puis la capture des paiements en ligne autorisés. Avec Mercado Pago, `capture` vaut vrai dès l'autorisation quand le débit différé est disponible ; sinon l'erreur 2077 provoque un nouvel essai avec `capture` à vrai.
- **Où** : src/MessageHandler/Task/PickOrDrop.php:43-58 ; src/MessageHandler/Order/CapturePayment.php:27-61 ; src/MessageHandler/Order/UpdateState.php:82-89 ; src/Service/MercadopagoManager.php:85-114

### B11. Remise pour un store : nouvel e-mail (l. 25)
- **Affirmation** : les responsables du store reçoivent un nouvel e-mail.
- **Verdict** : Exacte
- **Critique** : non
- **Où** : src/MessageHandler/Task/SendEmail.php:21-57

### B12. Déclarer un incident et valider la tâche (l. 47)
- **Affirmation** : le statut ne change pas, sauf si l'on choisit de valider la tâche ; choix offert au coursier dans l'application et au régulateur dans le tableau de dispatch.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : la validation est un second appel, envoyé après l'incident. Elle peut échouer alors que l'incident est bien créé, par exemple si la collecte n'est pas faite.
- **Où** : src/MessageHandler/Task/Command/IncidentHandler.php:19-31 ; js/app/components/ReportIncidentModalContent.js:188-216 et 236-245 ; coopcycle-app : src/navigation/task/components/SubmitButton.tsx:112-127, src/navigation/task/CompleteTab.tsx:291-307

### B13. Choix de la liste de motifs et liste DB Schenker (l. 48)
- **Affirmation** : liste propre au store ou au restaurant, sinon liste par défaut ; la liste DB Schenker n'apparaît que dans le rapport au transporteur.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : la liste DB Schenker n'est renvoyée que si `transporter` est demandé, et seul l'écran du rapport le demande. Précision : pour une remise avec des retours de contenants Loopeat, un motif s'ajoute à la liste par défaut.
- **Où** : src/Action/Task/FailureReasons.php:24-73 ; js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/TransporterReport.tsx:22-28 ; src/Incident/LoopeatFailureReasonsResolver.php ; coopcycle-app : src/redux/api/slice.ts:475-477

### B14. Contenu de la liste par défaut (l. 49)
- **Affirmation** : les 22 motifs cités.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : les 22 motifs y sont, dans l'ordre. Les libellés sont abrégés. Dans la liste de motifs, les deux derniers s'affichent « Nécessité d'un réexamen de l'adresse » et « Nécessité d'un réexamen du prix ». « Adresse à vérifier » et « Prix à vérifier » sont les libellés des filtres de la liste des incidents et de l'activité.
- **Où** : src/Resources/config/failure_reasons.yml:3-24 ; translations/messages.fr.yml:1504-1527 et 1674-1676 ; js/app/i18n/locales/fr.json:572-574

### B15. Incident automatique « Prix à vérifier » (l. 51)
- **Affirmation** : créé si le store a un jeu de règles mais qu'aucune ne correspond ; sans jeu de règles, 0 € et aucun incident.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : sans jeu de règles, un prix arbitraire de 0 est renvoyé, sans incident. Avec un jeu de règles sans correspondance, un prix de 0 est posé et l'incident est programmé.
- **Où** : src/Pricing/PricingManager.php:141-159 et 236-264 ; src/Pricing/PriceReviewIncidents.php:87-134

### B16. Incident automatique « Adresse à vérifier » (l. 52)
- **Affirmation** : adresse introuvable, ou trouvée à plus de 50 km du point central ; dans ce cas l'adresse est gardée.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : la limite est de 50 000 m autour du réglage `latlng`. Précision : si un filtre de zone ou de code postal est configuré pour l'import, un colis hors zone n'est pas importé du tout, donc sans incident.
- **Où** : src/Transporter/ImportFromPoint.php:244-283 et 328-342 ; src/Command/SyncTransportersCommand.php:110-125 et 679-713

### B17. Incident fermé : plus aucune action possible (l. 53)
- **Affirmation** : sur un incident fermé, plus aucune action n'est possible, mais il peut être rouvert.
- **Verdict** : Fausse
- **Critique** : oui
- **Explication** : seul le bouton « Prendre des mesures » est désactivé. Si l'incident contient une suggestion pas encore traitée, ses boutons « accepter » et « refuser » restent actifs dans le fil de l'incident. Le serveur ne vérifie pas non plus que l'incident est ouvert. Accepter modifie alors la livraison et recalcule le prix. On peut aussi encore commenter et changer la priorité. La réouverture, elle, est bien possible.
- **Correction proposée** : « Sur un incident fermé, le menu d'actions est désactivé, mais une suggestion en attente peut encore être acceptée ou refusée. L'incident peut être rouvert. »
- **Où** : js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:217-229 ; js/app/admin/incidents/ux-react-controllers/Incident/IncidentBody.tsx:18-62 ; js/app/admin/incidents/[id]/components/OrderDetailsSuggestion.tsx:56 et 130-153 ; src/Action/Incident/IncidentAction.php:57-116 ; js/app/admin/incidents/ux-react-controllers/Incident/IncidentHeader.tsx:46-61

### B18. Tâche terminée : actions retirées (l. 54)
- **Affirmation** : si la tâche est « terminée », reprogrammer, annuler et corriger l'adresse ne sont plus proposés.
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : c'est une règle d'écran. Le serveur ne vérifie pas le statut de la tâche.
- **Où** : js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:114-117, 129 et 148

### B19. Tâche annulée : reprogrammation possible (l. 54)
- **Affirmation** : si la tâche est « annulée », on peut encore la reprogrammer.
- **Verdict** : Incomplète
- **Critique** : oui
- **Explication** : la tâche revient bien à « à faire ». Mais le report ne rétablit pas une commande annulée et ne recalcule pas le prix, qui avait pu baisser à l'annulation. La tâche peut donc être refaite alors que la commande reste annulée, ou à l'ancien prix réduit.
- **Correction proposée** : ajouter « mais la commande n'est pas rétablie et le prix n'est pas recalculé : à vérifier à la main ».
- **Où** : js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:129 ; src/Action/Incident/IncidentAction.php:118-149 ; src/MessageHandler/Task/Command/RescheduleHandler.php:24-41

### B20. Prix provisoire de 0 € à corriger à part (l. 61)
- **Affirmation** : ce 0 € se corrige à part.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : un régulateur peut demander le recalcul, saisir un prix ou choisir un autre jeu de règles en modifiant la livraison. Vérifié côté serveur ; l'écran d'édition du prix n'a pas été relu ici, il relève de la page 20.
- **Où** : src/Api/State/DeliveryCreateOrUpdateProcessor.php:213-218 et branches voisines ; src/Entity/Sylius/Order.php:2142-2155

### B21. Écart avec la doc officielle sur le prix (l. 63)
- **Affirmation** : la doc officielle dit qu'un incident ne peut pas encore changer le prix ; le logiciel le permet pour une livraison de colis.
- **Verdict** : Exacte
- **Critique** : oui
- **Explication** : la page officielle, consultée le 2026-12-23, dit bien que les incidents ne changent pas encore le prix.
- **Où** : https://docs.coopcycle.org/en/admin/Incidents/ ; src/Action/Incident/IncidentAction.php:287-340

### B22. FAQ : un incident ferme-t-il la tâche ? (l. 95)
- **Affirmation** : non, sauf si le coursier ou le régulateur choisit de valider la tâche.
- **Verdict** : Exacte
- **Critique** : non
- **Où** : mêmes fichiers qu'en B12

### B23. FAQ : le client reçoit-il un SMS ? (l. 101)
- **Affirmation** : pour un colis, au démarrage de la remise ; au démarrage de la collecte, c'est le lieu de collecte ; pour un repas, non.
- **Verdict** : Exacte
- **Critique** : non
- **Où** : src/MessageHandler/Task/SendSms.php:30-77 ; src/Command/GeofencingCommand.php

### B24. Sources ajoutées
- **Affirmation** : quatre fichiers ajoutés à la liste des sources (ActionBox.tsx, TransporterReport.tsx, ReportIncidentModalContent.js, Order.php).
- **Verdict** : Exacte
- **Critique** : non
- **Explication** : les quatre fichiers existent et portent bien les règles citées.

## Note : livraisons sans store
Une livraison créée par un formulaire intégré qui n'est rattaché à aucun store ne suit pas les règles « livraison de colis » : bouton de différence de prix grisé, prix non recalculé après annulation d'une tâche ou correction d'adresse, avoir proposé. La page n'en parle pas. Non compté comme erreur, car la page 20 définit la livraison de colis par le store (src/Entity/DeliveryForm.php:191-200, src/Controller/Utils/IncidentTrait.php:43, src/Action/Incident/IncidentAction.php:234).

## Décompte

| | Exacte | Incomplète | Fausse | Invérifiable | Total |
|---|---|---|---|---|---|
| A. Points critiques | 6 | 0 | 0 | 0 | 6 |
| B. Passages modifiés | 21 | 2 | 1 | 0 | 24 |
| **Total** | **27** | **2** | **1** | **0** | **30** |

- Affirmations critiques : 12 (A1 à A6, B10, B15, B17, B19, B20, B21), dont 10 exactes, 1 incomplète (B19) et 1 fausse (B17).
- À corriger : B17 et B19 (critiques), B2 (non critique).
