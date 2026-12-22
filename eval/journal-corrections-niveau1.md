# Journal des corrections du niveau 1

- Entrée : `eval/corrections-niveau1.md` (sections A, B, C ; section D ignorée). Aucun autre fichier de `eval/` n'a été ouvert.
- Code lu : commit a55369a68 du 2026-12-22 (code identique à f54da230c du 2026-12-17, seuls des documents ont changé entre les deux).
- Doc officielle lue : `../coopcycle-docs`, commit e3dcfe7 du 2026-12-08.
- Vérification par lecture du code et de la doc uniquement : aucun test lancé, aucune instance ouverte.
- Codes : A, B, C = points du fichier de corrections (numérotés dans l'ordre pour C) ; NV = encadré « Non vérifié » ; E = écart entre code et doc officielle ; S = découverte en plus.

## Section A

| Point | Page | Statut | Raison | Source |
|---|---|---|---|---|
| A1 | 10, 30 | Appliqué | « Environ une semaine » retiré : ce commentaire parle des paiements abandonnés. La durée de 7 jours est écrite pour Stripe seulement, car la doc officielle la donne. | src/Service/StripeManager.php, src/MessageHandler/Order/Command/CheckoutHandler.php ; https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/#-planning |
| A2 | 20, 01, 40, 50 | Appliqué | Sans jeu de règles : 0 € et aucun incident. Aussi corrigé dans les pages 40 et 50, qui disaient le contraire ou restaient floues. Le libellé réellement affiché en français est « Contactez-nous pour plus de détails », pas « prix manquant ». | src/Pricing/PricingManager.php, src/Pricing/PriceReviewIncidents.php, translations/messages.fr.yml |
| A3 | 30, 01 | Appliqué | Avoir créé sans règle client : utilisable une fois par chaque client, même restaurant, sans limite totale ni expiration. | src/Api/State/CreateCreditNoteProcessor.php |
| A4 | 30, 01, 10 | Appliqué | Débit immédiat si la carte refuse le débit différé. Page 10 ajoutée pour rester cohérente (« la carte n'est pas débitée »). | src/Service/MercadopagoManager.php |
| A5 | 30, 01, 10 | Appliqué | Quatre titres, encaissés par le restaurant. Précision ajoutée : l'annulation automatique n'existe que pour Edenred. | src/Sylius/Payment/MealVoucherPaymentMethods.php, src/Payment/GatewayResolver.php, src/MessageHandler/Order/CancelEdenredTransaction.php, src/Service/PaygreenManager.php |

## Section B

| Point | Page | Statut | Raison | Source |
|---|---|---|---|---|
| B1 | 50 | Amélioration appliquée | Temps de préparation par défaut ajoutés, normal et rush. Affirmation existante inchangée. | config/services.yaml |
| B2 | 30 | Amélioration appliquée | L'encadré devient une règle : le paiement reste « débité » après remboursement. | src/MessageHandler/Order/Command/RefundHandler.php ; https://docs.coopcycle.org/en/food-tech/refunds/ |
| B3 | 50 | Non modifié | La doc a raison. La phrase sur le délai de dispatch est intacte ; voir S3 pour une précision ajoutée à côté. | config/packages/security.yaml, src/Controller/AdminController.php |

## Section C

| Point | Page | Statut | Raison | Source |
|---|---|---|---|---|
| C1 Commande en invité | 01, 10 | Appliqué | Confirmé : réglage à activer, non proposé si les espèces sont activées pour toute l'installation. | src/Form/SettingsType.php, src/Controller/OrderController.php |
| C2 Affectation à deux coursiers | 01, 50 | Appliqué | Confirmé pour le menu « Assigner la tâche ». Dans les autres cas, toute la livraison suit. | js/app/dashboard/components/context-menus/TasksContextMenu.js, js/app/dashboard/redux/handleDrag.js, src/Action/Task/AssignTrait.php ; https://docs.coopcycle.org/en/app/dispatcher/ |
| C3 Part de la coopérative | 01, 20 | Appliqué | Confirmé. La page 20 avait déjà le détail ; « En bref » ajusté. | src/Sylius/OrderProcessing/OrderFeeProcessor.php |
| C4 Contrat | 01 | Appliqué | Confirmé : deux taux, montants fixes ou par règles. | src/Entity/Contract.php, src/Form/ContractType.php |
| C5 Jeu de règles et contrats | 01 | Appliqué | Confirmé, et aussi pour les formulaires publics. | src/Entity/Contract.php, src/Entity/DeliveryForm.php |
| C6 Créneaux et formulaires publics | 01 | Appliqué | Confirmé. | src/Entity/DeliveryForm.php |
| C7 Livraisons récurrentes | 01, 50 | Appliqué | Confirmé : création à l'ouverture du dispatch sur la date (jour même ou futur), pause, dates de début et de fin. | js/app/dashboard/components/RightPanel.js, src/Entity/Task/RecurrenceRule.php |
| C8 Motifs d'échec | 01 | Appliqué | Confirmé. Le second motif s'affiche « prix à revoir ». La page 40 avait déjà la liste personnalisable. | src/Action/Task/FailureReasons.php, src/Resources/config/failure_reasons.yml |
| C9 Incidents automatiques et réouverture | 01, 40 | Appliqué | Confirmé : deux cas de création automatique, réouverture possible. | src/Pricing/PriceReviewIncidents.php, src/Transporter/ImportFromPoint.php, js/app/admin/incidents/ux-react-controllers/Incident/IncidentHeader.tsx |
| C10 Paiement à la livraison | 01, 30 | Appliqué | Confirmé. La règle de la page 30 était aussi incomplète : elle ne valait que si les espèces ne sont pas activées pour toute l'installation. | src/Form/Checkout/CheckoutPaymentType.php, src/Entity/Sylius/Order.php, translations/messages.fr.yml |
| C11 Carte cadeau | 01 | Appliqué | Confirmé. | src/Service/GiftCard/GiftCardManager.php |
| C12 Commande gratuite sans créneau | 10 | Appliqué | Confirmé au moment du paiement. L'écran peut signaler l'absence de créneau avant. | src/MessageHandler/Order/Command/CheckoutHandler.php, src/Validator/Constraints/ShippingTimeRangeValidator.php |
| C13 Contenants réutilisables | 20 | Appliqué | Ils entrent dans le total du client (consigne ou frais Loopeat), sauf multi-restaurants. | src/Sylius/OrderProcessing/OrderDepositRefundProcessor.php |
| C14 Promotions | 20 | Appliqué en partie | Vrai pour les promotions créées depuis la fiche d'un restaurant. Faux pour les avoirs et les promotions sans ce réglage : la coopérative les supporte par défaut. | src/Form/Sylius/Promotion/RestaurantPromotionType.php, src/Sylius/OrderProcessing/OrderFeeProcessor.php |
| C15 Palier | 20 | Appliqué | Confirmé : au seuil exact, la règle vaut 0. | src/ExpressionLanguage/PriceRangeExpressionLanguageProvider.php |
| C16 Notification à 300 m | 40 | Appliqué | Confirmé. Seuls « toujours affectée » et « pas de SMS » manquaient. | src/Command/GeofencingCommand.php |
| C17 Tâche réaffectée seulement par un régulateur | 40, 50 | Non appliqué | Inexact : un coursier peut prendre une tâche déjà affectée en scannant le code du colis. La page 50 le dit déjà. | src/Action/Task/AssignTrait.php |
| C18 Correction d'adresse et prix | 40 | Appliqué | Confirmé. La règle était juste ; la question fréquente était incomplète. | src/Action/Incident/IncidentAction.php |
| C19 Limite de commandes | 50 | Appliqué | Confirmé, mais seulement en mode « dès que possible » et pour un seul restaurant. | src/Utils/OrdersRateLimit.php, src/Utils/ShippingDateFilter.php, src/Utils/OrderTimeHelper.php |

## Encadrés « Non vérifié »

« Résolu par le code » : la doc officielle ne répond pas, mais le code suffit. L'encadré a été remplacé par la règle, sans lien.

| Point | Page | Statut | Raison | Source |
|---|---|---|---|---|
| NV1 Réservation après annulation | 10 | Appliqué | Voir A1. | https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/#-planning |
| NV2 Titres-restaurant et « non présenté » : voulu ou non ? | 10 | Non appliqué | La doc officielle n'en parle pas. Encadré gardé. | — |
| NV3 Statut du paiement après un refus | 10 | Non appliqué | La doc officielle n'en parle pas. Encadré gardé. | — |
| NV4 Restauration après expiration | 10 | Appliqué | 7 jours avec Stripe ; ensuite rien n'est débité et le paiement s'affiche quand même « débité ». | src/Service/StripeManager.php, src/MessageHandler/Order/UpdateState.php ; même page officielle que NV1 |
| NV5 Annuler une seule tâche d'un repas | 10 | Appliqué en partie | Résolu par le code : le menu le permet. Ce que voit le client reste dans un encadré. | js/app/dashboard/components/context-menus/TasksContextMenu.js |
| NV6 Reversement du pourboire au coursier | 20 | Non appliqué | La doc officielle n'en parle pas. Encadré gardé. | — |
| NV7 TVA | 20 | Appliqué | Règles écrites pour les produits, les frais de livraison, les incidents et l'export Odoo. | src/Sylius/OrderProcessing/OrderTaxesProcessor.php ; https://docs.coopcycle.org/en/admin/invoicing/ |
| NV8 Méthode de facturation | 20 | Appliqué | Résolu par le code : simple colonne d'export, aucun effet trouvé sur les prix. | src/Utils/RestaurantStats.php |
| NV9 Restaurant sans compte de paiement | 30 | Non appliqué | La doc officielle explique comment créer le compte, pas comment payer un restaurant qui n'en a pas. Encadré gardé. | https://docs.coopcycle.org/en/food-tech/restaurants/creating-a-restaurant/ |
| NV10 Réservation après annulation | 30 | Appliqué | Voir A1. | Même page officielle que NV1 |
| NV11 Facturation des stores | 30 | Appliqué | Étapes et précautions écrites. | https://docs.coopcycle.org/en/admin/invoicing/ ; src/Api/State/InvoiceLineItemsProvider.php |
| NV12 Qui supporte un remboursement classique | 30 | Appliqué | Compte utilisé selon le contrat, et dettes entre coopérative et restaurant. | https://docs.coopcycle.org/en/food-tech/refunds/ ; src/Service/StripeManager.php |
| NV13 Statut après remboursement | 30 | Appliqué | Voir B2. | src/MessageHandler/Order/Command/RefundHandler.php |
| NV14 Échec et incident | 40 | Appliqué en partie | Règle écrite d'après le code. Réserve gardée : la doc officielle décrit un même geste pour l'échec et l'incident dans l'application. | src/MessageHandler/Task/Command/MarkAsFailedHandler.php ; https://docs.coopcycle.org/en/app/courier/ ; https://docs.coopcycle.org/en/admin/Incidents/ |
| NV15 Photo, signature, scan | 40 | Appliqué en partie | Photo et signature décrites par la doc officielle. Le scan ne l'est pas : encadré réduit. | https://docs.coopcycle.org/en/app/courier/ |
| NV16 Panne de l'optimisation | 50 | Appliqué | Résolu par le code : aucun message, liste inchangée, chargement qui reste affiché. | js/app/dashboard/redux/actions.js, js/app/dashboard/redux/uiReducers.js |
| NV17 Création des récurrences | 50 | Appliqué | Voir C7 ; aucune tâche planifiée. | src/Scheduler/BaseProvider.php ; https://docs.coopcycle.org/en/package-delivery/local-commerce/recurrence-rules/ |
| NV18 Fermetures exceptionnelles et stores | 50 | Appliqué | Résolu par le code : aucune fermeture n'est transmise, ni à l'affichage ni au contrôle. | src/Service/TimeSlotManager.php, src/Form/Type/TimeSlotChoiceType.php |

`00-cartographie.md` contient trois mentions « (?) non vérifié », mais aucun encadré : page non traitée, non modifiée.

## Écarts avec la doc officielle (le code est suivi)

| Point | Page | Statut | Écart | Source |
|---|---|---|---|---|
| E1 | 10 | Ligne ajoutée | Doc officielle : le client peut annuler. Code : non. | src/Security/OrderActionsVoter.php ; https://docs.coopcycle.org/en/food-tech/orders/ |
| E2 | 30 | Ligne ajoutée | Doc officielle : remboursement toujours pris sur le compte du restaurant. Code : selon le contrat. | src/Service/StripeManager.php ; https://docs.coopcycle.org/en/food-tech/refunds/ |
| E3 | 40 | Ligne ajoutée | Doc officielle : un incident ne change pas le prix. Code : si. | src/Action/Incident/IncidentAction.php ; https://docs.coopcycle.org/en/admin/Incidents/ |
| E4 | 50 | Ligne ajoutée | Doc officielle : récurrences créées automatiquement, pause par astuce de saisie. Code : à l'ouverture du dispatch, avec un bouton de pause. | js/app/dashboard/components/RightPanel.js, src/Controller/Utils/StoreTrait.php ; https://docs.coopcycle.org/en/package-delivery/local-commerce/recurrence-rules/ |
| E5 | 50 | Ligne ajoutée | Doc officielle : délai de prévenance « bientôt disponible ». Code : il existe. | src/Form/TimeSlotType.php ; https://docs.coopcycle.org/en/web/admin/deliveries/timeslots/ |
| E6 | 50 | Ligne ajoutée | Doc officielle : rush de +10 ou +25 min selon la page. Code : 20, 30 ou 45 min au total par défaut. | config/services.yaml ; https://docs.coopcycle.org/en/app/restaurant/ ; https://docs.coopcycle.org/en/web/admin/foodtech_dashboard/ |

## Découvertes en plus

Ces points n'étaient pas demandés. Ils changent une réponse sur l'argent ou les créneaux, donc ils sont dans les pages.

| Point | Page | Statut | Constat | Source |
|---|---|---|---|---|
| S1 | 30 | Ajouté | Le remboursement Mercado Pago n'est pas développé : la demande échoue. | src/Payment/Gateway/MercadoPago.php |
| S2 | 30 | Ajouté en « Non vérifié » | La demande de débit envoyée à Mercado Pago semble inversée : débit immédiat quand la carte accepte le débit différé. À faire confirmer par un développeur. | src/Service/MercadopagoManager.php (ligne 86) |
| S3 | 50 | Ajouté | En créneaux fixes, la préparation, le délai de dispatch et la limite de commandes ne retirent aucune plage. | src/Utils/OrderTimeHelper.php |
| S4 | 30 | Ajouté | Complément carte d'un titre-restaurant : si la coopérative paie les frais de paiement, il reste sur son compte, sans transfert automatique au restaurant. | src/Service/StripeManager.php |
| S5 | 30 | Ajouté | Si le débit final échoue, le paiement s'affiche quand même « débité ». | src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php |
