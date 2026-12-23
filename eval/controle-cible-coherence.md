# Contrôle ciblé : cohérence entre les pages de docs-ai

> Date : 2026-12-23. Pages lues dans leur version du commit fed6cb108 (leur en-tête annonce le commit 3b4c78c30).
> Chaque verdict a été revérifié une seconde fois à la source, pages et code.

Périmètre : les 6 pages de `docs-ai/`, comparées entre elles et avec elles-mêmes, puis tranchées dans le code (serveur et écran). Aucun autre fichier de `eval/` ni de `agent/` n'a été ouvert.

## Résumé

11 contradictions, dont 6 touchent à l'argent. Le plus souvent, un passage est juste et l'autre oublie une exception. Deux cas à part : pour la n° 6, aucun des deux libellés n'existe à l'écran ; pour la n° 11, le passage le plus juste reste faux pour certains administrateurs.

| N° | Sujet | Passage à corriger | Passage juste | Argent |
|---|---|---|---|---|
| 1 | Commande terminée dont toutes les tâches sont annulées | 10:80, 40:57 | 10:32 | Oui |
| 2 | Complément par carte d'un titre-restaurant | 20:31 | 30:54 | Oui |
| 3 | Annulation avec Mercado Pago | 10:41 | 10:45 | Oui |
| 4 | Reprise au restaurant, commande avec carte cadeau | 30:90 | 30:135 | Oui |
| 5 | Store sans jeu de règles | 20:7, 01:82, 40:51 | 20:56 | Oui |
| 6 | Libellé du statut d'un paiement | 30:22, 30:37, 30:62, 30:63, 30:100, 10:77 | aucun | Oui, indirectement |
| 7 | Motif « coup de feu » | 10:124, 01:40 | 10:39, 01:36 | Non |
| 8 | Tâche « en échec » | 40:36 | 40:30, 01:50 | Non |
| 9 | Sens de « créneau » | 01:52 | 50:29 | Non |
| 10 | Créneaux fixes des restaurants | 50:7 | 50:80 | Non |
| 11 | Notification à l'approche | 40:101, et 40:24 pour l'administrateur | 40:24 pour le régulateur | Non |

Lecture : `10:80` = page 10, ligne 80.

## Contradictions

### 1. Une commande terminée est-elle annulée quand toutes ses tâches le sont ?

- **Passage A**, `10-commandes-et-annulation.md:80` : « Si toutes les tâches d'une livraison sont annulées, la commande liée est annulée automatiquement, sauf si elle était déjà annulée ou refusée ». `40-livraison-et-incidents.md:57` le dit aussi, sans aucune exception.
- **Passage B**, `10-commandes-et-annulation.md:32` : « Une commande terminée ne peut plus être annulée »
- **Juste : B.** `CancelHandler` demande bien l'annulation pour une commande terminée, car il n'écarte que « annulée » et « refusée ». Mais `CancelOrderHandler` la refuse par une erreur : la transition `cancel` ne part pas de `fulfilled` (src/MessageHandler/Task/Command/CancelHandler.php, src/MessageHandler/Order/Command/CancelOrderHandler.php, config/packages/winzou_state_machine.yaml). À l'écran, le tableau de dispatch n'annule alors aucune des tâches demandées pour cette livraison et affiche « La commande … ne peut pas être annulée » (src/Api/State/CancelTasksProcessor.php, translations/messages.fr.yml:1015).
- **Argent : oui.** Une commande terminée a déjà déclenché le débit, ou reste à facturer. Le code de facturation signale d'ailleurs d'anciennes commandes restées « terminées » avec toutes leurs tâches annulées : il les écarte de la facture (src/Api/State/InvoiceLineItemStateFilter.php), comme le dit `30:65`.

### 2. Titre-restaurant complété par carte : qui encaisse ?

- **Passage A**, `20-tarification-et-frais.md:31` : « pour une commande payée en titres-restaurant, le restaurant encaisse directement et la coopérative lui facture ses frais à part »
- **Passage B**, `30-paiement-et-remboursement.md:54` : « Sinon, ou si le restaurant n'a pas de compte relié, il reste en entier sur le compte de la coopérative, sans transfert automatique »
- **Juste : B.** A n'est vrai que pour la part payée en titre. Le complément par carte Stripe ne va au restaurant que s'il a un compte relié et paie les frais de paiement (src/Service/StripeManager.php, `getStripeOptions` et `configureCreateIntentPayload`).
- **Argent : oui.** Avec A, la coopérative peut oublier de reverser le complément.

### 3. Annulation avec un motif autre que « non présenté » : le client est-il débité ?

- **Passage A**, `10-commandes-et-annulation.md:41` : « il ne reste que les autres motifs, avec lesquels le client n'est pas débité »
- **Passage B**, `10-commandes-et-annulation.md:45` : « Exception : une carte débitée dès la commande avec Mercado Pago reste débitée »
- **Juste : B.** Pour une carte qui accepte le débit différé, le logiciel demande le débit immédiat. Pour une autre, il redemande avec débit immédiat si Mercado Pago refuse le débit différé. L'annulation ne rend ensuite rien (src/Service/MercadopagoManager.php, src/MessageHandler/Order/CapturePayment.php). A est vrai avec Stripe et Paygreen. B est lui-même incomplet : Pawapay débite aussi dès la commande (voir « Écarts avec le code »).
- **Argent : oui**, pour les coopératives sous Mercado Pago (et sous Pawapay).

