# Corrections issues du contrôle ciblé

Arbitrage du 23/12/2026, sur les 7 rapports `eval/controle-cible-*.md`. Chaque alerte a été comparée au code, serveur et écran.

## Règles pour l'agent qui corrige

- Applique les textes ci-dessous tels quels. N'ajoute aucune autre règle, exception ou explication.
- « A → B » veut dire : remplace A par B. Le reste de la phrase et les sources ne changent pas, sauf si une source est indiquée.
- Les numéros de ligne sont ceux du commit `8b989bf`. Fie-toi au texte cité si une ligne a bougé.
- Avant d'appliquer un texte, vérifie-le dans le code. S'il te paraît faux, ne l'applique pas et dis-le dans le journal.
- Ajoute à la section « Sources » de la page les nouveaux fichiers cités, et rien d'autre.

## 1. Affirmations fausses critiques (2)

### C1. Un store sans jeu de règles : « sans aucune alerte »
Aucun incident n'est créé, mais des messages s'affichent à l'écran.

- **01, l. 82** : « Un store sans jeu de règles obtient des livraisons à 0 €, sans aucune alerte, et ce 0 € n'est jamais recalculé tout seul » → « Pour un store sans jeu de règles, une livraison est créée à 0 € sans incident, sauf si un régulateur choisit un jeu de règles ou saisit un prix. Ce 0 € n'est jamais recalculé tout seul »
- **20, l. 7** : « Attention : un store **sans jeu de règles** obtient des livraisons à 0 €, **sans aucune alerte**. » → « Attention : pour un store **sans jeu de règles**, une livraison est créée à 0 € **sans incident**, sauf si un régulateur choisit un jeu de règles ou saisit un prix. »
- **20, l. 56** : « Elle peut donc être facturée 0 € sans que personne ne soit alerté : vérifiez que chaque store a un jeu de règles » → « Le formulaire de livraison affiche « Le prix n'a pas pu être calculé », et la fiche du store signale qu'il n'a pas de tarification. Une livraison créée sans ce formulaire (API, import, récurrence) n'affiche rien et peut être facturée 0 € : vérifiez que chaque store a un jeu de règles »
  Sources à ajouter : js/app/components/delivery-form/components/order/OrderOnCheckout.tsx, templates/store/form/_partials/settings.html.twig
- **20, l. 113** : « rien ne vous alerte » → « aucun incident n'est créé »

### C2. Un incident fermé : « plus aucune action n'est possible »
- **40, l. 53** : « Sur un incident fermé, plus aucune action n'est possible, mais il peut être rouvert » → « Sur un incident fermé, le menu « Prendre des mesures » est désactivé. Une suggestion en attente peut quand même encore être appliquée ou refusée, et l'appliquer recalcule le prix. L'incident peut être rouvert. Par l'API seulement, un coursier peut aussi fermer un incident de ses tâches ou qu'il a déclaré »
  Sources à ajouter : js/app/admin/incidents/[id]/components/OrderDetailsSuggestion.tsx, src/Security/IncidentVoter.php

## 2. Affirmations incomplètes qui touchent à l'argent

- **A1. Commande terminée dont on annule toutes les tâches**
  - **10, l. 80** : « sauf si elle était déjà annulée ou refusée » → « sauf si elle était déjà annulée ou refusée. Si la commande est terminée, le logiciel refuse l'annulation de ces tâches » ; source à ajouter : src/Api/State/CancelTasksProcessor.php
  - **40, l. 57** : « la commande l'est aussi » → « la commande l'est aussi. Si elle est déjà terminée, l'annulation est refusée »
