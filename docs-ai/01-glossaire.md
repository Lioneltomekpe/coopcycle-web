# Glossaire

> Basé sur le commit f54da230c du 2026-12-17.

## En bref
Les mots du logiciel CoopCycle, tels qu'ils sont utilisés dans les autres pages de cette documentation. Quand l'écran utilise un libellé différent, il est indiqué entre guillemets.

## Les acteurs

**Client** : personne qui commande un repas ou une livraison. Il peut commander avec un compte ou en invité, sans compte (src/Security/OrderActionsVoter.php).

**Restaurant (ou commerce)** : établissement qui vend des produits via la plateforme. Il a une carte, des horaires, un contrat avec la coopérative (src/Entity/LocalBusiness.php).

**Store (ou boutique)** : client professionnel de la coopérative qui commande des livraisons de colis : commerçant, entreprise, association. Il ne vend rien sur la plateforme, il fait transporter (src/Entity/Store.php).

**Coursier** : membre de la coopérative qui effectue les tâches de collecte et de remise (src/Entity/Task.php).

**Régulateur (dispatcher)** : personne qui affecte les tâches aux coursiers, suit les tournées et traite les incidents. Il a aussi tous les droits d'un coursier (config/packages/security.yaml).

**Administrateur** : personne qui configure l'instance de la coopérative : réglages, contrats, tarifs, utilisateurs. Il a aussi tous les droits d'un régulateur (config/packages/security.yaml).

**Coopérative / instance** : chaque coopérative a sa propre installation du logiciel, avec ses propres réglages, tarifs et contrats (README.md).

## Les commandes

**Commande** : ce que le client achète et paie. Une commande de repas contient des produits d'un restaurant. Une commande de livraison (store) contient un « produit livraison » dont le prix est calculé par des règles (src/Entity/Sylius/Order.php).

**Panier** : commande pas encore validée ni payée (config/packages/winzou_state_machine.yaml).

**Statuts d'une commande** : panier, nouvelle, acceptée, en préparation, prête, terminée (« livrée »), refusée, annulée (config/packages/winzou_state_machine.yaml).

**Livraison à domicile / À emporter** : les deux modes de retrait d'une commande de repas. « À emporter » signifie que le client vient chercher sa commande au restaurant : aucun coursier n'intervient (src/Validator/Constraints/OrderValidator.php).

**Refus** : le restaurant ou un régulateur décline une commande nouvelle, avant de l'accepter (config/packages/winzou_state_machine.yaml).

**Annulation** : arrêt d'une commande déjà créée, avec un motif : à la demande du client, rupture de stock, coup de feu (« heure de pointe »), client non présenté (src/Sylius/Order/OrderInterface.php).

**Restauration d'une commande** : remise en route d'une commande annulée. Possible seulement si elle avait été acceptée avant d'être annulée (src/Domain/Order/Workflow/Guard.php).

**Mode rush (« coup de feu »)** : état d'un restaurant débordé, qui allonge son temps de préparation selon ses règles (src/Entity/LocalBusiness.php, src/Utils/PreparationTimeCalculator.php).

**Commande multi-restaurants (hub)** : commande qui regroupe les produits de plusieurs restaurants d'un même lieu (src/Entity/Sylius/Order.php).

## Les livraisons

**Livraison** : déplacement physique demandé. Elle regroupe au moins une collecte et une remise, parfois plusieurs de chaque (multi-points) (src/Entity/Delivery.php).

**Tâche** : un arrêt d'une livraison, soit une collecte (« retrait », PICKUP), soit une remise (« dépôt », DROPOFF). C'est l'unité de travail du coursier (src/Entity/Task.php).

**Statuts d'une tâche** : à faire, en cours, terminée, échouée, annulée (config/packages/workflow.yaml).

**Créneau (time slot)** : fenêtre horaire proposée à un store pour ses livraisons, par exemple 10h-12h, avec ses règles de délai (src/Entity/TimeSlot.php).

**Délai de prévenance** : temps minimum entre la commande et la fin d'un créneau pour que ce créneau reste proposé (src/Form/Type/TimeSlotChoice.php).

**Livraison récurrente** : livraison programmée pour se répéter (par exemple tous les lundis) ; le logiciel crée les commandes à l'avance (src/Entity/Task/RecurrenceRule.php).