### 4. Reprise au restaurant quand le « Marchand » est responsable : carte cadeau partielle ou totale ?

- **Passage A**, `30-paiement-et-remboursement.md:90` : « Pour une commande payée en partie par carte cadeau »
- **Passage B**, `30-paiement-et-remboursement.md:135` : « Pour une commande avec carte cadeau, « Marchand » reprend au restaurant une part proportionnelle au remboursement »
- **Juste : B.** La reprise porte sur tout transfert réussi lié à la commande. Ce transfert existe dès qu'il y a un paiement par carte cadeau, même s'il couvre tout (src/Service/GiftCard/OrderTransferReversal.php, src/Service/GiftCard/GiftCardSettlement.php, src/Entity/Sylius/Order.php). La ligne 58 de la même page dit d'ailleurs « en tout ou en partie ».
- **Argent : oui.** Lu seul, A laisse sans règle une commande payée entièrement par carte cadeau.

### 5. Un store sans jeu de règles obtient-il toujours 0 € ?

- **Passage A**, `20-tarification-et-frais.md:7` : « un store **sans jeu de règles** obtient des livraisons à 0 €, **sans aucune alerte** ». Même formule dans `01-glossaire.md:82` et `40-livraison-et-incidents.md:51`.
- **Passage B**, `20-tarification-et-frais.md:56` : « Si aucun jeu de règles n'est configuré (ni pour la livraison, ni pour le store), la livraison est créée à **0 €** »
- **Juste : B.** Le jeu choisi par un régulateur passe avant celui du store. Un prix saisi à la main remplace aussi le calcul (src/Pricing/PricingManager.php, `resolvePricingRuleSet` ; src/Api/State/DeliveryCreateOrUpdateProcessor.php). A reste vrai pour une livraison créée par le store lui-même.
- **Argent : oui**, mais A alerte trop plutôt que pas assez.

### 6. Statut d'un paiement : quel libellé à l'écran ?

- **Passage A**, `01-glossaire.md:6` : « Quand l'écran utilise un libellé différent, il est indiqué entre guillemets. »
- **Passage B**, `30-paiement-et-remboursement.md:100` : « Le statut du paiement **reste « débité »** ». Même mot entre guillemets en `30:37` et `10:77`. De même, « en attente » en `30:22`, `30:62` et `30:63`.
- **Juste : aucun de ces deux libellés n'existe pour un paiement.** L'écran affiche « Terminé » pour un paiement débité et « Nouveau » pour un paiement en attente (translations/messages.fr.yml:335-337, templates/_partials/payment/state.html.twig). La page Commandes suit bien la règle avec « Autorisé » et « Annulé » (`10:65`).
- **Argent : oui, indirectement.** On cherche un statut « débité » dans le tableau « Paiements » et on ne le trouve pas.

### 7. Motif « coup de feu » ou « heure de pointe » ?

- **Passage A**, `10-commandes-et-annulation.md:124` : « l'annuler avec le motif « coup de feu » »
- **Passage B**, `10-commandes-et-annulation.md:39` : « coup de feu (« heure de pointe ») ». `01-glossaire.md:36` dit la même chose.
- **Juste : B pour le site**, dont le bouton est « Heure de pointe » (js/app/i18n/locales/fr.json:286). L'application du restaurant affiche « Je suis en plein rush » (coopcycle-app : src/i18n/locales/fr.json:224). « Coup de feu » n'est affiché nulle part.
- **Aggravant :** `01-glossaire.md:40` met aussi « coup de feu » entre guillemets pour le **mode rush** du restaurant, qui est autre chose.
- **Argent : non.**

### 8. Tâche « échouée » ou « en échec » ?

- **Passage A**, `40-livraison-et-incidents.md:36` : « La tâche passe « en échec » »
- **Passage B**, `40-livraison-et-incidents.md:30` : « à « terminée », « échouée » ou « annulée » ». `01-glossaire.md:50` dit aussi « échouée ».
- **Juste : B pour le tableau de dispatch**, dont la légende affiche « Échouée » (js/app/i18n/locales/fr.json:157, js/app/dashboard/components/TaskList.js:87). Le logiciel n'est pas uniforme : l'application affiche « Échec » (coopcycle-app : src/i18n/locales/fr.json:165, src/navigation/task/components/CompleteButton.tsx), et l'écran d'import écrit « en échec » (js/app/i18n/locales/fr.json:641-642). Le mieux est de garder « échouée » partout et de citer « Échec » pour l'application.
- **Argent : non.**

### 9. « Créneau » : une seule plage, ou un réglage qui en contient plusieurs ?

