# Glossaire

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Les mots du logiciel CoopCycle, tels qu'ils sont utilisés dans les autres pages de cette documentation. Quand l'écran utilise un libellé différent, il est en général indiqué entre guillemets.

## Les acteurs

**Client** : personne qui commande un repas ou une livraison. Il commande avec un compte. Commander en invité, sans compte, n'est possible que si la coopérative l'active (réglage « Autoriser à commander sans créer de compte »). Ce réglage n'est pas proposé quand le paiement en espèces est activé pour toute l'installation. Il ne concerne pas la commande intégrée à un autre site ni le formulaire public de livraison : eux n'exigent jamais de compte (src/Form/SettingsType.php, src/Controller/OrderController.php, src/Controller/EmbedController.php).

**Restaurant (ou commerce)** : établissement qui vend des produits via la plateforme. Il a une carte, des horaires, un contrat avec la coopérative (src/Entity/LocalBusiness.php).

**Store** (à l'écran : « Magasin ») : client professionnel de la coopérative qui commande des livraisons de colis : commerçant, entreprise, association. Attention : à l'écran, « Boutiques » désigne les restaurants (translations/messages.fr.yml). Il ne vend rien sur la plateforme, il fait transporter (src/Entity/Store.php).

**Coursier** : membre de la coopérative qui effectue les tâches de collecte et de remise (src/Entity/Task.php).

**Régulateur (dispatcher)**, à l'écran « Dispatcheur » : personne qui affecte les tâches aux coursiers, suit les tournées et traite les incidents. Il a aussi tous les droits d'un coursier (config/packages/security.yaml). Mais pour recevoir lui-même des tâches et avoir l'écran du coursier dans l'application, son compte doit aussi avoir le rôle « Coursier » (src/Controller/Utils/AdminDashboardTrait.php ; coopcycle-app : src/navigation/navigators/DrawerNavigator.tsx).

**Administrateur** : personne qui configure l'instance de la coopérative : réglages, contrats, tarifs, utilisateurs. Il a aussi tous les droits d'un régulateur (config/packages/security.yaml).

**Coopérative / instance** : chaque coopérative a sa propre installation du logiciel, avec ses propres réglages, tarifs et contrats (README.md).

## Les commandes

**Commande** : ce que le client achète et paie. Une commande de repas contient des produits d'un restaurant. Une commande de livraison (store) contient un « produit livraison » dont le prix est calculé par des règles (src/Entity/Sylius/Order.php).

**Panier** : commande pas encore validée ni payée (config/packages/winzou_state_machine.yaml).

**Statuts d'une commande** : panier, nouvelle, acceptée, en préparation, prête, terminée, refusée, annulée. À l'écran, une commande terminée s'affiche « Réalisée » dans les listes et pages de commande du site, « Livrée » sur le tableau de bord du restaurant et dans la facturation, « Terminée » dans l'application (config/packages/winzou_state_machine.yaml, js/app/i18n/locales/fr.json, translations/messages.fr.yml).

**Livraison à domicile / À emporter** : les deux modes de retrait d'une commande de repas. « À emporter » signifie que le client vient chercher sa commande au restaurant : aucun coursier n'intervient (src/MessageHandler/Order/CreateTasks.php).

**Refus** : le restaurant ou un régulateur décline une commande nouvelle, avant de l'accepter (config/packages/winzou_state_machine.yaml).

**Annulation** : arrêt d'une commande déjà créée. Sur le tableau de bord du restaurant et dans son application, on choisit un motif : à la demande du client, rupture de stock, coup de feu (« heure de pointe »), client non présenté. Aucun motif n'est demandé quand un administrateur annule depuis la page de la commande, ni quand toutes les tâches de la livraison ont été annulées (src/Sylius/Order/OrderInterface.php, src/Controller/AdminController.php, src/MessageHandler/Task/Command/CancelHandler.php).

**Restauration d'une commande** : remise en route d'une commande annulée. Possible seulement pour un repas qui avait été accepté avant d'être annulé (src/Domain/Order/Workflow/Guard.php, js/app/foodtech/dashboard/components/ModalContent.js).

**Mode rush** : état d'un restaurant débordé, qui allonge son temps de préparation selon ses règles. Il s'arrête tout seul chaque nuit (src/Entity/LocalBusiness.php, src/Utils/PreparationTimeCalculator.php, src/MessageHandler/ResetRushModeHandler.php).

**Commande multi-restaurants (hub)** : commande qui regroupe les produits de plusieurs restaurants d'un même lieu (src/Entity/Sylius/Order.php).

## Les livraisons

**Livraison** : déplacement physique demandé. Elle regroupe au moins une collecte et une remise, parfois plusieurs de chaque (multi-points) (src/Entity/Delivery.php).

**Tâche** : un arrêt d'une livraison, soit une collecte (« retrait », PICKUP), soit une remise (« dépôt », DROPOFF). C'est l'unité de travail du coursier (src/Entity/Task.php).

**Statuts d'une tâche** : à faire, en cours, terminée, échouée, annulée (config/packages/workflow.yaml).

**Créneau (time slot)** : ensemble de plages horaires proposées pour une livraison, par exemple 10h-12h et 14h-16h, avec ses règles de délai. À l'écran : « Tranche horaire ». Ces créneaux, réglés par un administrateur, servent aux stores et aux formulaires publics de livraison (src/Entity/TimeSlot.php, src/Entity/DeliveryForm.php). Pour un repas, le mot désigne autre chose : des plages calculées à partir des horaires du restaurant. Voir la page Dispatch et créneaux (src/Utils/OrderTimeHelper.php).

**Délai de prévenance** : temps minimum entre la commande et la fin d'un créneau pour que ce créneau reste proposé (src/Form/Type/TimeSlotChoice.php).

**Livraison récurrente** : livraison programmée pour se répéter (par exemple tous les lundis). Les commandes d'une date sont créées quand un régulateur ouvre le dispatch sur cette date (aujourd'hui ou plus tard), sur le site ou dans l'application. Exception : une récurrence créée depuis le tableau de dispatch ne crée rien automatiquement (voir la page Dispatch et créneaux). Une récurrence peut être mise en pause, ou limitée par une date de début et de fin (js/app/dashboard/components/RightPanel.js, src/Entity/Task/RecurrenceRule.php ; coopcycle-app : src/navigation/dispatch/components/GroupedTasks.tsx).

