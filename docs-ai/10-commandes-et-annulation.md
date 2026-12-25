# Commandes et annulation

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Une commande de repas est nouvelle, puis acceptée, puis terminée. Entre les deux, elle peut aussi passer « en préparation » et « prête ». Le restaurant, un régulateur ou un administrateur peut la refuser, l'annuler ou la retarder. Le client ne peut pas annuler lui-même.
À l'annulation, la carte du client n'est pas débitée, sauf si la commande à emporter est annulée parce que le client ne s'est pas présenté, ou si le client avait déjà été débité à la commande (c'est en pratique toujours le cas avec Mercado Pago et Pawapay) (src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php).

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Client (avec un compte, ou en invité si la coopérative l'autorise) | Composer et payer sa commande, la consulter. Il n'a aucune action d'annulation, de refus ou de retard (src/Security/OrderActionsVoter.php). |
| Restaurateur | Sur les commandes de son restaurant : accepter, refuser, retarder, marquer terminée (à emporter), annuler. Exception : les commandes multi-restaurants (voir « Acceptation » plus bas). Passer « en préparation » puis « prête » se fait dans l'application du restaurant, seulement si l'acceptation automatique est activée pour ce restaurant. Restaurer se fait sur le site (src/Security/OrderActionsVoter.php, js/app/foodtech/dashboard/components/ModalContent.js ; coopcycle-app : src/navigation/restaurant/components/OrderListItem.tsx, src/redux/Restaurant/selectors.ts). |
| Régulateur, administrateur | Les mêmes actions, sur toutes les commandes de l'instance (src/Security/OrderActionsVoter.php). Exceptions : un régulateur n'a pas de bouton pour passer une commande « en préparation » ou « prête », ni pour retarder une commande à emporter, car l'espace restaurant de l'application est réservé aux restaurateurs et aux administrateurs (coopcycle-app : src/redux/App/selectors.ts). Pour les commandes multi-restaurants, voir « Acceptation » plus bas. |
| Logiciel de caisse connecté | Par l'API : voir et accepter les commandes de son propre restaurant, et rien d'autre. Il n'a pas accès aux commandes multi-restaurants. La caisse Zelty a sa propre liaison : elle peut aussi passer une commande « en préparation » puis « prête », et activer ou désactiver des produits (src/Integration/Zelty/ZeltyOrderStatusWebhookProcessor.php, src/Integration/Zelty/ZeltyDishWebhookProcessor.php). Un logiciel qui a reçu un accès plus large voit toutes les commandes de l'instance, sans pouvoir agir dessus (src/Security/OrderActionsVoter.php, src/Entity/Sylius/Order.php). |
| Store (livraison de colis) | Modifier ou annuler sa livraison tant qu'aucun coursier n'y est affecté (exceptions pour des services reliés : voir « Livraisons de colis (stores) ») (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php). |

## Comment ça marche

1. **Panier.** Avant le paiement, le logiciel fait plusieurs contrôles. Le mode choisi (livraison ou à emporter) doit être activé. Le total des produits doit atteindre le minimum de ce mode. Aucun produit du panier ne doit être désactivé. Pour une livraison, l'adresse doit être renseignée et dans la zone du restaurant. Exception : ce contrôle ne s'applique pas à une commande passée avec un compte entreprise (src/Validator/Constraints/ShippingAddressValidator.php). Le créneau choisi ne doit pas avoir commencé ni, en mode « dès que possible », être devenu indisponible (le mode lu est celui de la livraison, même pour une commande à emporter). Pour une commande multi-restaurants, le logiciel vérifie seulement que le créneau choisi n'a pas commencé. Un panier qui contient par erreur plusieurs lignes de frais de livraison est aussi bloqué (src/Validator/Constraints/OrderValidator.php, src/Validator/Constraints/ShippingTimeRangeValidator.php).
2. **Paiement.** Si le client a choisi « dès que possible », le premier créneau disponible est réservé au moment où la commande est validée. S'il n'en reste aucun, le paiement est en principe refusé, mais l'argent peut déjà être bloqué ou pris (voir la page Dispatch et créneaux). Ce refus ne s'applique pas à une commande gratuite (total nul), mais l'écran de commande peut signaler plus tôt l'absence de créneau (src/MessageHandler/Order/Command/CheckoutHandler.php, src/Validator/Constraints/ShippingTimeRangeValidator.php). Voir la page Paiement et remboursement.
3. **Commande nouvelle.** Le client reçoit un e-mail de confirmation. Les restaurateurs reçoivent aussi un e-mail, sauf pour une commande multi-restaurants : ils le reçoivent alors à l'acceptation. L'administrateur reçoit un e-mail si cette notification est activée (src/MessageHandler/Order/SendEmail.php).
4. **Acceptation.** Le restaurateur ou un régulateur accepte la commande. **Commande multi-restaurants, non vérifié car nécessitant un test :** d'après le code, l'ouvrir sur le tableau de bord du site provoque une erreur. On ne peut donc pas y agir (accepter, refuser, annuler, terminer, restaurer). C'est un administrateur qui l'accepte, la refuse ou l'annule, depuis la page de la commande. Les restaurants ne sont prévenus qu'à l'acceptation. Mais ils peuvent déjà la voir dans leur liste, et l'accepter avec la flèche de l'application (js/app/foodtech/dashboard/components/ModalContent.js, src/Form/OrderType.php, src/Entity/Sylius/OrderRepository.php ; coopcycle-app : src/navigation/restaurant/components/OrderListItem.tsx). Une commande d'un seul restaurant est acceptée automatiquement si le restaurant a l'option « acceptation automatique » ou s'il est relié à la caisse Zelty. Une commande multi-restaurants n'est jamais acceptée automatiquement (src/MessageHandler/Order/AutoAcceptOrder.php). L'acceptation est bloquée si le stock de contenants réutilisables Loopeat est insuffisant (src/MessageHandler/Order/Command/AcceptOrderHandler.php). Le client reçoit un e-mail (src/MessageHandler/Order/SendEmail.php).
5. **Création de la livraison.** À l'acceptation, et seulement pour une commande livrée, le logiciel crée une tâche de collecte au restaurant et une tâche de remise chez le client. Rien n'est créé pour une commande à emporter (src/MessageHandler/Order/CreateTasks.php).
6. **Préparation.** Si l'acceptation automatique est activée pour lui, le restaurant peut indiquer dans son application « en préparation » puis « prête ». Sinon, l'application ne propose pas ces étapes. La caisse Zelty, elle, les envoie elle-même (coopcycle-app : src/navigation/restaurant/components/OrderListItem.tsx, src/redux/Restaurant/selectors.ts ; src/Integration/Zelty/ZeltyOrderStatusWebhookProcessor.php). Ces étapes sont facultatives : une commande peut être terminée sans elles. Le logiciel accepte aussi le passage direct d'« acceptée » à « prête », mais aucun écran ne le propose : seuls la caisse Zelty ou un appel à l'API le peuvent (config/packages/winzou_state_machine.yaml, src/Integration/Zelty/ZeltyOrderStatusWebhookProcessor.php).
7. **Fin.** Pour une commande livrée, elle passe à « terminée » automatiquement quand le coursier termine la tâche de remise. Le paiement est alors débité, sauf avec Mercado Pago ou Pawapay, où le client est en pratique débité dès la commande (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php). Pour une commande à emporter, c'est le restaurant ou un régulateur qui la marque terminée (sauf commande multi-restaurants : voir « Les motifs d'annulation »).