- **Passage A**, `01-glossaire.md:52` : « fenêtre horaire proposée pour une livraison, par exemple 10h-12h, avec ses règles de délai »
- **Passage B**, `50-dispatch-et-creneaux.md:29` : « Un administrateur crée un créneau. Il définit les jours et les plages horaires (par exemple lundi à vendredi, 10h-12h et 14h-16h) »
- **Juste : B.** Un `TimeSlot` contient plusieurs plages, et les règles de délai valent pour toutes (src/Entity/TimeSlot.php). Dans l'administration, le menu et la fiche du store l'appellent « Tranche horaire », ce qu'aucune page ne dit (translations/messages.fr.yml:400, 1004, 1455). Seul l'aperçu, sur la page du créneau, dit « créneau horaire » (translations/messages.fr.yml:1725).
- **Argent : non.**

### 10. Restaurants à créneaux fixes : la préparation et le trajet comptent-ils ?

- **Passage A**, `50-dispatch-et-creneaux.md:7` : « pour les restaurants, selon les horaires, la préparation et le trajet »
- **Passage B**, `50-dispatch-et-creneaux.md:80` : « La préparation, le délai de dispatch et la limite de commandes ne retirent aucune plage »
- **Juste : B pour les créneaux fixes.** Leur calcul ne passe pas par le filtre qui tient compte de la préparation et du trajet. A n'est vrai qu'en mode « dès que possible » (src/Utils/OrderTimeHelper.php, `getTimeSlotChoices` et `getAsapChoices`).
- **Argent : non.**

### 11. Notification à l'approche du coursier : tout client avec un compte ?

- **Passage A**, `40-livraison-et-incidents.md:101` : « Un client qui a un compte reçoit une notification sur l'application à l'approche du coursier. »
- **Passage B**, `40-livraison-et-incidents.md:24` : « Pas de notification si la commande a été passée par un administrateur ou un régulateur pour le compte du client »
- **Juste : B pour un régulateur, pas toujours pour un administrateur.** Le code n'envoie rien si le compte rattaché à la commande porte le rôle régulateur (src/Command/GeofencingCommand.php). Il lit seulement les rôles inscrits sur le compte, sans tenir compte du fait qu'un administrateur a aussi les droits d'un régulateur (méthode `hasRole` de nucleos/user-bundle 2.3.0, version fixée par composer.lock). Un compte qui n'a que le rôle administrateur reçoit donc la notification. Le commentaire du code montre que ce n'est pas voulu.
- **Argent : non.**

## Écarts avec le code, sans contradiction entre passages

Vus en vérifiant. Ils n'opposent pas deux passages, mais les pages y gagneraient.

- **Avoir créé depuis la page de la commande** (`30:104`) : le code semble charger la commande n° 1 au lieu de la commande affichée. Le lien du menu « Plus » transmet pourtant le bon numéro (templates/order/_partials/navbar.html.twig:74). Mais la fonction appelée lit `query->has('order')`, qui vaut vrai, au lieu de `query->get('order')` (src/Controller/AdminController.php:2356 et 2401). L'avoir serait alors prérempli avec un autre client et un autre restaurant. Lu dans le code, pas essayé. L'écran dit aussi que cette page est « obsolète » et conseille de créer un incident, ce que la documentation ne précise pas (translations/messages.fr.yml:1943). **Argent : oui.**
- **Pawapay (Ghana) débite dès la commande** (`10:7`, `10:45`, `30:6`, `30:40`, `30:126`) : ces passages ne citent que Mercado Pago comme exception. Avec Pawapay, la commande n'est validée qu'une fois l'argent encaissé, et le paiement passe aussitôt à « Terminé » (src/Controller/PawapayController.php). Annuler ne rend rien : il faut rembourser. **Argent : oui.**
- **Restaurer une tâche en échec** (`40:37`) : le serveur l'accepte, mais le tableau de dispatch ne propose « Restaurer » que pour une tâche annulée. Pour une tâche en échec, sa fiche propose de la reprogrammer (js/app/dashboard/components/TaskModalContent.js, js/app/dashboard/components/context-menus/TasksContextMenu.js). Argent : non.

## Points comparés, sans contradiction trouvée

- Droits de chaque rôle : client, restaurateur, store, coursier, régulateur, administrateur.
- Motif « client non présenté » : à emporter seulement, débit, cas d'Edenred et de la carte cadeau.
- Délai de 7 jours avec Stripe ; débit immédiat avec Mercado Pago.
- Frais de plateforme, commission, pourboire, promotions et avoirs.
- Prix provisoire de 0 € et incident « Prix à vérifier » ; quand le prix est recalculé.
- Modification et annulation par un store ; « Livreur·euse par défaut » ; scan de colis.
- Échec et incident ; SMS ; récurrences ; optimisation ; délai de prévenance ; mode rush.

## Limites

- Tout a été lu dans le code, rien n'a été exécuté. Le dossier vendor/ est absent : la méthode `hasRole` a été lue sur GitHub, dans la version fixée par composer.lock.
- Les réponses de Stripe, Mercado Pago, Edenred et Paygreen ne sont pas vérifiées.
- Une exception donnée ailleurs dans le même paragraphe n'a pas été comptée comme contradiction.
