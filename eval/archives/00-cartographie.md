Document de travail obsolète, non vérifié : ne pas utiliser comme source.

# CoopCycle — Cartographie produit (étape 1)

> Document généré par lecture du code de `coopcycle-web`. Aucun code modifié. Les chemins sont relatifs à la racine du repo. Les affirmations marquées **(?)** sont déduites, pas vérifiées.

## 1. Vue d'ensemble

CoopCycle est une plateforme que chaque coopérative de coursiers à vélo installe pour sa ville (`README.md`). Elle gère :

- **Commande de repas** : un client commande chez un restaurant, un coursier livre.
- **Livraison de colis** ("last mile") pour des commerçants et entreprises, via des "stores" (`src/Entity/Store.php`).
- **Gestion de la flotte** : dispatch des courses, plannings, suivi, incidents.
- **Argent** : paiement en ligne, frais de livraison, commission de la coopérative, remboursements.

Chaque coopérative a sa propre instance. Le produit est un site web + une API ; les apps mobiles sont dans un autre repo.

## 2. Types d'utilisateurs

Rôles définis dans `config/packages/security.yaml` (l. 17-30) :

| Rôle technique | Qui | Ce qu'il peut faire (source) |
|---|---|---|
| Client (`ROLE_USER` / invité) | Client final | Commander, payer, suivre sa commande, laisser un pourboire (`src/Entity/Sylius/Order.php` : `/orders/{id}/tip`), voir ses commandes (`/me/orders`). Un invité peut commander sans compte (`src/Security/OrderActionsVoter.php`, cart session). |
| `ROLE_RESTAURANT` | Restaurateur | Gérer sa carte, ses horaires, accepter/refuser/retarder/préparer ses commandes (`OrderActionsVoter.php`), accès `/dashboard` (`security.yaml` l. 391). |
| `ROLE_STORE` | Commerçant/entreprise cliente de livraison | Créer des livraisons (unitaires, import fichier, multi-points), voir ses livraisons (`src/Entity/Delivery.php`, `src/Controller/Utils/StoreTrait.php`, `src/Entity/Store.php`). |
| `ROLE_COURIER` | Coursier | Voir sa tournée du jour (`/me/tasks/{date}` dans `src/Entity/TaskList.php`), démarrer/terminer/échouer une tâche (`src/Entity/Task.php` : `/tasks/{id}/start|done|failed`), se mettre en service (`/me/duty`, `src/Api/Resource/DutyStatus.php`), demander des congés (`src/Entity/HolidayRequest.php`). |
| `ROLE_DISPATCHER` | Régulateur | Hérite de coursier. Affecte les tâches, optimise les tournées, gère incidents, accepte/annule des commandes (`security.yaml` l. 23, `TaskList.php`, `OrderActionsVoter.php`). Accès `/admin`. |
| `ROLE_ADMIN` | Admin de la coopérative | Hérite de dispatcher. Réglages, tarifs, restaurants, utilisateurs, marketing, fidélité (`security.yaml` l. 396 `/admin/settings`, `src/Controller/Admin/`). |
| `ROLE_BUSINESS_ACCOUNT` | Compte entreprise (commande pour ses employés) | `src/Entity/BusinessAccount.php`, `src/Security/BusinessVoter.php`. **(?)** détail du parcours non lu. |
| `ROLE_LOOPEAT` | Opérateur contenants réutilisables | Rôle de base (`security.yaml` l. 22). **(?)** usage exact non vérifié. |
| Applications API (`ROLE_API_KEY`, `ROLE_OAUTH2_*`) | Systèmes tiers (caisses, TMS) | Accès machine à machine aux tâches, livraisons, commandes (`security.yaml` l. 26-30). |

## 3. Domaines fonctionnels