## Règles et cas particuliers

**Quand peut-on annuler ?**
- Une commande peut être annulée si elle est nouvelle, acceptée, en préparation, prête ou refusée. Une commande terminée ne peut plus être annulée (config/packages/winzou_state_machine.yaml, src/MessageHandler/Order/Command/CancelOrderHandler.php).
- **Écart avec la doc officielle :** elle indique qu'une commande peut être annulée par le client ([Orders](https://docs.coopcycle.org/en/food-tech/orders/)). Le logiciel ne lui donne pas cette action (src/Security/OrderActionsVoter.php).
- Une commande ne peut être refusée que si elle est encore « nouvelle ». Une fois acceptée, il faut l'annuler (config/packages/winzou_state_machine.yaml). À l'inverse, pour arrêter une commande « nouvelle », le tableau de bord et l'application du restaurant proposent de la refuser, pas de l'annuler (js/app/foodtech/dashboard/components/ModalContent.js).
- Un repas livré ne peut passer à « terminée » que si la tâche de remise est terminée. Cette condition ne s'applique ni aux commandes à emporter, ni aux livraisons de colis : un administrateur peut terminer lui-même une livraison de colis depuis la page de la commande (src/Domain/Order/Workflow/Guard.php, src/Form/OrderType.php, src/Controller/AdminController.php).
- Aucun délai ni frais d'annulation n'existe dans le logiciel. Annuler est possible à tout moment tant que la commande n'est pas terminée (src/MessageHandler/Order/Command/CancelOrderHandler.php).

