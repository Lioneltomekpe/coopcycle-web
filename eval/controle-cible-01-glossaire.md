# Contrôle ciblé : docs-ai/01-glossaire.md

Vérification indépendante de la version actuelle de la page, le 2026-12-23. Les règles ont été recherchées dans le code, sans se fier aux sources citées.

## A. Points critiques de la vérification précédente

La commande n'a renvoyé aucune ligne : aucun point critique à reprendre pour cette page.

## B. Passages ajoutés ou modifiés depuis d1d4ffe

### Statuts d'une commande

**1. Les huit statuts : panier, nouvelle, acceptée, en préparation, prête, terminée, refusée, annulée.**
- Verdict : Exacte. Critique : non.
- Le workflow déclare exactement ces huit états (cart, new, accepted, started, ready, fulfilled, refused, cancelled).
- config/packages/winzou_state_machine.yaml (graphe `sylius_order`, bloc `states`).

**2. « Terminée » s'affiche « Livrée » dans l'application et le suivi.**
- Verdict : Fausse. Critique : non.
- Application mobile, liste des commandes du client : « Terminée ». Liste du restaurant : « Commandes terminées (n) ». Le « Livrée » de l'application concerne l'état d'une livraison de store, pas une commande.
- Suivi : le texte affiché est « Commande livrée ». Sur le site, il vient de l'événement de remise (`order:dropped`), pas du statut « terminée » : `order:fulfilled` n'est pas dans la liste des événements affichés.
- Le libellé « Livrée » du statut existe bien, mais sur le site : colonne du tableau de bord du restaurant et tableau de facturation.
- ../coopcycle-app/src/navigation/account/AccountOrdersPage.tsx:44-46, ../coopcycle-app/src/i18n/locales/fr.json:216, 337 et 405, ../coopcycle-app/src/navigation/store/Delivery.tsx:75, js/app/order/details/Timeline.js (`allowedEvents`), js/app/foodtech/dashboard/components/Dashboard.js:79, js/app/admin/invoicing/components/OrdersTable/index.tsx:114, js/app/i18n/locales/fr.json:20.

**3. « Terminée » s'affiche « Réalisée » dans les listes et pages de commande du site.**
- Verdict : Incomplète. Critique : non.
- Vrai pour les listes et pages de commande rendues par le serveur. Mais deux autres écrans du site affichent « Livrée » : le tableau de bord du restaurant et la liste des commandes à facturer.
- translations/messages.fr.yml:325, templates/_partials/order/state.html.twig:7, templates/_partials/order/list.html.twig:45, templates/order/_partials/navbar.html.twig:25, js/app/foodtech/dashboard/components/Dashboard.js:79, js/app/admin/invoicing/components/OrdersTable/index.tsx:114.

### Client

**4. Le client commande avec un compte ; en invité seulement si la coopérative active « Autoriser à commander sans créer de compte ».**
- Verdict : Exacte. Critique : non.
- Sans le réglage, la page de commande et la page de paiement exigent une connexion. L'API utilisée par l'application refuse aussi l'invité. Le libellé est le bon.
- src/Controller/OrderController.php:99 et 364, src/Action/Order/Assign.php:54, translations/messages.fr.yml:1252.

**5. Ce réglage n'est pas proposé quand le paiement en espèces est activé pour toute l'installation.**
- Verdict : Exacte. Critique : non.
- La case n'est ajoutée au formulaire que si `CASH_ON_DELIVERY_ENABLED` est faux ; l'écran ne l'affiche que si elle existe. À savoir : seule la case disparaît. Une valeur déjà enregistrée continue de s'appliquer.
- src/Form/SettingsType.php:136, config/services.yaml (`$cashEnabled`), templates/admin/settings.html.twig:204, src/Controller/OrderController.php:99.

**6. Le réglage ne concerne pas la commande intégrée à un autre site ni le formulaire public de livraison : eux n'exigent jamais de compte.**
- Verdict : Exacte. Critique : non.
- Commande intégrée : le contrôle de connexion est sauté, et le mode intégré est conservé d'une page à l'autre. Formulaire public : aucune connexion demandée, le client est retrouvé ou créé d'après son e-mail.
- Nuance : dans la commande intégrée, un e-mail déjà lié à un compte est refusé. Il faut alors se connecter ou donner un autre e-mail.
- src/Controller/OrderController.php:100 et 365, src/Embed/Context.php, src/Routing/EmbedAwareRouter.php:79-82, src/Controller/EmbedController.php (`deliveryStartAction`, `deliverySummaryAction`, `findOrCreateCustomer`), src/Form/Checkout/CheckoutCustomerType.php:49, templates/order/index.html.twig:23-28.

### Mode rush

**7. État d'un restaurant débordé, qui allonge son temps de préparation selon ses règles.**
- Verdict : Exacte. Critique : non.
- Les règles par défaut prévoient 20, 30 ou 45 minutes en mode rush, contre 10, 15 ou 30 sinon. Si le restaurant a ses propres règles, elles remplacent celles-ci : le mode rush n'a d'effet que si elles en tiennent compte.
- config/services.yaml:789-794, src/Utils/PreparationTimeCalculator.php (`calculate`, `getConfig`), js/app/foodtech/dashboard/components/Dashboard.js:121.