| Domaine | Description | Où vit la logique |
|---|---|---|
| **Commandes (repas)** | Panier → paiement → acceptation par le restaurant → préparation → livraison → clôture. | `src/Sylius/Order/`, `src/Entity/Sylius/Order.php`, `config/packages/winzou_state_machine.yaml`, `src/Domain/Order/`, `src/MessageHandler/Order/` |
| **Restaurants & catalogue** | Fiche restaurant, carte, options, allergènes, horaires, fermetures, temps de préparation, mode rush. | `src/Entity/LocalBusiness.php`, `src/Entity/Restaurant.php`, `src/Entity/Sylius/Product*.php`, `src/OpeningHours/`, `src/Entity/Restaurant/PreparationTimeRule.php`, `src/Entity/ClosingRule.php` |
| **Livraisons & tâches** | Une livraison = une collecte (PICKUP) + une remise (DROPOFF), ou multi-points. Chaque point est une "tâche". | `src/Entity/Delivery.php`, `src/Entity/Task.php`, `config/packages/workflow.yaml`, `src/Domain/Task/`, `src/Service/DeliveryManager.php`, `src/Service/TaskManager.php` |
| **Dispatch & tournées** | Affectation des tâches aux coursiers, ordre des arrêts, optimisation d'itinéraire, tournées pré-définies. | `src/Entity/TaskList.php`, `src/Entity/Tour.php`, `src/Service/TaskListManager.php`, `src/Service/RouteOptimizer.php`, `src/Vroom/`, `src/Service/Routing/`, `js/app/dashboard/` |
| **Tarification** | Prix de la livraison par règles (distance, poids, colis, zone, horaire…), matrices, suppléments manuels, prix arbitraire. | `src/Pricing/`, `src/Entity/Delivery/PricingRule*.php`, `src/Entity/Delivery/PricingMatrix.php`, `src/ExpressionLanguage/` |
| **Frais, commission & contrat** | Ce que le client paie, ce que le commerçant paie, commission plateforme. | `src/Sylius/OrderProcessing/OrderFeeProcessor.php`, `src/Entity/Contract.php` |
| **Paiements** | Autorisation à la commande, capture à la livraison, remboursements, espèces à la livraison, titres-restaurant, cartes cadeaux. | `src/Payment/`, `src/Sylius/Payment/`, `src/Service/StripeManager.php`, `src/MessageHandler/Order/CapturePayment.php`, `src/Entity/Refund.php` |
| **Promotions, fidélité, parrainage, cartes cadeaux** | Coupons, points gagnés par commande, récompenses, parrainage, cartes cadeaux. | `src/Sylius/Promotion/`, `src/Service/Loyalty/`, `src/Entity/Loyalty/`, `src/Service/Referral/`, `src/Entity/Referral/`, `src/Service/GiftCard/`, `src/Entity/GiftCard/` |
| **Créneaux horaires** | Fenêtres de livraison proposées pour les stores (time slots), délai d'engagement. | `src/Entity/TimeSlot.php`, `src/Service/TimeSlotManager.php`, `src/Entity/StoreTimeSlot.php` |
| **Zones & périmètre de livraison** | Zones géographiques, périmètre de livraison d'un restaurant par expression. | `src/Entity/Zone.php`, `src/Service/ZoneResolver.php`, `src/Entity/LocalBusiness/DeliveryPerimeterExpressionResolver.php`, `src/ExpressionLanguage/ZoneExpressionLanguageProvider.php` |
| **Planning des coursiers (shifts)** | Plannings, modèles, activités, congés, disponibilités, suivi du temps, paie. | `src/Entity/Shift*.php`, `src/Entity/HolidayRequest.php`, `src/Entity/AvailabilityRule.php`, `src/Service/ShiftManager.php`, `src/Controller/PayrollExportController.php`, `src/Controller/ShiftCalendarController.php` |
| **Incidents** | Signalement de problèmes sur une livraison (client absent, colis endommagé…), raisons d'échec. | `src/Entity/Incident/`, `src/Entity/Delivery/FailureReason*.php`, `src/Incident/` |
| **Facturation & exports** | Lignes de facture par organisation, avoirs, exports (dont Odoo), reçus. | `src/Api/State/InvoiceLineItem*.php`, `src/Api/State/CreateCreditNoteProcessor.php`, `src/Entity/Sylius/OrderReceipt*.php`, `src/Command/Export*.php`. Export Odoo : route `/invoice_line_items/export/odoo` (`src/Entity/Sylius/Order.php`). |
| **Marketing & CRM** | Campagnes e-mail, segmentation RFM, opt-in, suppressions. | `src/Entity/Marketing/`, `src/Service/Marketing/`, `src/Service/RfmSegmentCalculator.php`, `src/Controller/Admin/MarketingController.php`, `CustomerSegmentationController.php` |
| **Contenants réutilisables** | Consigne et retour d'emballages (Loopeat, "En boîte le plat"). | `src/LoopEat/`, `src/Entity/ReusablePackaging*.php`, `src/Service/` + `OrderFeeProcessor.php` |
| **Notifications** | E-mails, SMS, push mobile, notifications temps réel. | `src/Service/EmailManager.php`, `src/Service/SmsManager.php`, `src/Service/RemotePushNotificationManager.php`, `src/MessageHandler/*/SendEmail.php`, `src/Controller/CentrifugeController.php` |
| **Import & livraisons récurrentes** | Import de livraisons/tâches par fichier ; récurrences. | `src/Import/`, `src/Entity/Task/ImportQueue.php`, `src/Entity/Task/RecurrenceRule.php` |
| **Reporting** | Tableaux de bord analytiques. | `cube/`, `cube.js`, `clickhouse/`, `src/CubeJs/` **(?)** périmètre exact non lu |