**Les motifs d'annulation**
- Quatre motifs sont prévus : demande du client, rupture de stock, coup de feu (« heure de pointe »), client non présenté (src/Sylius/Order/OrderInterface.php). Aucun motif n'est demandé quand un administrateur annule depuis la page de la commande : c'est le cas général décrit plus bas (src/Controller/AdminController.php).
- Le motif « client non présenté » n'est accepté que pour une commande **à emporter**. Pour une commande livrée, le logiciel le refuse (src/MessageHandler/Order/Command/CancelOrderHandler.php).
- **Sur le site, ce motif disparaît tôt.** Le tableau de bord ne le propose que si la commande à emporter est au statut « acceptée ». Dès qu'elle est « en préparation » ou « prête », il ne reste que les autres motifs, avec lesquels aucun débit n'est lancé. L'application du restaurant, elle, le propose encore : annulez depuis l'application. Si vous n'y avez pas accès (régulateur), marquez-la « terminée » sur le tableau de bord du site : le client est débité aussi, y compris de la part Edenred. N'utilisez pas le bouton « Terminer » de la page de la commande : pour un repas, il renvoie une erreur. Pour une commande multi-restaurants, d'après le code, aucun écran ne permet de choisir ce motif ni de la marquer « terminée » (voir « Acceptation ») (src/Payment/Gateway/Edenred.php, src/Controller/AdminController.php ; js/app/foodtech/dashboard/components/ModalContent.js ; coopcycle-app : src/navigation/restaurant/Order.tsx, src/navigation/restaurant/OrderCancel.tsx).

**Ce que l'annulation déclenche (cas général : motif autre que « non présenté »)**
- Toutes les tâches de la livraison sont annulées, même celles déjà terminées ou en échec (src/MessageHandler/Order/CancelTasks.php).
- Le paiement par carte n'est pas débité. Il passe au statut « annulé » dans le logiciel (src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Order/CapturePayment.php). Exceptions : un client débité dès la commande (Mercado Pago, Pawapay), ou qui a payé une livraison de store par un lien de paiement, reste débité (src/Service/MercadopagoManager.php, src/Controller/PawapayController.php, src/Controller/PublicController.php). Voir la page Paiement et remboursement.
- La part payée avec Edenred est annulée chez Edenred. Pour Conecs, Swile et Restoflash (via Paygreen), rien n'est débité, mais le logiciel n'envoie aucune annulation au prestataire (src/MessageHandler/Order/CancelEdenredTransaction.php, src/Service/PaygreenManager.php).
- La part payée en carte cadeau est recréditée sur la carte cadeau (src/MessageHandler/Order/ReleaseGiftCardHold.php). Exceptions possibles : complément payé par carte avec Paygreen, ou premier essai de paiement échoué. Voir la page Paiement et remboursement.
- Le client reçoit un e-mail d'annulation. Exception : une livraison de store n'a pas de client enregistré, sauf si elle vient d'un formulaire public. Aucun e-mail d'annulation ne part alors, ni au destinataire ni au store : prévenez-les vous-même (src/MessageHandler/Order/SendEmail.php, src/Service/DeliveryOrderManager.php).