**Motif d'échec** : raison choisie **en signalant un incident** (client absent, adresse incorrecte, colis endommagé…). Malgré son nom, il n'est pas demandé quand on déclare une tâche en échec. La liste par défaut peut être remplacée par une liste propre à un store ou à un restaurant. Le logiciel pose lui-même deux motifs : « Adresse à vérifier » et « Prix à vérifier » (src/Action/Task/FailureReasons.php, src/Form/TaskCompleteType.php, src/Resources/config/failure_reasons.yml).

**Incident** : signalement d'un problème sur une tâche, ouvert jusqu'à ce qu'il soit traité et fermé, en général par un régulateur. Un incident fermé peut être rouvert. Le logiciel en crée lui-même dans deux cas : le prix n'a pas pu être calculé (aucune règle du jeu utilisé ne donne de prix, ou une suggestion est acceptée sur une livraison sans store), ou l'adresse reçue d'un transporteur est introuvable ou trop éloignée. Pour un store sans jeu de règles, aucun incident n'est créé (src/Entity/Incident/Incident.php, src/Pricing/PriceReviewIncidents.php, src/Pricing/PricingManager.php, src/Transporter/ImportFromPoint.php).

**Géorepérage (geofencing)** : détection de l'arrivée du coursier à moins de 300 m du point de remise (src/Entity/Task.php).

## Le dispatch

**Liste de tâches (tournée du jour)** : liste ordonnée des tâches d'un coursier pour une date (src/Entity/TaskList.php).