## 4. Règles métier importantes

**Cycle de vie d'une commande** — `config/packages/winzou_state_machine.yaml`
- Statuts : panier → *nouvelle* → *acceptée* → *en préparation* → *prête* → *livrée* ; ou *refusée* / *annulée*.
- Seule une commande *nouvelle* peut être acceptée ou refusée.
- Une annulation est possible depuis nouvelle/acceptée/en préparation/prête/refusée.
- Une commande annulée peut être restaurée (retour à *acceptée*), **seulement** si elle avait été acceptée puis annulée — `src/Domain/Order/Workflow/Guard.php::isRestorable`.
- Une commande avec livraison ne peut passer à *livrée* que si la tâche de remise est terminée — `Guard.php::isFulfillable`. Les commandes à emporter ne sont pas soumises à cette condition.

**Qui peut agir sur une commande** — `src/Security/OrderActionsVoter.php`
- Accepter, refuser, retarder, préparer, annuler, restaurer : propriétaire du restaurant, dispatcher ou admin. **Le client n'a pas d'action d'annulation via l'API** (seul `edit` lui est réservé). Cela suggère que l'annulation client passe par le support ; à confirmer **(?)**.
- Raisons d'annulation prévues : client, rupture de stock, mode rush, client absent — `src/Sylius/Order/OrderInterface.php` l. 45-65.

**Acceptation automatique** — `src/MessageHandler/Order/AutoAcceptOrder.php` : si le restaurant a activé l'acceptation auto, ou est connecté à Zelty, la commande est acceptée dès sa création.

**Montant minimum de commande** — `src/Validator/Constraints/OrderValidator.php` : le total des articles doit atteindre le minimum du mode de retrait choisi (livraison ou à emporter) ; le mode doit être activé ; un produit désactivé dans le panier bloque la commande.

