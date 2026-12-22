# Corrections du niveau 1 : arbitrage

Base : les 6 fichiers `eval/verification-*.md` (5 pages vérifiées par Codex, glossaire par Claude Code), arbitrés dans le code de CoopCycle (commit du 17/12/2026).

## Chiffres bruts des vérificateurs

| Page | Exactes | Incomplètes | Fausses | Invérifiables |
|---|---:|---:|---:|---:|
| 01 Glossaire | 25 | 17 | 0 | 0 |
| 10 Commandes et annulation | 15 | 36 | 1 | 3 |
| 20 Tarification et frais | 15 | 21 | 0 | 2 |
| 30 Paiement et remboursement | 23 | 9 | 2 | 3 |
| 40 Livraison et incidents | 15 | 19 | 0 | 2 |
| 50 Dispatch et créneaux | 13 | 20 | 1 | 1 |
| **Total** | **106** | **122** | **4** | **11** |

Les vérificateurs se trompent aussi : sur 9 alertes contrôlées dans le code, 3 étaient fausses (B1 à B3). Chaque correction ci-dessous a donc été vérifiée (section A) ou doit l'être avant d'être appliquée (section C).

## A. Corrections confirmées dans le code : à appliquer

**A1. Pages 10 et 30 : « environ une semaine ».** Le commentaire du code cité parle des réservations abandonnées quand un paiement échoue au moment de commander, pas des commandes annulées. Garder le fait (à l'annulation, la réservation n'est pas libérée par le logiciel), retirer la durée : elle dépend de la banque ou du prestataire et le code ne la fixe pas.
Sources : `src/Service/StripeManager.php` (commentaire au-dessus de `cancelIntent`) ; `cancelIntent` n'est appelé que dans `src/MessageHandler/Order/Command/CheckoutHandler.php`.

**A2. Page 20 (et glossaire si concerné) : prix d'une livraison B2B sans jeu de règles.** Sans jeu de règles tarifaires, le prix vaut 0 avec le libellé « prix manquant », et **aucun incident n'est ouvert**. L'incident de revue de prix n'est ouvert que si un jeu de règles existe mais qu'aucune règle ne correspond. Risque à signaler : une livraison peut être facturée 0 € sans alerte.
Source : `src/Pricing/PricingManager.php`, méthode `getProductVariantsWithPricingStrategy`.

**A3. Page 30 et glossaire : avoir pour un client sans compte.** L'avoir est bien créé, mais sans règle « client ». Le code est donc utilisable une fois par n'importe quel client, chez le même restaurant. Remplacer « les avoirs ne sont pas encore prévus pour les clients sans compte ».
Source : `src/Api/State/CreateCreditNoteProcessor.php` (branche `TODO Implement guest customer credit notes`, et `setPerCustomerUsageLimit(1)`).

