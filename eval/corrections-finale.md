# Corrections de la vérification finale : arbitrage

Entrée : `eval/verification-finale.md` (335 affirmations : 259 exactes, 70 incomplètes, 4 fausses, 2 invérifiables ; 13 incohérences).
Arbitrage dans le code de CoopCycle au commit ca68c82 (17/12/2026), par lecture seulement : rien n'a été exécuté.

## Résultat de l'arbitrage

- Les 4 affirmations « Fausse » sont confirmées.
- Les 32 « Incomplète » critiques sont confirmées, avec une précision à apporter sur les frais de paiement (cause D).
- Ces 36 alertes critiques viennent de 14 causes : 8 causes communes (A à H, 30 alertes) et 6 points isolés (I1 à I6).
- Les 38 « Incomplète » non critiques n'ont pas toutes été relues dans le code. Elles sont à vérifier avant d'être appliquées (partie 3).

## 1. Règles pour appliquer les corrections

1. **Corriger la cause partout.** Pour chaque cause, chercher toutes les phrases concernées dans les 6 pages (résumé, tableau des rôles, règles, réglages, FAQ, glossaire), pas seulement les lignes citées.
2. **Restreindre avant d'ajouter.** Si la phrase devient vraie en précisant son périmètre (« pour un colis », « à l'écran », « avec Stripe »), le faire. N'ajouter une exception que si elle change la réponse du lecteur.
3. **Écrire la règle détaillée une seule fois**, dans la page du domaine. Ailleurs, une phrase courte et un renvoi.
4. **Décrire ce que l'utilisateur peut faire à l'écran.** Ce qui n'existe que par l'API est à signaler comme tel, ou à omettre.

## 2. Corrections critiques

### A. Le prix provisoire de 0 € n'est jamais recalculé tout seul (7 alertes, pages 20 et 40)
Le logiciel enregistre ce 0 € comme un prix saisi à la main. Il reste donc à 0 € quand le store modifie la livraison, quand une tâche est annulée ou quand une adresse est corrigée, même si un jeu de règles a été ajouté entre-temps.
Pour le corriger, un régulateur doit demander le recalcul, choisir un autre jeu de règles, saisir un prix ou appliquer une différence de prix.
La règle détaillée va dans la page 20. La FAQ « chaque modification du store relance le calcul » est fausse : à réécrire.
Sources : src/Pricing/PricingManager.php (processDeliveryOrder) ; src/Entity/Sylius/Order.php (getDeliveryPrice) ; src/Api/State/DeliveryCreateOrUpdateProcessor.php ; src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php ; src/Action/Incident/IncidentAction.php (recalculatePrice).

### B. L'écran de remboursement est plus limité que le serveur (7 alertes, pages 30 et 40)
À réécrire comme une seule règle, page 30, « Rembourser » :
- On rembourse **depuis un incident uniquement**. Sur la page de la commande, le bouton affiche seulement une info-bulle demandant de créer un incident.
- Le bouton n'apparaît pas si la commande est annulée, même quand le client a été débité (client non présenté).
- On choisit un paiement, puis un montant. Le bouton « tout rembourser » est toujours grisé.
- **Edenred et tout paiement passé par Paygreen (carte, Conecs, Swile, Restoflash) : aucun remboursement possible à l'écran.** Il faut passer par le prestataire.
- Partie responsable : l'écran présélectionne **« Marchand »**, pas « plateforme ». Pour une commande avec carte cadeau, laisser ce choix reprend de l'argent au restaurant.
- L'écran n'a pas de champ commentaire.
- Un paiement en espèces ne peut pas être remboursé par le logiciel : la demande part vers le prestataire de cartes.
Supprimer « argent réel d'abord, puis carte cadeau » : cela ne vaut que pour le remboursement total, inaccessible à l'écran.
Sources : js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx ; js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx ; src/Serializer/PaymentNormalizer.php ; templates/order/_partials/payments.html.twig ; src/Payment/Gateway.php.

### C. Client non présenté, à emporter (4 alertes, pages 10 et 30)
- Sont débités : la carte, Conecs, Swile et Restoflash. La carte cadeau n'est pas recréditée. Seule la part Edenred est annulée.
- Sur le tableau de bord du site, le motif « client non présenté » n'est proposé que si la commande est « acceptée ». Il disparaît dès « en préparation » ou « prête ». L'application du restaurant le propose encore.
- FAQ page 30 « Quand le client est-il débité ? » : ajouter ce cas, au moment de l'annulation.
Sources : src/MessageHandler/Order/CapturePayment.php ; js/app/foodtech/dashboard/components/ModalContent.js ; coopcycle-app : src/navigation/restaurant/OrderCancel.tsx.