**Calcul du prix de livraison (hors repas)** — `src/Pricing/PricingManager.php`, `PriceCalculationVisitor.php`
- Un *jeu de règles* (`PricingRuleSet`) liste des règles ordonnées, chacune avec une condition et un prix (`src/Entity/Delivery/PricingRule.php`).
- Une règle s'applique soit à la livraison entière, soit à chaque point (`TARGET_DELIVERY` / `TARGET_TASK`).
- Formes de prix : fixe, pourcentage, par palier de distance (`price_range`), par colis (`price_per_package`) — `src/Pricing/PriceExpressionParser.php`.
- Aucun jeu de règles configuré → prix **0**. Règles configurées mais aucune ne correspond → prix **inconnu (null)** — `PricingManager::getPrice`.
- Commande dont le prix n'a pas pu être calculé : prix provisoire 0 et un **incident** pour revue par un dispatcher — `src/Pricing/PriceReviewIncidents.php`.
- Prix arbitraire et suppléments manuels possibles — `src/Entity/Sylius/ArbitraryPrice.php`, `src/Pricing/ManualSupplement.php`.

**Frais de livraison et commission (repas)** — `src/Sylius/OrderProcessing/OrderFeeProcessor.php`, `src/Entity/Contract.php`
- Le contrat de chaque restaurant définit : montant payé par le client, prix de livraison facturé au restaurant (fixes ou variables selon règles), taux de commission (`feeRate`, `takeAwayFeeRate`), qui supporte les frais Stripe.
- Frais de plateforme = (total articles × taux de commission) + montant de livraison côté commerçant, jamais négatif (ligne « HOTFIX »).
- Le pourboire est ajouté au montant reversé à la livraison (coursier) pour les commandes livrées ; pas pour l'emporter.
- Les promotions réduisent la commission, sauf si la promotion est configurée avec `decrase_platform_fee = false`.
- Frais de contenants réutilisables Loopeat ajoutés aux frais de plateforme.
- Si le calcul variable échoue, retour au prix fixe du contrat.

**Paiement** — `src/MessageHandler/Order/CapturePayment.php`
- Le paiement en ligne est **autorisé** à la commande et **capturé** (débité) quand la commande est livrée.
- Annulation : pas de capture, **sauf** si la raison est « client absent » (no-show) : le client est alors débité.

**Livraison / tâches** — `config/packages/workflow.yaml`
- États d'une tâche : À faire → En cours → Fait / Échoué / Annulé. On peut passer directement de « À faire » à « Fait ».
- Un coursier ne peut modifier que les tâches qui lui sont assignées — `src/Entity/Task.php` (security l. 80-126).
- Rayon de détection d'arrivée près du point de remise : **300 m** — `src/Entity/Task.php::GEOFENCING_RADIUS`, `src/Service/Geofencing.php`.
- Annuler des tâches d'une livraison colis déclenche recalcul du trajet et éventuellement du prix ; **impossible** de n'annuler que des tâches d'une commande repas (seule la commande entière) — `src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php`.

**Mode rush** — `src/Entity/LocalBusiness.php` (états normal / rush / pledge), `src/MessageHandler/ResetRushModeHandler.php` : un restaurant peut passer en « rush » ; un traitement remet tous les restaurants à « normal » **(?)** déclencheur (planifié) non vérifié.

**Fidélité** — `src/Service/Loyalty/LoyaltyPointsManager.php`
- Points = total des articles après remises sur la commande (hors livraison) × points par unité monétaire (défaut **1**), partie entière. Validité par défaut **365 jours**. Réglable via paramètres.
- Une commande ne crédite qu'une fois ; points crédités à la livraison (`src/MessageHandler/Loyalty/OnOrderFulfilled.php`).
- Échange de points contre récompense refusé si solde insuffisant.

**Parrainage** — `src/Service/Referral/ReferralManager.php` : un client = un code ; on ne peut être parrainé qu'une fois ; auto-parrainage bloqué (même boîte mail, alias `+`). Statuts : en attente, complété, expiré (`src/Entity/Referral/Referral.php`). Récompense versée à la livraison (`src/MessageHandler/Referral/OnOrderFulfilled.php`). **(?)** montant/niveaux non lus (`ReferralLevelResolver.php`).