**La somme réservée sur la carte après une annulation**
- Le logiciel ne libère pas lui-même la réservation. Le client peut donc voir la somme bloquée un certain temps (src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Order/Command/CheckoutHandler.php).
- Avec Stripe, une somme jamais débitée est rendue automatiquement 7 jours après la commande ([doc officielle, Planning](https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/#-planning)). Avec un autre prestataire, la durée dépend de lui ou de la banque : le logiciel ne la fixe pas.

**Annulation pour « client non présenté » (à emporter seulement)**
- Les paiements en ligne réservés (carte, Conecs, Swile et Restoflash) sont **débités**, sauf la part Edenred. Le client paie la commande qu'il n'est pas venu chercher (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php). Exception : si elle devait être payée en espèces, rien n'est encaissé, mais le paiement s'affiche quand même « Terminé » (src/MessageHandler/Order/UpdateState.php). **Non vérifié :** d'après le code, un paiement par Paygreen peut échouer à emporter (voir « Titres-restaurant » dans la page Paiement et remboursement).
- La part payée en carte cadeau n'est pas recréditée (src/MessageHandler/Order/ReleaseGiftCardHold.php).
- La part payée avec Edenred est quand même annulée chez Edenred (src/MessageHandler/Order/CancelEdenredTransaction.php).

> **Non vérifié :** pour Edenred, on ne sait pas si ce traitement différent du « non présenté » est voulu. Le code le signale comme une erreur possible, sans la corriger (src/MessageHandler/Order/ReleaseGiftCardHold.php). À la commande, le client est pourtant prévenu que tout sera encaissé s'il ne se présente pas (templates/order/index.html.twig, translations/messages.fr.yml).
> **Pour trancher :** la réponse d'un mainteneur de CoopCycle, puis un essai sur une instance reliée à un compte Edenred de test.

**Refus**
- Au refus, la part payée avec Edenred est annulée et la carte cadeau recréditée (mêmes exceptions que pour une annulation). Le client reçoit le même e-mail que pour une annulation (src/MessageHandler/Order/CancelEdenredTransaction.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/SendEmail.php).

- Au refus d'un repas, le logiciel ne lance aucun débit, mais le statut du paiement par carte ne change pas : il reste « Autorisé ». Seule une annulation le fait passer à « Annulé » (src/MessageHandler/Order/UpdateState.php). Pour une livraison de colis, d'après le code, le refus annule aussi les tâches, donc la commande : elle finit « annulée » et son paiement passe à « Annulé », sans débit. Exception : si le client a déjà payé par un lien de paiement, il reste débité (src/MessageHandler/Order/CancelTasks.php, src/MessageHandler/Task/Command/CancelHandler.php, src/Controller/PublicController.php).
- Les régulateurs et les administrateurs voient donc encore « Autorisé » dans le tableau « Paiements » de la fiche d'une commande refusée (templates/order/_partials/payments.html.twig, translations/messages.fr.yml). Le client ne voit pas ce statut : le site et l'application lui affichent seulement que la commande est refusée (js/app/order/details/Timeline.js, coopcycle-app : src/navigation/checkout/OrderTracking.tsx).

**Retard**
- Retarder une commande décale de N minutes (10 par défaut) l'heure de préparation, l'heure de collecte, l'heure de remise, le créneau promis au client et les horaires des tâches du coursier. Le client reçoit un e-mail (src/Action/Order/Delay.php, src/Utils/OrderTimelineCalculator.php, src/MessageHandler/Order/SendEmail.php).
- Pour une commande à emporter, le bouton n'existe que dans l'application du restaurant, pas sur le site (js/app/foodtech/dashboard/components/ModalContent.js ; coopcycle-app : src/navigation/restaurant/components/OrderAcceptedFooter.tsx).

**Restauration d'une commande annulée**
- Possible seulement pour un repas qui avait été accepté puis annulé. Aucun écran ne permet de restaurer la commande d'une livraison de colis ni, d'après le code, une commande multi-restaurants (voir « Acceptation ») (js/app/foodtech/dashboard/components/ModalContent.js, src/Entity/Sylius/OrderRepository.php). Une commande refusée puis annulée ne peut pas être restaurée (src/Domain/Order/Workflow/Guard.php).
- La commande revient au statut « acceptée ». Les tâches déjà terminées redeviennent terminées, les autres reviennent à « à faire » (src/MessageHandler/Order/UpdateState.php).
- Les paiements sont remis au statut « autorisé », mais tous ne pourront pas être débités à la fin. **La part carte cadeau (déjà recréditée) et la part Edenred (déjà annulée) ne le seront pas**, même si elles s'affichent « autorisé » : le client ne paie pas cette part. Pour la carte cadeau, si le restaurant a un compte Stripe relié, le logiciel lui transfère quand même toute sa part : c'est la coopérative qui la paie. Vérifiez dans Stripe avant de régler quoi que ce soit au restaurant. Exception : après une annulation « client non présenté », la carte cadeau a bien été débitée, ne faites pas payer le client de nouveau (src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/CancelEdenredTransaction.php, src/Service/GiftCard/GiftCardManager.php, src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardSettlement.php).

- **Attention au délai.** Avec Stripe, la somme réservée est rendue au client 7 jours après la commande ([doc officielle, Planning](https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/#-planning)). Restaurer la commande ne crée pas de nouvelle réservation. Passé ce délai, il n'y a plus rien à débiter, et le paiement s'affiche quand même « Terminé » une fois la commande terminée (src/Service/StripeManager.php, src/MessageHandler/Order/UpdateState.php).

**Annulation par les tâches**
- Si toutes les tâches d'une livraison sont annulées, la commande liée est annulée automatiquement, sauf si elle est déjà enregistrée comme annulée ou refusée. Quand on refuse une livraison de colis, d'après le code, ses tâches sont annulées avant cet enregistrement : la commande finit donc « annulée » (voir « Refus »). Si la commande est terminée, le logiciel refuse seulement l'annulation qui ne laisserait plus aucune tâche active (voir aussi « annuler la tâche » dans la page Livraison et incidents) (src/MessageHandler/Task/Command/CancelHandler.php, src/Api/State/CancelTasksProcessor.php).
- Pour une commande de repas, annuler une seule tâche ne modifie ni la commande ni son prix. Le code indique que seule la commande entière est censée être annulée (src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php).

- Le tableau de dispatch n'empêche pas d'annuler une seule tâche d'un repas : le menu le propose comme pour un colis. Pour arrêter un repas, annulez la commande entière (js/app/dashboard/components/context-menus/TasksContextMenu.js).

- **Le client n'est pas prévenu** quand une seule tâche de son repas est annulée : ni e-mail, ni SMS (src/MessageHandler/Task/SendEmail.php, src/MessageHandler/Task/SendSms.php). Sur le site comme dans l'application, son suivi n'affiche que les étapes de la commande, pas celles des tâches : la commande paraît toujours en cours (js/app/order/details/Timeline.js, coopcycle-app : src/navigation/checkout/OrderTracking.tsx).
- La commande reste alors bloquée, tant qu'un régulateur ne restaure pas la tâche. Dans le tableau de dispatch, il affiche les tâches annulées (masquées par défaut), puis choisit « Restaurer » : la tâche revient à « à faire » (js/app/dashboard/components/context-menus/TasksContextMenu.js, js/app/dashboard/redux/settingsReducers.js, src/MessageHandler/Task/Command/RestoreHandler.php). Si la collecte est annulée, le coursier ne peut plus valider la remise. Si la remise est annulée, la commande ne peut plus être terminée. Le débit prévu à la fin de la commande n'a donc pas lieu (src/MessageHandler/Task/Command/MarkAsDoneHandler.php, src/Domain/Order/Workflow/Guard.php).

**Livraisons de colis (stores)**
- Une livraison créée par un store est au statut « nouvelle ». Créée par un régulateur dans le formulaire de livraison, elle est directement « acceptée ». Importée par fichier ou créée par une récurrence, elle est « nouvelle » (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Import/DeliveryImportHandler.php, src/MessageHandler/GenerateOrdersForDateHandler.php).
- Le store peut modifier ou annuler sa livraison tant qu'aucune tâche n'est affectée à un coursier. Exceptions, d'après le code : une annulation faite dans Shopify, Urbantz ou RDC passe quand même (voir la page Livraison et incidents), et une modification envoyée par Woopit aussi (src/Api/State/Woopit/UpdateProcessor.php). Une fois une tâche affectée, seul un régulateur peut intervenir dans CoopCycle : il modifie la livraison, ou annule ses tâches. Un administrateur peut aussi refuser ou annuler la commande depuis sa page : toutes les tâches sont alors annulées (src/Form/OrderType.php, src/MessageHandler/Order/CancelTasks.php). L'action « annuler la livraison » est refusée à tout le monde, régulateur compris, tant qu'une tâche est affectée. Si le store a un « Livreur·euse par défaut », c'est le cas dès la création de la livraison (src/Entity/Listener/DeliveryListener.php). Les régulateurs sont avertis quand un store modifie ou annule (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php).

## Ce qui dépend de votre coopérative

| Réglage | Qui le règle | Source |
|---|---|---|
| Acceptation automatique des commandes, par restaurant | Administrateur | src/Form/RestaurantType.php |
| Minimum de commande, délai de commande, précommande, activation du mode | Administrateur. Le restaurateur peut toujours régler la vente à emporter. Pour la livraison, il ne le peut que si l'administrateur l'y autorise. | src/Form/Restaurant/FulfillmentMethodType.php |
| E-mail à l'administrateur à chaque nouveau repas ou livraison demandée par un formulaire public (pas pour une livraison de store) | Administrateur (préférences de notification) | src/MessageHandler/Order/SendEmail.php |
| Liaison à une caisse Zelty (qui accepte automatiquement) | Administrateur, sur la fiche du restaurant. Seulement si Zelty est activé sur l'instance | src/Form/RestaurantType.php, src/MessageHandler/Order/AutoAcceptOrder.php |

Le logiciel ne prévoit aucune politique d'annulation (délai, frais, nombre d'annulations). Si votre coopérative en a une, elle s'applique en dehors du logiciel.

## Questions fréquentes

**Un client veut annuler sa commande, comment faire ?**
Il ne peut pas le faire lui-même. Sur le tableau de bord du site, le restaurant ou un régulateur choisit le motif « demande du client » : en refusant la commande si elle est encore « nouvelle », en l'annulant si elle est déjà acceptée. Pour une commande multi-restaurants, c'est un administrateur qui la refuse ou l'annule, sans motif, depuis la page de la commande (voir « Acceptation » plus haut). L'application du restaurant propose ce motif pour annuler une commande acceptée, mais pas pour en refuser une nouvelle. Elle ne permet ni de refuser ni d'annuler une commande multi-restaurants (js/app/foodtech/dashboard/components/ModalContent.js ; coopcycle-app : src/navigation/restaurant/Order.tsx, src/navigation/restaurant/OrderRefuse.tsx, src/navigation/restaurant/OrderCancel.tsx). La carte n'est pas débitée, sauf si le client a déjà été débité à la commande : c'est en pratique toujours le cas avec Mercado Pago ou Pawapay (src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php).

**Le client n'est pas venu chercher sa commande à emporter. Est-il débité ?**
Oui, si vous annulez avec le motif « client non présenté » : la carte, Conecs, Swile et Restoflash sont débités, et la carte cadeau n'est pas recréditée. Si le client devait payer en espèces, rien n'est encaissé, même si le paiement s'affiche « Terminé » (src/MessageHandler/Order/UpdateState.php). Seule la part Edenred est annulée (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/CancelEdenredTransaction.php). Si le site ne propose plus ce motif, passez par l'application du restaurant, ou marquez la commande « terminée » sur le tableau de bord du site : la part Edenred est alors débitée aussi (sauf commande multi-restaurants : voir « Les motifs d'annulation »). Ce motif n'existe pas pour une commande livrée.

**Le client était absent à la livraison. Peut-on le facturer ?**
Pas avec le motif « non présenté », réservé à l'emporter. Tout dépend de la remise : terminée ou non. Le coursier choisit quand il signale l'incident dans l'application (voir la page Livraison et incidents). S'il coche « Valider la tâche », la remise et la commande passent à « terminée », et la carte est débitée comme pour une remise réussie. Un régulateur peut aussi terminer la remise plus tard depuis le tableau de dispatch, avec le même effet (coopcycle-app : src/navigation/task/components/SubmitButton.tsx ; src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php). Si personne ne valide ni ne termine la remise, la commande n'est pas terminée et la carte n'est pas débitée, sauf avec Mercado Pago ou Pawapay, où le client est en pratique débité dès la commande (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php).

**Peut-on annuler une commande déjà livrée ?**
Non. Il faut passer par un remboursement : depuis un incident sur la livraison si le moyen de paiement le permet, sinon chez le prestataire de paiement, ou en rendant l'argent directement pour des espèces. La part payée par carte cadeau se rembourse à part : dans l'incident, choisissez ce paiement. Elle est recréditée sur la carte cadeau, pas rendue en argent. Exception : si les cartes du restaurant passent par Paygreen, le bouton de remboursement de ce paiement est grisé ; un administrateur peut émettre une nouvelle carte cadeau. Pour une livraison de store que le client n'a pas payée en ligne, il n'y a rien à rembourser dans le logiciel : corrigez le prix, ou la facture si elle est déjà faite. Si le client a payé en espèces, rendez-lui aussi l'argent directement (voir la page Paiement et remboursement).

**On a annulé par erreur, peut-on revenir en arrière ?**
Oui pour un repas d'un seul restaurant, si la commande avait été acceptée avant l'annulation : utilisez « restaurer » sur le tableau de bord du site. Pour une commande multi-restaurants, d'après le code, aucun écran ne le permet (voir « Acceptation »). Pour une livraison de colis non plus. Restaurer ses tâches ne suffit pas : la commande reste « annulée » et n'est pas facturée. Pour un store, recréez plutôt la livraison, par exemple avec « Cloner » sur la page de la commande (src/MessageHandler/Task/Command/RestoreHandler.php, src/Api/State/InvoiceLineItemStateFilter.php, templates/order/_partials/navbar.html.twig). Un repas restauré revient au statut « acceptée ». Attention si la commande était payée, en tout ou en partie, par carte cadeau ou Edenred : cette part ne sera plus débitée. Exception : après une annulation « client non présenté », la carte cadeau l'a déjà été.

**Que se passe-t-il si le restaurant n'accepte jamais une commande ?**
Rien d'automatique. Il n'existe aucun délai d'expiration, et aucune tâche planifiée ne traite les commandes en attente (src/Scheduler/BaseProvider.php). La commande reste « nouvelle » jusqu'à ce que quelqu'un agisse.

**Le restaurant est débordé, que faire ?**
Pour une commande déjà acceptée : la retarder (le client est prévenu par e-mail ; à emporter, seulement depuis l'application du restaurant), ou l'annuler avec le motif « Heure de pointe » (dans l'application : « Je suis en plein rush »). Pour une commande encore « nouvelle » : la refuser avec ce motif. Pour ralentir les commandes suivantes, voir la page Dispatch et créneaux.

## Sources
- config/packages/winzou_state_machine.yaml
- js/app/dashboard/components/context-menus/TasksContextMenu.js
- js/app/dashboard/redux/settingsReducers.js
- js/app/foodtech/dashboard/components/ModalContent.js
- js/app/order/details/Timeline.js
- src/Action/Delivery/Cancel.php
- src/Action/Order/Delay.php
- src/Api/State/CancelTasksProcessor.php
- src/Api/State/DeliveryCreateOrUpdateProcessor.php
- src/Api/State/InvoiceLineItemStateFilter.php
- src/Api/State/Woopit/UpdateProcessor.php
- src/Controller/AdminController.php
- src/Controller/PawapayController.php
- src/Controller/PublicController.php
- src/Domain/Order/Workflow/Guard.php
- src/Entity/Listener/DeliveryListener.php
- src/Entity/Sylius/Order.php
- src/Entity/Sylius/OrderRepository.php
- src/Form/OrderType.php
- src/Form/Restaurant/FulfillmentMethodType.php
- src/Form/RestaurantType.php
- src/Import/DeliveryImportHandler.php
- src/Integration/Zelty/ZeltyDishWebhookProcessor.php
- src/Integration/Zelty/ZeltyOrderStatusWebhookProcessor.php
- src/MessageHandler/GenerateOrdersForDateHandler.php
- src/MessageHandler/Order/AutoAcceptOrder.php
- src/MessageHandler/Order/CancelEdenredTransaction.php
- src/MessageHandler/Order/CancelTasks.php
- src/MessageHandler/Order/CapturePayment.php
- src/MessageHandler/Order/Command/AcceptOrderHandler.php
- src/MessageHandler/Order/Command/CancelOrderHandler.php
- src/MessageHandler/Order/Command/CheckoutHandler.php
- src/MessageHandler/Order/Command/RestoreOrderHandler.php
- src/MessageHandler/Order/CreateTasks.php
- src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php
- src/MessageHandler/Order/ReleaseGiftCardHold.php
- src/MessageHandler/Order/SendEmail.php
- src/MessageHandler/Order/UpdateState.php
- src/MessageHandler/Task/Command/CancelHandler.php
- src/MessageHandler/Task/Command/MarkAsDoneHandler.php
- src/MessageHandler/Task/Command/RestoreHandler.php
- src/MessageHandler/Task/PickOrDrop.php
- src/MessageHandler/Task/SendEmail.php
- src/MessageHandler/Task/SendSms.php
- src/Payment/Gateway/Edenred.php
- src/Payment/Gateway/GiftCard.php
- src/Scheduler/BaseProvider.php
- src/Security/OrderActionsVoter.php
- src/Service/DeliveryOrderManager.php
- src/Service/GiftCard/GiftCardManager.php
- src/Service/GiftCard/GiftCardSettlement.php
- src/Service/MercadopagoManager.php
- src/Service/OrderManager.php
- src/Service/PaygreenManager.php
- src/Service/StripeManager.php
- src/Sylius/Order/OrderInterface.php
- src/Utils/OrderTimelineCalculator.php
- src/Validator/Constraints/OrderValidator.php
- src/Validator/Constraints/ShippingAddressValidator.php
- src/Validator/Constraints/ShippingTimeRangeValidator.php
- templates/order/_partials/navbar.html.twig
- templates/order/_partials/payments.html.twig
- templates/order/index.html.twig
- translations/messages.fr.yml

Application mobile (dépôt coopcycle-app, commit 0de4b8859) :
- coopcycle-app : src/navigation/checkout/OrderTracking.tsx
- coopcycle-app : src/navigation/restaurant/Order.tsx
- coopcycle-app : src/navigation/restaurant/OrderCancel.tsx
- coopcycle-app : src/navigation/restaurant/OrderRefuse.tsx
- coopcycle-app : src/navigation/restaurant/components/OrderAcceptedFooter.tsx
- coopcycle-app : src/navigation/restaurant/components/OrderListItem.tsx
- coopcycle-app : src/navigation/task/components/SubmitButton.tsx
- coopcycle-app : src/redux/App/selectors.ts
- coopcycle-app : src/redux/Restaurant/selectors.ts

Documentation officielle :
- https://docs.coopcycle.org/en/food-tech/orders/
- https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/