- **A2. Complément d'un titre-restaurant**, **20, l. 31** : « Exception : pour une commande payée en titres-restaurant, le restaurant encaisse directement et la coopérative lui facture ses frais à part » → « Exception : la part payée en titre-restaurant est encaissée directement par le restaurant, et la coopérative lui facture ses frais à part. Pour le complément par carte, voir la page Paiement et remboursement »
- **A3. Autres motifs d'annulation**, **10, l. 41** : « avec lesquels le client n'est pas débité » → « avec lesquels aucun débit n'est lancé »
- **A4. Reprise au restaurant**, **30, l. 90** : « payée en partie par carte cadeau » → « payée en tout ou en partie par carte cadeau »
- **A5. Pawapay (Ghana) débite aussi dès la commande** ; source à ajouter sur les pages 01, 10, 30 et 40 : src/Controller/PawapayController.php
  - **30, l. 6** : « avec Mercado Pago, toutes les cartes sont en pratique débitées dès la commande » → « avec Mercado Pago et Pawapay (Ghana), le client est en pratique débité dès la commande »
  - **30, l. 40** : « sauf carte déjà débitée avec Mercado Pago » → « sauf si le client a déjà été débité à la commande (Mercado Pago, Pawapay) »
  - **30, l. 126** : « Avec Mercado Pago, toutes les cartes sont en pratique débitées dès la commande » → « Avec Mercado Pago et Pawapay, il est en pratique débité dès la commande »
  - **10, l. 7** : « (avec Mercado Pago, c'est en pratique le cas de toutes les cartes) » → « (c'est en pratique toujours le cas avec Mercado Pago et Pawapay) »
  - **10, l. 45** : « Exception : une carte débitée dès la commande avec Mercado Pago reste débitée » → « Exception : un client débité dès la commande (Mercado Pago, Pawapay) reste débité »
  - **01, l. 88 ; 10, l. 27, 106 et 112 ; 30, l. 22 ; 40, l. 6, 25, 37 et 92** (une fois par ligne) : « avec Mercado Pago » → « avec Mercado Pago ou Pawapay »
  - **30, l. 132** : « ni avec Paygreen ou Mercado Pago » → « ni avec Paygreen, Mercado Pago ou Pawapay »
  - **30, liste « Ce qui ne se rembourse pas », après Mercado Pago** : ajouter « - **Pawapay** : la demande ne peut pas aboutir, le logiciel l'envoie à un autre prestataire (src/Payment/Gateway.php). »
- **A6. Avoir créé depuis la page de la commande**, **30, l. 104** : ajouter à la fin, avant les sources : « Vérifiez le client et le restaurant avant de valider : d'après le code, le formulaire est prérempli avec ceux d'une autre commande. L'écran conseille de passer plutôt par un incident »
- **A7. Tâche annulée puis reprogrammée**, **40, l. 54** : « on peut encore la reprogrammer » → « on peut encore la reprogrammer, mais une commande annulée n'est pas rétablie et le prix n'est pas recalculé »
- **A8. Récurrence**, **50, l. 57** : « Sinon, attention au prix : si aucune règle ne correspond, la commande est créée à 0 € avec un incident « Prix à vérifier » ; si le store n'a pas de jeu de règles, elle est créée à 0 € **sans incident**. » → « Attention au prix, sauf s'il est fixe : si aucune règle du jeu utilisé ne correspond, la commande est créée à 0 € avec un incident « Prix à vérifier » ; s'il n'y a aucun jeu de règles, elle est créée à 0 € **sans incident**. »
- **A9. Plus de créneau au moment de payer**, **50, l. 84** : « le paiement échoue et la commande n'est pas passée. Une commande gratuite passe quand même. » → « le paiement échoue et la commande n'est pas passée. Avec Stripe sur le site, la somme peut alors rester réservée sur la carte : le logiciel ne la libère pas. À cette dernière étape, une commande gratuite passe quand même. » ; source à ajouter : src/Controller/StripeController.php
- **A10. Remboursement : ce que disent les écrans**
  - **30, l. 74** : « **On rembourse depuis un incident ouvert, et de nulle part ailleurs.** » → « **À l'écran, on rembourse depuis un incident ouvert, et de nulle part ailleurs.** »
  - **30, l. 78** : « **Ce qui ne se rembourse pas dans le logiciel** » → « **Ce qui ne se rembourse pas depuis les écrans du logiciel** »
  - **30, l. 132** : « Ce n'est pas possible dans le logiciel » → « Ce n'est pas possible à l'écran »