**8. Il s'arrête tout seul chaque nuit.**
- Verdict : Exacte. Critique : non.
- Une tâche planifiée à minuit remet tous les restaurants à l'état normal. Elle suppose que le planificateur tourne ; le conteneur `php_worker` de ce dépôt ne lit que la file `async`, donc cela n'a pas pu être confirmé pour une installation donnée.
- src/Scheduler/BaseProvider.php:31, src/MessageHandler/ResetRushModeHandler.php, docker/php_worker/Dockerfile:4.

### Créneau

**9. Fenêtre horaire avec règles de délai, réglée par un administrateur, pour les stores et les formulaires publics.**
- Verdict : Exacte. Critique : non.
- L'écran de réglage est sous /admin/settings, réservé à ROLE_ADMIN. Le délai de prévenance et l'heure limite du jour même sont appliqués au calcul des choix. Un formulaire public utilise son créneau ou celui de son store.
- src/Controller/AdminController.php:2586 et 2646, config/packages/security.yaml:396, src/Form/Type/TimeSlotChoiceLoader.php, src/Entity/Store.php:465 et 573, src/Entity/DeliveryForm.php:311.

**10. Pour un repas, le mot désigne des plages calculées à partir des horaires du restaurant.**
- Verdict : Exacte. Critique : non.
- Les deux modes (« dès que possible » et créneaux fixes) partent des horaires d'ouverture. Le premier filtre ensuite selon la préparation, le trajet et le délai. La page « Dispatch et créneaux » existe et traite le sujet.
- src/Utils/OrderTimeHelper.php (`getAsapChoices`, `getTimeSlotChoices`, `getShippingTimeRanges`), src/Entity/TimeSlot.php:242.

### Motif d'échec

**11. Raison choisie en signalant un incident, et non demandée quand on déclare une tâche en échec.**
- Verdict : Exacte. Critique : non.
- Site : les deux formulaires d'échec (coursier et dispatch) ne demandent qu'un commentaire ; le motif est dans la fenêtre de signalement, où il est facultatif. Application : seul le signalement d'incident est proposé, avec motif obligatoire. L'API d'échec accepte encore un motif, mais ce champ est déclaré obsolète.
- src/Form/TaskCompleteType.php, js/app/dashboard/components/TaskCompleteForm.js, js/app/components/ReportIncidentModalContent.js:224, ../coopcycle-app/src/navigation/task/CompleteTab.tsx:229-263, ../coopcycle-app/src/navigation/task/components/SubmitButton.tsx (`isButtonDisabled`), src/Action/Task/Failed.php.

**12. La liste par défaut peut être remplacée par une liste propre à un store ou à un restaurant.**
- Verdict : Exacte. Critique : non.
- Si une liste est associée, elle est renvoyée seule, à la place de la liste par défaut.
- src/Action/Task/FailureReasons.php (`getFailureReasons`), src/Form/StoreType.php:72, src/Form/RestaurantType.php:118.

**13. Le logiciel pose lui-même deux motifs : « Adresse à vérifier » et « Prix à vérifier ».**
- Verdict : Exacte. Critique : non.
- Ce sont les deux seuls codes posés par le logiciel, et ces libellés sont ceux des filtres d'incidents et du journal d'activité. Dans la liste de choix, les mêmes motifs s'appellent « Nécessité d'un réexamen de l'adresse » et « Nécessité d'un réexamen du prix ».
- src/Transporter/ImportFromPoint.php:229, src/Pricing/PriceReviewIncidents.php:123, js/app/i18n/locales/fr.json:572 et 574, translations/messages.fr.yml:1525, 1527, 1674 et 1676.

### Incident

**14. Ouvert jusqu'à ce qu'un régulateur le traite et le ferme ; un incident fermé peut être rouvert.**
- Verdict : Exacte. Critique : non.
- Un incident naît ouvert. L'écran de gestion, réservé aux régulateurs, a un bouton pour fermer puis rouvrir. Certaines actions (reprogrammer, corriger l'adresse) peuvent aussi le fermer.
- src/Entity/Incident/Incident.php:89, js/app/admin/incidents/ux-react-controllers/Incident/IncidentHeader.tsx:46-60, config/packages/security.yaml:397, src/Action/Incident/IncidentAction.php (`reschedule`, `updateAddress`).

**15. Le logiciel en crée lui-même dans deux cas : aucune règle de prix ne correspond, ou l'adresse reçue d'un transporteur est introuvable ou trop éloignée.**
- Verdict : Exacte. Critique : non.
- Aucun autre endroit du serveur ne crée d'incident de lui-même. « Trop éloignée » veut dire à plus de 50 km de la position réglée pour l'instance.
- src/Pricing/PricingManager.php:263, src/Pricing/PriceReviewIncidents.php:121, src/Transporter/ImportFromPoint.php (`addressFromNAD`, `isInRange`), src/Command/SyncTransportersCommand.php:125 et 577.

### Jeu de règles de prix