## 5. Intégrations externes

| Domaine | Service | Source |
|---|---|---|
| Paiement | Stripe (principal, Connect pour restaurants), MercadoPago, Pawapay, Paygreen | `src/Payment/Gateway/`, `src/Entity/RestaurantStripeAccount.php` |
| Titres-restaurant | Edenred | `src/Edenred/`, `src/Payment/Gateway/Edenred.php` |
| Contenants | Loopeat | `src/LoopEat/` |
| Cartes / itinéraires | OSRM, Valhalla (avec repli), Vroom (optimisation), Google (géocodage/clé) | `src/Service/Routing/`, `src/Vroom/`, `src/Geocoder/` |
| Recherche | Typesense | `src/Typesense/`, `config/packages/acseo_typesense.yaml` |
| E-mails | Postmark (marketing/suppressions), Mjml (gabarits), Mailjet | `src/Service/Marketing/PostmarkClient.php`, `src/Mjml/` |
| SMS | Mailjet | `src/Service/SmsManager.php` |
| Push mobile | Firebase | `config/packages/kreait_firebase.yaml`, `src/Service/RemotePushNotification*.php` |
| Temps réel | Centrifugo | `src/Controller/CentrifugeController.php`, `src/Message/PublishToCentrifugo.php` |
| Position / géorepérage | Tile38 | `src/Service/Tile38Helper.php`, `src/Service/Geofencing.php` |
| Caisses / ERP | Zelty (catalogue + commandes) | `src/Integration/Zelty/`, `docs/ZELTY.md` |
| Transporteurs/partenaires | Woopit, Urbantz, Cyke, RDC, Vytal, Shopify | `src/Entity/Woopit/`, `docs/WOOP.MD`, `src/Entity/Urbantz/`, `src/Cyke/`, `src/Integration/Rdc/`, `src/Vytal/`, `src/Entity/Shopify/`, `src/Controller/ShopifyController.php` **(?)** rôle précis de Vytal, Urbantz, Cyke non lu |
| Compta | Odoo (export) | `src/Entity/Sylius/Order.php` (`/invoice_line_items/export/odoo`) |
| Images | Unsplash, Pixabay | `src/Unsplash/`, `src/Pixabay/` |
| Suivi d'erreurs | Sentry, Datadog | `config/packages/sentry.yaml`, `js/app/datadog.ts` |

## 6. Purement technique — à exclure de la doc

`docker/`, `docker-compose*.yml`, `Makefile`, `webpack*.js`, `babel.config.js`, `tsconfig.json`, `eslint.config.js`, `jest.config.js`, `phpstan*`, `rector.php`, `composer.*`, `package*.json`, `symfony.lock`, `migrations/`, `tests/`, `features/`, `cypress/`, `.github/`, `var/`, `bin/`, `src/Command/` (sauf export), `src/Doctrine/`, `src/DependencyInjection/`, `src/Annotation/`, `src/Serializer/`, `src/Twig/`, `src/Messenger/`, `src/Log/`, `src/Monolog/`, `src/Kernel.php`, `src/Alice/`, `src/Faker/`, `src/Fixtures/`, `fixtures/`, `config/` (hors lecture des règles), `src/Controller/StorybookController.php`, `SitemapController.php`, `AssetsController.php`, `js/app/*/__tests__`, `recommender/` et `shopify-gateway/` (services annexes). `translations/` : utile seulement comme source des libellés visibles.

## 7. Zones d'incertitude