**Tournée (tour)** : groupe de tâches enregistré par un régulateur, ou créé par un import de livraisons qui indique une tournée. On l'affecte d'un bloc à un coursier (src/Entity/Tour.php, src/Import/DeliveryImportHandler.php).

**Affectation** : attribution d'une tâche à un coursier. En général, toute la livraison suit : collecte et remise vont au même coursier. Un régulateur peut aussi affecter une seule tâche (menu « Assigner la tâche ») : la collecte et la remise peuvent alors aller à deux coursiers différents (js/app/dashboard/components/context-menus/TasksContextMenu.js, src/Action/Task/AssignTrait.php).

**Optimisation** : calcul automatique de l'ordre des arrêts d'une liste de tâches (src/Service/RouteOptimizer.php).

## L'argent

**Contrat** : conditions financières entre la coopérative et un restaurant : frais de livraison payés par le client et montant facturé au restaurant (chacun fixe ou calculé par un jeu de règles), taux de commission (un pour la livraison, un autre pour l'emporter), qui paie les frais de paiement (src/Entity/Contract.php, src/Form/ContractType.php).

**Frais de livraison (client)** : montant que le client paie pour la livraison d'une commande de repas (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

**Frais de plateforme** : part totale que la coopérative garde sur une commande de repas. Elle additionne la **commission** (un pourcentage des produits), le montant de livraison facturé au restaurant, le pourboire (commande livrée seulement) et certains frais de contenants réutilisables. Certaines promotions la réduisent. Elle ne descend jamais sous 0 (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

**Jeu de règles de prix** : liste de règles qui calcule un prix (distance, poids, colis, zone, horaire…). Il sert aux livraisons de colis des stores, aux formulaires publics de livraison et aux contrats de restaurants à montant variable. Pour un store sans jeu de règles, une livraison est créée à 0 € sans incident, sauf si un régulateur choisit un jeu de règles ou saisit un prix. Ce 0 € n'est jamais recalculé tout seul. Exception : sans jeu de règles, un formulaire public refuse la demande (src/Entity/Delivery/PricingRuleSet.php, src/Entity/DeliveryForm.php, src/Entity/Contract.php, src/Pricing/PricingManager.php, src/Controller/EmbedController.php).

**Prix arbitraire** : prix saisi à la main par un régulateur, qui remplace le calcul (src/Entity/Sylius/ArbitraryPrice.php).

**Supplément manuel** : ligne de prix ajoutée par un régulateur à partir d'une règle prévue pour cela (src/Pricing/ManualSupplement.php).

**Autorisation / capture** : au moment de la commande, la somme est seulement réservée sur la carte (autorisation). Elle est réellement débitée plus tard (capture) (src/Service/StripeManager.php). Exception : avec Mercado Pago, la carte est en pratique débitée dès la commande, qu'elle accepte ou non le débit différé. Avec Pawapay (paiement par téléphone, au Ghana), le client est aussi débité dès la commande (src/Service/MercadopagoManager.php, src/Controller/PawapayController.php). Un client qui paie une livraison par un lien de paiement est aussi débité tout de suite (src/Controller/PublicController.php).

**Remboursement** : restitution de tout ou partie d'un paiement déjà débité, faite depuis un incident si le moyen de paiement le permet, avec une « partie responsable » : « Marchand » ou « Plateforme » (src/Entity/Refund.php, js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx).

**Avoir** : code promotionnel. Créé depuis un incident, il est utilisable chez le même restaurant. Créé par un administrateur avec le formulaire d'avoir, il peut être limité à un restaurant ou valable dans tous (src/Form/Sylius/Promotion/CreditNoteType.php). Depuis un incident, pour un client qui a un compte, il est réservé à ce client et utilisable une fois. Pour un client sans compte, il n'est réservé à personne : chaque client qui connaît le code peut l'utiliser une fois (src/Api/State/CreateCreditNoteProcessor.php).

**Pourboire** : somme ajoutée par le client à sa commande (src/Sylius/OrderProcessing/OrderFeeProcessor.php).

**Paiement à la livraison** (à l'écran : « Espèces » au moment de payer sur le site, « Contre remboursement » dans les statistiques) : paiement en espèces au moment de la remise, sans passage par un prestataire de paiement (js/app/components/Payment/PaymentMethodPicker.js, js/app/i18n/locales/fr.json, translations/messages.fr.yml). Il peut aussi être proposé pour une commande à emporter (src/Entity/Sylius/Order.php, src/Form/Checkout/CheckoutPaymentType.php).

**Titre-restaurant** : paiement partiel ou total par Edenred, Conecs, Swile ou Restoflash (les trois derniers passent par Paygreen). Le restaurant encaisse directement ; la coopérative doit lui facturer ses frais à part (src/Sylius/Payment/MealVoucherPaymentMethods.php, src/Payment/GatewayResolver.php).

**Carte cadeau** : solde prépayé utilisable comme moyen de paiement. Elle peut être réservée à un restaurant et avoir une date d'expiration. Elle est refusée pour une commande multi-restaurants et ne se cumule pas avec un titre-restaurant (src/Service/GiftCard/GiftCardManager.php).

## Sources
- README.md
- config/packages/security.yaml
- config/packages/winzou_state_machine.yaml
- config/packages/workflow.yaml
- js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/Refund.tsx
- js/app/components/Payment/PaymentMethodPicker.js
- js/app/dashboard/components/RightPanel.js
- js/app/dashboard/components/context-menus/TasksContextMenu.js
- js/app/foodtech/dashboard/components/ModalContent.js
- js/app/i18n/locales/fr.json
- src/Action/Task/AssignTrait.php
- src/Action/Task/FailureReasons.php
- src/Api/State/CreateCreditNoteProcessor.php
- src/Controller/AdminController.php
- src/Controller/EmbedController.php
- src/Controller/OrderController.php
- src/Controller/PawapayController.php
- src/Controller/PublicController.php
- src/Controller/Utils/AdminDashboardTrait.php
- src/Domain/Order/Workflow/Guard.php
- src/Entity/Contract.php
- src/Entity/Delivery.php
- src/Entity/Delivery/PricingRuleSet.php
- src/Entity/DeliveryForm.php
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
- src/Form/Checkout/CheckoutPaymentType.php
- src/Form/ContractType.php
- src/Form/SettingsType.php
- src/Form/Sylius/Promotion/CreditNoteType.php
- src/Form/TaskCompleteType.php
- src/Form/Type/TimeSlotChoice.php
- src/Import/DeliveryImportHandler.php
- src/MessageHandler/Order/CreateTasks.php
- src/MessageHandler/ResetRushModeHandler.php
- src/MessageHandler/Task/Command/CancelHandler.php
- src/Payment/Gateway/Edenred.php
- src/Payment/Gateway/GiftCard.php
- src/Payment/GatewayResolver.php
- src/Pricing/ManualSupplement.php
- src/Pricing/PriceReviewIncidents.php
- src/Pricing/PricingManager.php
- src/Resources/config/failure_reasons.yml
- src/Security/OrderActionsVoter.php
- src/Service/GiftCard/GiftCardManager.php
- src/Service/MercadopagoManager.php
- src/Service/RouteOptimizer.php
- src/Service/StripeManager.php
- src/Sylius/Order/OrderInterface.php
- src/Sylius/OrderProcessing/OrderFeeProcessor.php
- src/Sylius/OrderProcessing/OrderPaymentProcessor.php
- src/Sylius/Payment/MealVoucherPaymentMethods.php
- src/Transporter/ImportFromPoint.php
- src/Utils/OrderTimeHelper.php
- src/Utils/PreparationTimeCalculator.php
- src/Validator/Constraints/OrderValidator.php
- translations/messages.fr.yml

Application mobile (dépôt coopcycle-app, commit 0de4b8859) :
- coopcycle-app : src/navigation/dispatch/components/GroupedTasks.tsx
- coopcycle-app : src/navigation/navigators/DrawerNavigator.tsx