**A4. Page 30 et glossaire : exception Mercado Pago.** Si la carte ne permet pas la capture différée (erreur 2077), le paiement est débité immédiatement à la commande, et non à la fin. Une annulation ne peut alors plus éviter le débit.
Source : `src/Service/MercadopagoManager.php` (gestion de l'erreur 2077).

**A5. Page 30 et glossaire : titres-restaurant.** Quatre titres sont gérés : Edenred, Conecs, Swile et Restoflash (les trois derniers via Paygreen). Avec un titre-restaurant, c'est le restaurant qui encaisse directement : la coopérative doit lui facturer ses frais à part.
Source : `src/Sylius/Payment/MealVoucherPaymentMethods.php`.

## B. Alertes rejetées : le vérificateur se trompe, ne pas modifier la doc

**B1. Page 50 : le mode « rush » compte bien dans le temps de préparation.** L'état du restaurant est transmis au calcul, et la configuration par défaut prévoit 20, 30 ou 45 minutes en mode rush selon le montant des articles.
Sources : `src/Utils/PreparationTimeCalculator.php` ; `config/services.yaml` (lignes `restaurant.state == "rush"`).
Amélioration possible : ajouter ces valeurs par défaut dans « Ce qui dépend de votre coopérative ».

**B2. Page 30 : le statut du paiement ne passe pas à « remboursé ».** La doc a raison. La transition « partiellement remboursé » n'est jamais appliquée depuis un paiement débité, donc après un remboursement le paiement reste « débité ». Le passage à « remboursé » n'a lieu que depuis « partiellement remboursé », état jamais atteint.
Source : `src/MessageHandler/Order/Command/RefundHandler.php`, méthode `refundPayment`.
Amélioration possible : l'encadré « Non vérifié » peut devenir une règle vérifiée.

**B3. Page 50 : le délai global de dispatch n'est pas réservé aux administrateurs.** La route `/admin/foodtech/settings` est ouverte aux régulateurs, et la méthode ne fait aucun contrôle supplémentaire. La doc a raison.
Sources : `config/packages/security.yaml` (`^/admin` : `ROLE_DISPATCHER`) ; `src/Controller/AdminController.php`, méthode `foodtechSettingsAction`.

## C. Incomplétudes signalées, à vérifier dans le code avant correction

Ces points n'ont pas été vérifiés par l'arbitre. Ne les appliquer que si le code les confirme.

**Glossaire**
- La commande en invité n'est possible que si l'instance l'active (réglage de commande sans compte).
- Affectation : la collecte et la remise d'une même livraison peuvent aller à deux coursiers différents (menu « Assigner la tâche » seule).
- Part de la coopérative : pas seulement la commission. Commission sur les produits + montant de livraison facturé au restaurant + pourboire (livraison) + certains frais de contenants réutilisables − certaines promotions, minimum 0.
- Contrat : taux de commission distinct pour la vente à emporter ; montants fixes ou calculés par un jeu de règles.
- Le jeu de règles tarifaires sert aussi aux contrats des restaurants, pas seulement aux colis.
- Les créneaux servent aussi aux formulaires publics de livraison, pas seulement aux stores.
- Livraisons récurrentes : créées quand un régulateur ouvre le dispatch à la date concernée ; une règle peut être en pause ou bornée par des dates.
- Motifs d'échec : liste par défaut personnalisable par store ou restaurant ; deux motifs posés par le logiciel (adresse à vérifier, prix à vérifier).
- Incidents : certains sont créés automatiquement ; un incident fermé peut être rouvert.
- Paiement à la livraison : peut être proposé pour une commande à emporter ; libellé à l'écran « Contre remboursement ».
- Carte cadeau : peut être limitée à un restaurant et expirer ; refusée pour une commande multi-restaurants ; non cumulable avec un titre-restaurant.

**Page 10**
- Une commande gratuite sans créneau disponible n'est pas bloquée au paiement.

**Page 20**
- Contenants réutilisables : vérifier s'ils entrent dans le total payé par le client.
- Promotions : elles ne réduisent la commission que si leur action le prévoit.
- Palier : exactement au seuil, aucune tranche n'est facturée.

**Page 40**
- Notification d'approche (300 m) : seulement si le coursier est toujours affecté à la tâche, si le client a un compte, et jamais pour un régulateur ; notification push uniquement.
- Un coursier ne peut prendre qu'une tâche libre ; une tâche déjà affectée ne se réaffecte que par un régulateur.
- Correction d'adresse par incident : le prix n'est recalculé que pour une livraison de colis (pas un repas) dont le prix n'a pas été saisi à la main.

**Page 50**
- Les créneaux proposés au client tiennent aussi compte d'une limite de commandes par créneau.

## D. Alertes ignorées

Deux familles d'alertes ne justifient pas de correction pour un lecteur non technique :
- Les rappels génériques du type « dépend de la configuration ou du prestataire », déjà couverts par la rubrique « Ce qui dépend de votre coopérative ».
- Les conditions techniques internes (présence d'un « vendor », jetons d'API, envoi asynchrone d'un e-mail, existence d'un objet client) qui ne changent pas la réponse à une question métier.