- **Annulation côté client** : aucune règle d'annulation par le client n'a été trouvée ; les politiques de remboursement sont dans `RefundTrait.php`, `CreatePaymentRefundProcessor.php` (lus en surface). Parties prenantes support à interroger.
- **Pas de délai ni pénalité d'annulation** trouvés dans le code lu ; ils pourraient être dans les paramètres (`src/Entity/Setting.php`, `src/Service/SettingsManager.php`), non explorés.
- **Créneaux** : `TimeSlotManager` et le timing des commandes (`src/Service/TimingRegistry.php`, `src/OpeningHours/`) n'ont pas été lus en détail ; règles de délai non documentées ici.
- **Algorithme de dispatch automatique** : on voit Vroom et `RouteOptimizer`, mais pas si l'affectation est automatique ou manuelle ; l'interface de dispatch est en JS (`js/app/dashboard/`), non lue.
- **TVA / taxes** : `src/Sylius/Taxation/` non lu.
- **Rémunération des coursiers** : pas de règle explicite trouvée hors pourboire et shifts/paie (`PayrollExportController.php`).
- **Configuration par instance** : beaucoup de comportements dépendent de réglages admin par coopérative (settings, contrats) ; les valeurs réelles ne sont pas dans le code.
- **Rôles** : `ROLE_LOOPEAT`, `ROLE_BUSINESS_ACCOUNT` et le rôle exact des comptes entreprise à confirmer.
- Je n'ai pas exécuté l'application ; tout vient de la lecture statique.

## 8. Fonctionnalités à interaction principalement mobile (repo `coopcycle/coopcycle-app`)

Déduit des points d'API réservés aux rôles et usages terrain ; **(?)** je n'ai pas vu le repo mobile.

| Fonctionnalité | Indice dans ce repo | App probable |
|---|---|---|
| Tournée du jour, liste de tâches | `/me/tasks/{date}` (`src/Entity/TaskList.php`) | Coursier |
| Démarrer / terminer / échouer une tâche, preuve de livraison (photo, signature), raison d'échec | `/tasks/{id}/start|done|failed`, `/tasks/images`, `src/Entity/TaskImage.php`, `src/Entity/Delivery/FailureReason.php` | Coursier |
| Scan de code-barres colis | `src/Controller/BarcodeController.php`, `src/EventSubscriber/BarcodeUtilsSubscriber.php` | Coursier **(?)** |
| Mise en service / hors service, position GPS | `/me/duty`, `src/Message/UpdateLocation.php`, `src/Entity/TrackingPosition.php`, `src/Entity/DutySession.php` | Coursier |
| Appel/SMS client depuis une tâche | **(?)** non vérifié | Coursier |
| Déclaration d'incident | `src/Entity/Incident/Incident.php` | Coursier |
| Demande de congés, disponibilités, shifts ouverts | `HolidayRequest.php` (rôle coursier), `src/Api/State/OpenShiftsProvider.php`, `MyShiftsProvider.php`, `MyAvailabilityRulesProvider.php` | Coursier |
| Notifications push | `src/Entity/RemotePushToken.php`, `src/Api/State/RemotePushTokenProcessor.php` | Les trois apps |
| Gestion des commandes entrantes (accepter, refuser, retarder, prêt) | `/orders/{id}/accept|refuse|delay|start_preparing|finish_preparing` (`Order.php`) | Restaurant |
| Mettre en pause / mode rush, activer-désactiver un produit | `LocalBusiness::STATE_RUSH`, `src/Api/State/DisableProductProcessor.php` | Restaurant **(?)** |
| Commander, payer par carte, pourboire, suivi en direct | `/orders/{id}/pay|tip|centrifugo`, `/me/orders`, `/me/stripe-payment-methods` | Client |
| Panier invité, parcours de commande | `src/Api/State/CartSessionProcessor.php`, `CartItemProcessor.php` | Client |
| Recherche de restaurants, filtres | `ShopCollectionProcessor.php`, `ShopFiltersProvider.php`, `ShopCuisinesProvider.php` | Client |

Ces fonctionnalités ont aussi en général une version web (`/dashboard`, `/admin`, pages publiques). Pour le détail des écrans mobiles, il faudra lire `coopcycle-app`.