- **A11. Glossaire, Remboursement**, **01, l. 90** : « faite depuis un incident, » → « faite depuis un incident si le moyen de paiement le permet, »
- **A12. Prix saisi par un régulateur**, **20, l. 65** : ajouter après « Sinon l'ancien prix est gardé » : « . Saisir un prix efface le jeu de règles choisi pour cette livraison »

## 3. Affirmations fausses, hors argent

- **F1. Horaires du restaurateur**
  - **50, l. 17** : « Régler ses horaires, et choisir « dès que possible » ou créneaux fixes. Régler le délai de commande et la précommande : toujours pour l'emporter, et pour la livraison seulement si l'administrateur l'y autorise » → « Régler ses horaires, le choix « dès que possible » ou créneaux fixes, le délai de commande et la précommande : toujours pour l'emporter, et pour la livraison seulement si l'administrateur l'y autorise » ; source à ajouter : templates/form/restaurant.html.twig
  - **50, l. 93** : « Administrateur ou restaurateur » → « Administrateur. Le restaurateur aussi : toujours pour l'emporter, sur autorisation pour la livraison » ; source à ajouter : templates/form/restaurant.html.twig
- **F2. Libellé d'une commande terminée**, **01, « Statuts d'une commande »** : « À l'écran, « terminée » s'affiche « Livrée » dans l'application et le suivi, « Réalisée » dans les listes et pages de commande du site » → « À l'écran, une commande terminée s'affiche « Réalisée » dans les listes et pages de commande du site, « Livrée » sur le tableau de bord du restaurant et dans la facturation, « Terminée » dans l'application »

## 4. Libellés à l'écran

- **L1. Statut d'un paiement** : l'écran affiche « Terminé » pour un paiement débité et « Nouveau » pour un paiement en attente.
  - **30, l. 22** : « il reste « en attente » » → « il reste au statut « Nouveau » »
  - **30, l. 37** : « le paiement affiché « débité » » → « le paiement affiché « Terminé » »
  - **30, l. 62** : « restent « en attente » » → « restent au statut « Nouveau » »
  - **30, l. 63** : « ce paiement reste lui aussi « en attente » » → « ce paiement reste lui aussi au statut « Nouveau » »
  - **30, l. 100** : « Le statut du paiement **reste « débité »** : il ne passe pas à « remboursé » » → « Le statut du paiement **reste « Terminé »** : il ne passe pas à « Remboursé » »
  - **10, l. 77** : « s'affiche quand même « débité » » → « s'affiche quand même « Terminé » »
