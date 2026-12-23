# Journal des corrections finales

Entrée : `eval/corrections-finale.md` et `eval/verification-finale.md`. Travail fait le 23/12/2026 par lecture du code seulement : rien n'a été exécuté, aucun fichier de code n'a été modifié.

- Code du site lu à l'état du commit d1d4ffe55. Aucun fichier de code n'a changé depuis 3b4c78c30, le commit cité en tête des pages : la mention « Basé sur le commit » reste juste.
- L'arbitrage a été fait au commit ca68c82, qui n'est pas dans cette branche. L'écart entre les deux porte sur la création de livraison par un store et sur du nettoyage. Aucun effet vu sur les points arbitrés, tous relus ici.
- Application mobile lue au commit 0de4b8859.
- Règle des trois niveaux (serveur, écran du site, application) : ajoutée à `agent/INSTRUCTIONS-REDACTEUR.md`.

## Partie 2 : corrections critiques

### A. Prix provisoire de 0 €
- **Pages modifiées :** 20 (en bref, tableau des rôles, « Quand le prix ne peut pas être calculé », « Quand le prix est recalculé », 2 FAQ), 40 (annuler la tâche, corriger l'adresse, FAQ adresse), 01 (jeu de règles).
- **Appliqué :** oui. La règle détaillée est dans la page 20, les autres pages renvoient.
- **Raison :** confirmé dans le code. À l'écran, « Appliquer le nouveau prix » apparaît quand les règles donnent un autre prix que celui enregistré.
- **Ajout :** corriger l'adresse n'est plus proposé si la tâche est terminée ou annulée.
- **Non écrit dans la page :** le choix « Appliquer le nouveau prix » disparaît si l'instance a désactivé le détail du prix (activé par défaut, config/services.yaml).
- **Sources :** src/Pricing/PricingManager.php ; src/Entity/Sylius/Order.php ; src/Api/State/DeliveryCreateOrUpdateProcessor.php ; src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php ; src/Action/Incident/IncidentAction.php ; js/app/components/delivery-form/components/order/ (Order.tsx, OrderEditing.tsx, PriceAdjustments.tsx).

### B. Écran de remboursement
- **Pages modifiées :** 30 (en bref, tableau des rôles, « Rembourser », « Ce qui ne se rembourse pas dans le logiciel », « Qui supporte le remboursement », avoirs, 2 FAQ), 40 (incidents), 10 (FAQ commande déjà livrée), 01 (remboursement).
- **Appliqué :** oui. « Argent réel d'abord, puis carte cadeau » et le commentaire sont supprimés. « Commerçant » devient « Marchand », le mot affiché.
- **Raison :** confirmé dans le code. Aucun écran de remboursement trouvé dans l'application.
- **Ajouts, trouvés en vérifiant les trois niveaux :**
  - une commande à emporter n'a pas de tâche, donc pas d'incident possible, donc pas d'écran de remboursement ;
  - un incident fermé bloque toutes les actions, il faut le rouvrir ;
  - un avoir se crée depuis l'incident d'un repas non annulé, ou depuis la page d'une commande terminée. Dans ce second cas, le menu s'affiche aussi pour un régulateur, mais la page est réservée à l'administrateur.
- **Sources :** js/app/admin/incidents/ux-react-controllers/Incident/ (ActionBox.tsx, ActionBox/Refund.tsx) ; src/Serializer/PaymentNormalizer.php ; src/Payment/Gateway.php ; src/Entity/Incident/Incident.php ; src/MessageHandler/Order/CreateTasks.php ; templates/order/_partials/ (payments.html.twig, navbar.html.twig) ; src/Controller/AdminController.php.

### C. Client non présenté, à emporter
- **Pages modifiées :** 10 (motifs d'annulation, « Annulation pour client non présenté », FAQ), 30 (débit, titres-restaurant, FAQ « Quand le client est-il débité ? »).
- **Appliqué :** oui. Traite aussi l'incohérence 4.
- **Raison :** confirmé dans le code du site et de l'application.
- **Sources :** src/MessageHandler/Order/ (CapturePayment.php, UpdateState.php, CancelEdenredTransaction.php, ReleaseGiftCardHold.php) ; js/app/foodtech/dashboard/components/ModalContent.js ; coopcycle-app : src/navigation/restaurant/ (Order.tsx, OrderCancel.tsx).

### D. Ce que reçoit le restaurant
- **Pages modifiées :** 20 (étape 4 des repas, réglage du contrat), 30 (étape « Répartition », restaurant sans compte relié, réglage du contrat).
- **Appliqué :** oui. Traite aussi les incohérences 2 et 3. Le circuit de l'argent n'est plus décrit que dans la page 30.
- **Raison :** confirmé dans le code. Le contrat n'est lu que pour Stripe (paiement direct et transferts des cartes cadeaux). La réserve de l'arbitrage sur Paygreen est respectée.
- **Page 01 :** rien à changer, l'entrée « Titre-restaurant » était juste.
- **Sources :** src/Service/ (StripeManager.php, MercadopagoManager.php, PaygreenManager.php) ; src/Entity/Sylius/OrderView.php ; src/Service/GiftCard/GiftCardSettlement.php ; src/Sylius/Payment/MealVoucherPaymentMethods.php.

### E. Promotion à la charge de la coopérative
- **Pages modifiées :** 20 (promotions, FAQ), 30 (avoirs, avec renvoi).
- **Appliqué :** oui.
- **Raison :** confirmé dans le code : les frais de plateforme sont ramenés à 0, le restaurant reçoit le total payé moins ces frais.
- **Source :** src/Sylius/OrderProcessing/OrderFeeProcessor.php.

### F. Appliquer une différence de prix
- **Pages modifiées :** 20 (section dédiée, tableau des rôles), 40 (actions sur un incident, écart avec la doc officielle).
- **Appliqué :** oui.
- **Raison :** confirmé dans l'écran. Le serveur, lui, ne fait pas cette différence ; ce point est omis (règle 4).
- **Sources :** js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx ; src/Action/Incident/IncidentAction.php.

### G. Fonctionnement des jeux de règles
- **Page modifiée :** 20 (étapes 2, 3 et 4 des livraisons de colis).
- **Appliqué :** oui.
- **Raison :** confirmé dans le code et dans l'écran de saisie des règles.
- **Sources :** src/Pricing/PriceCalculationVisitor.php ; src/ExpressionLanguage/ (DeliveryExpressionLanguageVisitor.php, TaskExpressionLanguageVisitor.php) ; js/app/delivery/pricing/components/RulePickerLine/RulePickerTypeSelect.js.

### H. Récurrences
- **Pages modifiées :** 20 (« Quand le prix ne peut pas être calculé »), 50 (livraisons récurrentes).
- **Appliqué :** oui.
- **Raison :** confirmé dans le code : l'écran n'attrape que l'erreur « aucune règle ne correspond ».
- **Sources :** src/Service/DeliveryOrderManager.php ; src/Controller/Utils/StoreTrait.php.

### I. Points isolés
| Point | Pages modifiées | Appliqué | Raison | Source |
|---|---|---|---|---|
| I1. Restauration : parts carte cadeau et Edenred non débitées | 10 (restauration, FAQ) | Oui | Carte cadeau : le débit ne trouve plus de réservation et ne prend rien. Edenred : la transaction est annulée à l'annulation et aucune nouvelle n'est créée. La réponse exacte d'Edenred à une demande de débit n'a pas été testée. | src/MessageHandler/Order/UpdateState.php ; src/MessageHandler/Order/CancelEdenredTransaction.php ; src/Service/GiftCard/GiftCardManager.php |
| I2. Espèces d'un store « en attente » | 30 (débit, livraisons de colis) | Oui | Confirmé. Traite aussi l'incohérence 5. | src/MessageHandler/Task/PickOrDrop.php |
| I3. Multi-restaurants avec Stripe : transfert automatique | 30 | Oui | Confirmé, au moment du débit. Un restaurant sans compte relié est sauté. Le cas « tout payé par carte cadeau » est ajouté. | src/Service/StripeManager.php ; src/Controller/StripeController.php |
| I4. Seules les commandes « terminées » sont facturées | 30 | Oui | Confirmé, avec l'exclusion des livraisons entièrement annulées. | src/Api/State/InvoiceLineItemStateFilter.php ; src/Api/State/InvoiceLineItemsProvider.php |
| I5. Carte cadeau recréditée une seule fois | 30 | Oui | Confirmé. | src/Service/GiftCard/GiftCardManager.php |
| I6. Suggestion acceptée : recalcul forcé | 40, et 20 (exception à la règle A) | Oui | Confirmé. Le recalcul remplace aussi le prix provisoire de 0 €. | src/Action/Incident/IncidentAction.php |


## Partie 3 : les 38 « Incomplète » non critiques

Chaque point a été vérifié dans le code avant d'être appliqué. Résultat : 37 appliqués, 1 omis.

| Point | Pages modifiées | Appliqué | Raison | Source |
|---|---|---|---|---|
| 01. Commande sans compte | 01 | Oui | Confirmé dans le code. Accès intégré à un autre site et formulaire public ajoutés. | src/Controller/OrderController.php ; src/Controller/EmbedController.php |
| 01. Libellé « Livrée » ou « Réalisée » | 01 | Oui | Confirmé dans le code. | translations/messages.fr.yml ; js/app/i18n/locales/fr.json |
| 01. Libellé « Prix à vérifier » | 01, 20, 40, 50 | Oui | Confirmé. Remplacé partout, comme « Adresse à vérifier ». | js/app/i18n/locales/fr.json |
| 01. Incident aussi pour une adresse trop éloignée | 01 | Oui | Confirmé dans le code. | src/Transporter/ImportFromPoint.php |
| 10. Logiciel de caisse à accès large | 10 | Oui | Confirmé dans le code. | src/Security/OrderActionsVoter.php |
| 10. Contrôles du panier | 10 | Oui | Confirmé. Créneau et frais de livraison en double ajoutés. | src/Validator/Constraints/OrderValidator.php ; src/Validator/Constraints/ShippingTimeRangeValidator.php |
| 10. Pas d'acceptation automatique en multi-restaurants | 10 | Oui | Confirmé dans le code. | src/MessageHandler/Order/AutoAcceptOrder.php |
| 10. Tâches annulées avec la commande | 10 | Oui | Confirmé : toutes, même terminées. | src/MessageHandler/Order/CancelTasks.php |
| 10. « Annuler la livraison » refusé à tous dès l'affectation | 10 | Oui | Confirmé dans le code. | src/Action/Delivery/Cancel.php |
| 10. Qui règle Zelty | 10 | Oui | Confirmé dans le code. | src/Form/RestaurantType.php |
| 10. FAQ : le client veut annuler | 10 | Oui | Confirmé. Une commande « nouvelle » se refuse à l'écran. L'application ne propose pas le motif « demande du client ». | js/app/foodtech/dashboard/components/ModalContent.js ; coopcycle-app : src/navigation/restaurant/OrderCancel.tsx |
| 10. FAQ : restaurant débordé | 10 | Oui | Confirmé. Le bouton « retarder » n'existe que dans l'application pour l'emporter. | js/app/foodtech/dashboard/components/ModalContent.js ; coopcycle-app : src/navigation/restaurant/components/OrderAcceptedFooter.tsx |
| 20. TVA d'un menu Zelty | 20 | Oui | Confirmé dans le code. | src/Integration/Zelty/ZeltyMenuVatVentilator.php |
| 20. Méthode de facturation | 20 | Oui | Confirmé dans le code. | src/Form/LocalBusinessType.php ; .env.dist |
| 30. Carte cadeau et titre-restaurant non cumulables | 30 | Oui | Confirmé dans le code. | src/Sylius/OrderProcessing/OrderPaymentProcessor.php |
| 30. Paygreen choisi par restaurant | 30 | Oui | Confirmé dans le code. | src/Payment/GatewayResolver.php ; src/Form/RestaurantType.php |
| 40. Un coursier peut fermer un incident | aucune | **Non** | Vrai par l'API seulement : aucun écran du site ni de l'application ne le lui propose. Omis (règle 4). « Voir et suivre les incidents » est retiré de la ligne Coursier pour la même raison. | src/Entity/Incident/Incident.php ; src/Security/IncidentVoter.php |
| 40. Coursier : démarrer, terminer… | 40 | Oui, avec la phrase imposée | Phrase de la partie 3 reprise telle quelle. **Rien n'est dit dans la page** sur la page du site qui ne vérifie pas l'affectation. | src/Entity/Task.php |
| 40. Prendre une tâche libre | 40 | Oui | Confirmé : seulement en scannant un colis. Même chose pour se désaffecter. | src/Controller/BarcodeController.php ; coopcycle-app : src/navigation/courier/barcode/Barcode.tsx |
| 40. Tâche d'une tournée non affectée automatiquement | 40 | Oui | Confirmé dans le code. | src/Entity/Listener/DeliveryListener.php |
| 40. Destinataire du SMS | 40 | Oui | Confirmé dans le code. | src/MessageHandler/Task/SendSms.php |
| 40. E-mail au store à la collecte | 40 | Oui | Confirmé dans le code. | src/MessageHandler/Task/SendEmail.php |
| 40. Motifs DB Schenker | 40 | Oui | Confirmé dans le code. | src/Action/Task/FailureReasons.php ; js/app/admin/incidents/ux-react-controllers/Incident/ActionBox/TransporterReport.tsx |
| 40. « Valider la tâche » aussi pour un régulateur | 40 | Oui | Confirmé dans le code. | js/app/components/ReportIncidentModalContent.js |
| 40. Adresse à plus de 50 km | 40 | Oui | Confirmé. L'adresse trouvée est gardée. | src/Transporter/ImportFromPoint.php |
| 40. FAQ : un incident ferme-t-il la tâche ? | 40 | Oui | Confirmé dans le code. | js/app/components/ReportIncidentModalContent.js |
| 40. FAQ : SMS | 40 | Oui | Confirmé dans le code. | src/MessageHandler/Task/SendSms.php |
| 50. Affectation par le scan | 50 (en bref) | Oui | Confirmé dans le code. | src/Controller/BarcodeController.php ; coopcycle-app : src/navigation/courier/barcode/Barcode.tsx |
| 50. Prendre une tâche libre | 50 | Oui | Confirmé dans le code. | src/Controller/BarcodeController.php ; coopcycle-app : src/navigation/courier/barcode/Barcode.tsx |
| 50. Store sans créneau : horaires libres | 50 | Oui | Confirmé dans le code. | js/app/components/delivery-form/components/task/TaskDateTime.tsx |
| 50. Droits du restaurateur | 50 (rôles) | Oui | Confirmé dans le code. | src/Form/Restaurant/FulfillmentMethodType.php |
| 50. Un coursier n'agit que sur ses tâches | 50 | Oui, avec la phrase imposée | Phrase de la partie 3 reprise telle quelle, sans ajout. | src/Entity/Task.php |
| 50. Optimisation : collecte retirée sans être comptée | 50 (règle, FAQ) | Oui | Confirmé dans le code. | src/Service/RouteOptimizer.php ; js/app/dashboard/components/TaskList.js |
| 50. Précommande désactivée | 50 | Oui | Confirmé dans le code. | src/Form/Type/AsapChoiceLoader.php |
| 50. Portée du délai de dispatch | 50 | Oui | Confirmé dans le code. | src/Utils/ShippingDateFilter.php |
| 50. Aucune plage au paiement | 50 | Oui | Confirmé. Le détail reste dans la page 10. | src/MessageHandler/Order/Command/CheckoutHandler.php |
| 50. Réglages du restaurant | 50 | Oui | Confirmé. La ligne est coupée en deux. | src/Form/Restaurant/FulfillmentMethodType.php |
| 50. Mode rush | 50, 01 | Oui | Confirmé dans le code. | src/MessageHandler/ResetRushModeHandler.php ; src/Utils/PreparationTimeCalculator.php |

## Partie 3 : les 13 incohérences

| Point | Pages modifiées | Appliqué | Raison | Source |
|---|---|---|---|---|
| 1. Recalcul quand un store modifie | 20, 40 | Oui | Traité avec la cause A. | voir A |
| 2. Ce que reçoit le restaurant | 20, 30 | Oui | Traité avec la cause D. | voir D |
| 3. Complément par carte | 30 | Oui | Traité avec la cause D. | voir D |
| 4. Quand le client est débité | 30 | Oui | Traité avec la cause C. | voir C |
| 5. Espèces d'un store | 30 | Oui | Traité avec I2. | voir I2 |
| 6. Plus de créneau au paiement | 50 | Oui | La page 50 dit maintenant « le paiement échoue », comme la page 10. | src/MessageHandler/Order/Command/CheckoutHandler.php |
| 7. Tâches terminées et annulation | 10 | Oui | Toutes les tâches sont annulées. | src/MessageHandler/Order/CancelTasks.php |
| 8. Qui affecte les tâches | 50, 40 | Oui | Le scan est cité dans les deux pages. | src/Controller/BarcodeController.php |
| 9. Portée du délai de dispatch | 50 | Oui | Limité à « dès que possible ». | src/Utils/ShippingDateFilter.php |
| 10. Droit du restaurateur | 50 | Oui | Aligné sur la page 10. | src/Form/Restaurant/FulfillmentMethodType.php |
| 11. Motif pour un échec | 01, 40 | Oui | Le motif se choisit en signalant un incident. En page 40, la liste passe de « Échec » à « Incidents ». | src/Form/TaskCompleteType.php |
| 12. Créneaux et restaurants | 01 | Oui | Les deux sens du mot sont expliqués. | src/Entity/TimeSlot.php ; src/Utils/OrderTimeHelper.php |
| 13. Restaurant débordé | 10, 50 | Oui | Les deux FAQ renvoient l'une à l'autre. | sans objet |

## Partie 4 : les 2 « Invérifiable »

| Point | Pages modifiées | Appliqué | Raison | Source |
|---|---|---|---|---|
| Durée de la réservation hors Stripe | aucune | Gardé tel quel | Consigne de l'arbitrage : la phrase dit déjà que cela dépend du prestataire ou de la banque. | eval/corrections-finale.md |
| Remplacer l'échec par un incident est voulu | aucune | Gardé tel quel | Consigne de l'arbitrage. La page cite déjà la demande d'origine. | issue coopcycle-app 1694 |

## Relecture des 6 pages à la suite

| Point | Pages modifiées | Appliqué | Raison | Source |
|---|---|---|---|---|
| Liste des motifs rangée sous « Échec », où aucun motif n'est demandé | 40 | Oui | Contradiction de plan. Liste déplacée sous « Incidents ». | src/Form/TaskCompleteType.php |
| Actions d'un incident selon le statut de la tâche | 40 | Oui | Tâche terminée : ni reprogrammer, ni annuler, ni corriger l'adresse. Tâche annulée : reprogrammer reste proposé. | js/app/admin/incidents/ux-react-controllers/Incident/ActionBox.tsx |
| Store : « marquer comme collectée ou remise » | 40 | Oui | Aucun écran trouvé. Signalé comme possible par l'API seulement (règle 4). | src/Entity/Delivery.php |
| Bouton d'optimisation visible par un régulateur | 50 | Oui | Le serveur le réserve à l'administrateur, et l'erreur ne s'affiche pas. | src/Entity/TaskList.php ; js/app/dashboard/components/TaskList.js |
| FAQ sur les tâches disparues après optimisation | 50 | Oui | Elle ignorait les collectes séparées de leur remise. | src/Service/RouteOptimizer.php |
| Listes « Sources » | toutes | Contrôlé par script | Tout fichier cité dans une page figure dans sa liste et existe. Quelques fichiers listés ne sont pas cités dans le texte : laissés. | sans objet |

## Ce qui reste non testé

- Tout a été vérifié par lecture du code. Aucun écran n'a été ouvert, aucun paiement n'a été essayé.
- La réponse exacte d'Edenred à une demande de débit après annulation (I1) reste à essayer.