### D. Ce que reçoit le restaurant (3 alertes et incohérences 2 et 3, pages 20 et 30)
- Les frais de paiement en ligne réduisent aussi la part du restaurant, si le contrat dit qu'il les paie (choix par défaut).
- **Précision de l'arbitrage :** avec Paygreen, le code traite les frais bancaires comme toujours payés par la coopérative. Ne pas écrire que les frais réduisent la part du restaurant dans tous les cas.
- Le contrat ne change le circuit de l'argent que pour Stripe. Mercado Pago : compte relié du restaurant, commission prélevée au passage. Paygreen : boutique du restaurant, commission prélevée seulement si tout est payé par carte.
- Titres-restaurant : le restaurant encaisse, la coopérative facture ses frais à part. Le complément par carte n'est pas partagé non plus.
- Colonne « Revenu net » de l'export : elle retire les frais de paiement même quand c'est la coopérative qui les paie (sauf Paygreen). Elle peut donc être inférieure à la somme due.
Sources : src/Entity/Sylius/OrderView.php (getRevenue) ; src/Service/StripeManager.php ; src/Service/MercadopagoManager.php ; src/Service/PaygreenManager.php ; src/Sylius/Payment/MealVoucherPaymentMethods.php.

### E. Promotion à la charge de la coopérative (3 alertes, page 20)
La coopérative ne la supporte que jusqu'au montant de ses frais de plateforme, qui ne descendent pas sous 0. Au-delà, le surplus réduit la part du restaurant. Vaut aussi pour un avoir.
Source : src/Sylius/OrderProcessing/OrderFeeProcessor.php.

### F. Appliquer une différence de prix (2 alertes, pages 20 et 40)
À l'écran, seulement pour une livraison de colis dont la commande n'est pas annulée. Pour un repas : avoir ou remboursement.
Source : js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx.

### G. Fonctionnement des jeux de règles (2 alertes, page 20)
- Mode « première règle » : une règle au plus pour la livraison entière, et une au plus **pour chaque point**. Les résultats s'additionnent.
- Conditions : le total de la commande ne sert que pour les repas (0 pour un colis) ; le créneau, seulement pour une règle « par point » ; la distance, seulement pour une règle « livraison entière ».
Sources : src/Pricing/PriceCalculationVisitor.php ; src/ExpressionLanguage/ (DeliveryExpressionLanguageVisitor.php, TaskExpressionLanguageVisitor.php) ; js/app/delivery/pricing/components/RulePickerLine/RulePickerTypeSelect.js.

### H. Récurrences (2 alertes, pages 20 et 50)
- Une récurrence peut avoir son propre prix fixe ou son propre jeu de règles, utilisé à la place de celui du store.
- L'écran signale seulement les récurrences dont aucune règle ne correspond, pas celles d'un store sans jeu de règles, créées à 0 €.
Sources : src/Service/DeliveryOrderManager.php (createOrderFromRecurrenceRule) ; src/Controller/Utils/StoreTrait.php.

### I. Points isolés
- **I1, page 10, restauration d'une commande annulée.** La part carte cadeau (déjà recréditée) et la part Edenred (déjà annulée) ne seront pas débitées à la fin, alors qu'elles s'affichent « autorisé ». Sources : src/MessageHandler/Order/UpdateState.php ; src/Service/GiftCard/GiftCardManager.php (capture).
- **I2, page 30, espèces.** Pour une livraison de store, le paiement en espèces reste « en attente » : il n'est pas marqué comme payé. Source : src/MessageHandler/Task/PickOrDrop.php.
- **I3, page 30, commande multi-restaurants avec Stripe.** Chaque restaurant reçoit aussi sa part par transfert automatique. Un restaurant sans compte relié est ignoré sans alerte. Source : src/Service/StripeManager.php (createTransfersForHub).
- **I4, page 30, facturation.** Seules les commandes « terminées » sont facturées. L'export Odoo laisse aussi de côté celles où il ne reste rien à facturer. Sources : src/Api/State/InvoiceLineItemStateFilter.php ; src/Api/State/InvoiceLineItemsProvider.php.
- **I5, page 30, remboursement d'une carte cadeau.** Elle n'est recréditée qu'une fois par paiement : un deuxième remboursement partiel ne la recrédite pas. Source : src/Service/GiftCard/GiftCardManager.php (release).
- **I6, page 40, suggestion acceptée.** Le recalcul du prix est forcé : il remplace aussi un prix saisi à la main. Source : src/Action/Incident/IncidentAction.php (acceptSuggestion).

## 3. Les 38 « Incomplète » non critiques et les 13 incohérences

- Reprendre chaque ligne « Incomplète / non » de `eval/verification-finale.md`. La vérifier dans la source citée, puis corriger la phrase selon les règles de la partie 1. La plupart se règlent en quelques mots.
- Libellé de l'incident de prix : écrire partout « Prix à vérifier », le texte affiché.
- Traiter les 13 incohérences. Pour chacune, la colonne « Ce qui est vrai » s'applique une fois vérifiée.
- **Deux lignes à traiter autrement :** page 40, « Coursier : démarrer, terminer… », et page 50, « Un coursier n'agit que sur ses tâches ». Écrire simplement « Dans l'application, un coursier n'agit que sur les tâches qui lui sont affectées. » Ne rien ajouter d'autre.

## 4. Les 2 « Invérifiable »

- Page 30, durée de la réservation avec un autre prestataire que Stripe : garder, la phrase dit déjà que cela dépend du prestataire ou de la banque.
- Page 40, « remplacer l'échec par un incident est voulu » : garder. L'enquête du 22/12 cite la source (issue coopcycle-app 1694, PR 1898).