- **L2. Motif « heure de pointe »**
  - **10, l. 124** : « le motif « coup de feu » » → « le motif « Heure de pointe » (dans l'application : « Je suis en plein rush ») »
  - **01, l. 40** : « **Mode rush (« coup de feu »)** » → « **Mode rush** »
- **L3. Tâche échouée**, **40, l. 36** : « La tâche passe « en échec » » → « La tâche passe au statut « échouée » (« Échec » dans l'application) »

## 5. Autres précisions

- **P1. Créneau**, **01, l. 52** : « fenêtre horaire proposée pour une livraison, par exemple 10h-12h, avec ses règles de délai » → « ensemble de plages horaires proposées pour une livraison, par exemple 10h-12h et 14h-16h, avec ses règles de délai. À l'écran : « Tranche horaire » »
- **P2. En bref, créneaux**, **50, l. 7** : « selon les horaires, la préparation et le trajet » → « selon les horaires et, en mode « dès que possible », la préparation et le trajet »
- **P3. Notification à l'approche**
  - **40, l. 24** : « par un administrateur ou un régulateur pour le compte du client » → « par un régulateur pour le compte du client »
  - **40, l. 101** : « à l'approche du coursier. » → « à l'approche du coursier, sauf si un régulateur a passé la commande à sa place. »
- **P4. Désaffectation par scan**, **40, l. 13** : « se désaffecter d'une tâche » → « se désaffecter d'une livraison entière »
- **P5. Tâche de repas en échec**, **40, l. 37** : « ou la tâche restaurée puis relancée » → « ou la tâche reprogrammée »
- **P6. Affectation par import**, **50, l. 6** : « avec deux exceptions : » → « avec trois exceptions : un fichier d'import peut indiquer le coursier (src/Spreadsheet/TaskSpreadsheetParser.php), »
- **P7. Optimisation**
  - **50, l. 48** : « une collecte dont la remise n'est pas dans la même liste (livraison partagée entre deux coursiers) est retirée **sans être comptée** » → « le calcul ne garde que la première collecte de chaque livraison, et seulement si une remise de cette livraison est dans la même liste. Les autres collectes sont retirées **sans être comptées** »
  - **50, l. 115** : « ou bien ce sont des collectes dont la remise est dans la liste d'un autre coursier » → « ou bien ce sont des collectes que le calcul ne prend pas en compte (voir « Optimisation ») »
- **P8. Délai de dispatch**, **50, l. 81** : « Il n'a pas d'effet sur ceux à créneaux fixes » → « Il ne retire aucun des créneaux proposés par ceux à créneaux fixes »
- **P9. Mode rush**, **50, l. 127** : « sauf s'il a ses propres règles de préparation sans cas « rush » : ce mode n'a alors pas d'effet » → « mais ce mode n'a pas d'effet en créneaux fixes, ni si le restaurant a ses propres règles de préparation sans cas « rush » »
- **P10. Contrôle du panier**, **10, l. 21** : « Le créneau choisi ne doit pas être passé ni devenu indisponible » → « Le créneau choisi ne doit pas être passé ni, en mode « dès que possible », être devenu indisponible »

## Ajouts trouvés à la relecture (hors rapports)

- **R1. Restaurant sans compte relié**, **30, l. 32** : par défaut, un restaurant sans compte Stripe relié ne peut pas être activé. Le cas décrit concerne donc surtout les installations qui n'exigent pas ce compte, et Mercado Pago.
- **R2. Incident de prix impossible à créer**, **20, l. 57** : « la livraison reste à 0 € sans alerte » → « la livraison reste à 0 € sans incident »

## 6. Alertes rejetées

| Rapport | Alerte | Raison |
|---|---|---|
| 30 | « Rembourser la totalité » resterait disponible avec plusieurs paiements (« Fausse ») | L'écran additionne les montants payés, pas les montants remboursés : le bouton est toujours grisé. Le rapport 01 le confirme (Refund.tsx, `isFullRefundAvailable`) |
| 30 | Mercado Pago : le débit immédiat de toutes les cartes serait contredit par le code (3 lignes) | `capture = true` demande un débit immédiat. Le rapport de cohérence le confirme |
| 30 | Client non présenté : débit de Conecs, Swile et Restoflash « invérifiable » | Le code débite tout paiement en ligne au statut « autorisé », sauf les espèces |
| 30 | Avoir : partage du coût non établi | Établi par le rapport 20 (OrderFeeProcessor.php) |
| 20 et 30 | Points jugés sur leur ancienne formulation | La page actuelle contient déjà la correction demandée |
| 10 | Client non présenté : la carte cadeau serait aussi « débitée » | Aucun argent ne bouge à ce moment. La page dit déjà qu'elle n'est pas recréditée |
| 10 | Remboursement depuis un incident « non vérifié » | Vérifié par les rapports 30 et 40 |
| 20 | Reversement du pourboire « invérifiable » | Passage non modifié. La page dit déjà dans quoi la recherche a été faite |