**16. Il sert aux livraisons des stores, aux formulaires publics et aux contrats de restaurants à montant variable.**
- Verdict : Exacte. Critique : oui.
- Les trois usages se retrouvent dans le calcul des prix.
- src/Pricing/PricingManager.php (`resolvePricingRuleSet`), src/Controller/EmbedController.php:183-190, src/Sylius/OrderProcessing/OrderFeeProcessor.php:73 et 96.

**17. Un store sans jeu de règles obtient des livraisons à 0 €.**
- Verdict : Exacte. Critique : oui.
- Le prix est fixé à 0, sauf si un régulateur choisit un autre jeu de règles ou saisit un prix à la main.
- src/Pricing/PricingManager.php:138-151, src/Api/State/DeliveryCreateOrUpdateProcessor.php (`$onCreatePricingStrategy`).

**18. … « sans aucune alerte ».**
- Verdict : Fausse. Critique : oui.
- Aucun incident n'est créé, mais trois écrans du site préviennent :
  - le formulaire de livraison affiche un bandeau rouge « Le prix n'a pas pu être calculé. Vous pouvez créer la livraison… », pour le régulateur comme pour le store ;
  - la fiche du store affiche « Sans tarification, le prix de livraison ne peut pas être calculé… » ;
  - la liste des stores affiche « La tarification n'est pas configurée » (administrateur).
- Formulation juste : « sans créer d'incident ». Les livraisons créées sans passer par ce formulaire (API, import, récurrence) n'affichent rien.
- src/Api/State/CalculateRetailPriceProcessor.php (`noPricingRuleSet`), js/app/components/delivery-form/components/order/OrderOnCheckout.tsx:54-60, js/app/i18n/locales/fr.json:683-684, templates/store/form/_partials/settings.html.twig:10, templates/store/list.html.twig:22, translations/messages.fr.yml:390-393.

**19. … « et ce 0 € n'est jamais recalculé tout seul ».**
- Verdict : Exacte. Critique : oui.
- Ce 0 € est enregistré comme un prix fixé à la main. L'annulation d'une tâche, la correction d'adresse et la modification par le store le conservent donc, même si un jeu de règles est ajouté ensuite. Il ne change que si un régulateur agit : appliquer le nouveau prix, saisir un prix, choisir un autre jeu de règles ou accepter une suggestion d'incident.
- src/Entity/Sylius/Order.php:2126-2156, src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php (`recalculatePriceIfNeeded`), src/Action/Incident/IncidentAction.php:223 et 418, src/Api/State/DeliveryCreateOrUpdateProcessor.php:161-218.

### Remboursement

**20. Restitution d'un paiement déjà débité, faite depuis un incident.**
- Verdict : Exacte. Critique : oui.
- Seul un paiement encaissé peut être remboursé. Sur le site, l'action n'existe que dans l'incident ; le bouton « Rembourser » de la page de commande ne fait qu'afficher « Pour rembourser, créez d'abord un incident ». L'action est masquée si la commande est annulée. L'application n'en propose pas.
- config/packages/winzou_state_machine.yaml (transitions `refund`, `refund_partially`), src/Controller/Utils/IncidentTrait.php:47-57, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx:195, templates/order/_partials/payments.html.twig:30-36, translations/messages.fr.yml:1942.

**21. « … de tout ou partie d'un paiement ».**
- Verdict : Incomplète. Critique : oui.
- Vrai pour un paiement Stripe. Mais tous les moyens de paiement ne le permettent pas :
  - Edenred et Paygreen : pas de remboursement partiel, et le bouton du paiement est désactivé. Le bouton « Rembourser la totalité » est lui aussi désactivé dès qu'un paiement a un montant, car l'écran additionne les montants payés au lieu des montants remboursés. À la lecture du code, aucun remboursement n'est donc possible depuis l'écran pour ces paiements ;
  - Mercado Pago : le remboursement n'est pas développé, le serveur renvoie une erreur.
- Constat fait par lecture du code, non testé dans l'application.
- src/Serializer/PaymentNormalizer.php:46-60, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx (`PaymentForm`, `isFullRefundAvailable`), src/Payment/Gateway/MercadoPago.php:31.

**22. Avec une « partie responsable » : « Marchand » ou « Plateforme ».**
- Verdict : Exacte. Critique : oui.
- Les deux choix et leurs libellés sont exacts ; « Marchand » est coché par défaut.
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx, js/app/i18n/locales/fr.json:1457-1460, src/Entity/Refund.php.

### Section Sources

**23. Les sept fichiers ajoutés à la liste des sources existent.**
- Verdict : Exacte. Critique : non.
- Présence vérifiée pour chacun.

## Décompte

23 affirmations vérifiées.

| Verdict | Total | Dont critiques |
|---|---|---|
| Exacte | 19 | 5 |
| Incomplète | 2 | 1 |
| Fausse | 2 | 1 |
| Invérifiable | 0 | 0 |
| Total | 23 | 7 |

À corriger : 2 et 18 (fausses), 3 et 21 (incomplètes). Critiques : 18 et 21.

L'application mobile (../coopcycle-app) était présente et a été consultée. Contrôle fait par lecture du code, sans lancer le site ni l'application.