**Motif d'échec** : raison choisie quand une tâche ne peut pas être réalisée (client absent, adresse incorrecte, colis endommagé…) (src/Resources/config/failure_reasons.yml).

**Incident** : signalement d'un problème sur une tâche, ouvert jusqu'à ce qu'un régulateur le traite et le ferme (src/Entity/Incident/Incident.php).

**Géorepérage (geofencing)** : détection de l'arrivée du coursier à moins de 300 m du point de remise (src/Entity/Task.php).

## Le dispatch

**Liste de tâches (tournée du jour)** : liste ordonnée des tâches d'un coursier pour une date (src/Entity/TaskList.php).

**Tournée (tour)** : groupe de tâches enregistré par un régulateur, que l'on affecte d'un bloc à un coursier (src/Entity/Tour.php).

**Affectation** : attribution d'une tâche à un coursier. Affecter une tâche affecte toute sa livraison (src/Entity/Delivery.php).

**Optimisation** : calcul automatique de l'ordre des arrêts d'une liste de tâches (src/Service/RouteOptimizer.php).

## L'argent

**Contrat** : conditions financières entre la coopérative et un restaurant : frais payés par le client, montant facturé au restaurant, taux de commission, qui paie les frais de paiement (src/Entity/Contract.php).

**Frais de livraison (client)** : montant que le client paie pour la livraison d'une commande de repas (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

**Frais de plateforme (commission)** : part que la coopérative garde sur une commande de repas (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

**Jeu de règles de prix** : liste de règles qui calcule le prix d'une livraison de colis (distance, poids, colis, zone, horaire…) (src/Entity/Delivery/PricingRuleSet.php).

**Prix arbitraire** : prix saisi à la main par un régulateur, qui remplace le calcul (src/Entity/Sylius/ArbitraryPrice.php).

**Supplément manuel** : ligne de prix ajoutée par un régulateur à partir d'une règle prévue pour cela (src/Pricing/ManualSupplement.php).

**Autorisation / capture** : au moment de la commande, la somme est seulement réservée sur la carte (autorisation). Elle est réellement débitée plus tard (capture) (src/Service/StripeManager.php).

**Remboursement** : restitution de tout ou partie d'un paiement déjà débité, avec une « partie responsable » : la plateforme ou le commerçant (src/Entity/Refund.php).

**Avoir** : code promotionnel à usage unique offert à un client, utilisable chez le même restaurant (src/Api/State/CreateCreditNoteProcessor.php).

**Pourboire** : somme ajoutée par le client à sa commande (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

**Paiement à la livraison** : paiement en espèces au moment de la remise, sans passage par un prestataire de paiement (src/Sylius/OrderProcessing/OrderPaymentProcessor.php).

**Titre-restaurant** : paiement partiel ou total par Edenred (src/Payment/Gateway/Edenred.php).

**Carte cadeau** : solde prépayé utilisable comme moyen de paiement (src/Payment/Gateway/GiftCard.php).

## Sources
- config/packages/security.yaml
- config/packages/winzou_state_machine.yaml
- config/packages/workflow.yaml
- src/Api/State/CreateCreditNoteProcessor.php
- src/Domain/Order/Workflow/Guard.php
- src/Entity/Contract.php
- src/Entity/Delivery.php
- src/Entity/Delivery/PricingRuleSet.php
- src/Entity/Incident/Incident.php
- src/Entity/LocalBusiness.php
- src/Entity/Refund.php
- src/Entity/Store.php
- src/Entity/Sylius/ArbitraryPrice.php
- src/Entity/Sylius/Order.php
- src/Entity/Task.php
- src/Entity/Task/RecurrenceRule.php
- src/Entity/TaskList.php
- src/Entity/TimeSlot.php
- src/Entity/Tour.php
- src/Form/Type/TimeSlotChoice.php
- src/Payment/Gateway/Edenred.php
- src/Payment/Gateway/GiftCard.php
- src/Pricing/ManualSupplement.php
- src/Resources/config/failure_reasons.yml
- src/Security/OrderActionsVoter.php
- src/Service/RouteOptimizer.php
- src/Service/StripeManager.php
- src/Sylius/Order/OrderInterface.php
- src/Sylius/OrderProcessing/OrderFeeProcessor.php
- src/Sylius/OrderProcessing/OrderPaymentProcessor.php
- src/Utils/PreparationTimeCalculator.php
- src/Validator/Constraints/OrderValidator.php
- README.md
