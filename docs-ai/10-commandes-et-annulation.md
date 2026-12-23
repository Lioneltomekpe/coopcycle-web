# Commandes et annulation

> Basé sur le commit 3b4c78c30 du 2026-12-22.

## En bref
Une commande de repas passe par les statuts nouvelle, acceptée, en préparation, prête, puis terminée. Le restaurant, un régulateur ou un administrateur peut la refuser, l'annuler ou la retarder. Le client ne peut pas annuler lui-même.
À l'annulation, la carte du client n'est pas débitée, sauf si la commande à emporter est annulée parce que le client ne s'est pas présenté, ou si la carte avait déjà été débitée à la commande (avec Mercado Pago, c'est en pratique le cas de toutes les cartes) (src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php).

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Client (avec un compte, ou en invité si la coopérative l'autorise) | Composer et payer sa commande, la consulter. Il n'a aucune action d'annulation, de refus ou de retard (src/Security/OrderActionsVoter.php). |
| Restaurateur | Sur les commandes de son restaurant : accepter, refuser, retarder, passer en préparation, marquer prête, marquer terminée, annuler, restaurer (src/Security/OrderActionsVoter.php). |
| Régulateur, administrateur | Les mêmes actions, sur toutes les commandes de l'instance (src/Security/OrderActionsVoter.php). |
| Logiciel de caisse connecté | Voir et accepter les commandes de son propre restaurant, et rien d'autre (src/Security/OrderActionsVoter.php). |
| Store (livraison de colis) | Modifier ou annuler sa livraison tant qu'aucun coursier n'y est affecté (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php). |

## Comment ça marche

1. **Panier.** Avant le paiement, le logiciel vérifie trois points. Le mode choisi (livraison ou à emporter) doit être activé. Le total des produits doit atteindre le minimum de ce mode. Aucun produit du panier ne doit être désactivé (src/Validator/Constraints/OrderValidator.php).
2. **Paiement.** Si le client a choisi « dès que possible », le premier créneau disponible est réservé avant le paiement. S'il n'en reste aucun, le paiement est refusé. Ce blocage ne s'applique pas à une commande gratuite (total nul), mais l'écran de commande peut signaler plus tôt l'absence de créneau (src/MessageHandler/Order/Command/CheckoutHandler.php, src/Validator/Constraints/ShippingTimeRangeValidator.php). Voir la page Paiement et remboursement.
3. **Commande nouvelle.** Le client reçoit un e-mail de confirmation. Les restaurateurs reçoivent aussi un e-mail, sauf pour une commande multi-restaurants : ils le reçoivent alors à l'acceptation. L'administrateur reçoit un e-mail si cette notification est activée (src/MessageHandler/Order/SendEmail.php).
4. **Acceptation.** Le restaurateur ou un régulateur accepte la commande. Elle est acceptée automatiquement si le restaurant a l'option « acceptation automatique » ou s'il est relié à la caisse Zelty (src/MessageHandler/Order/AutoAcceptOrder.php). L'acceptation est bloquée si le stock de contenants réutilisables Loopeat est insuffisant (src/MessageHandler/Order/Command/AcceptOrderHandler.php). Le client reçoit un e-mail (src/MessageHandler/Order/SendEmail.php).
5. **Création de la livraison.** À l'acceptation, et seulement pour une commande livrée, le logiciel crée une tâche de collecte au restaurant et une tâche de remise chez le client. Rien n'est créé pour une commande à emporter (src/MessageHandler/Order/CreateTasks.php).
6. **Préparation.** Le restaurant peut indiquer « en préparation » puis « prête ». Ces étapes sont facultatives : une commande acceptée peut être marquée prête directement (config/packages/winzou_state_machine.yaml).
7. **Fin.** Pour une commande livrée, elle passe à « terminée » automatiquement quand le coursier termine la tâche de remise. Le paiement est alors débité, sauf avec Mercado Pago, où la carte l'est en pratique dès la commande (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php). Pour une commande à emporter, c'est le restaurant ou un régulateur qui la marque terminée.

## Règles et cas particuliers

**Quand peut-on annuler ?**
- Une commande peut être annulée si elle est nouvelle, acceptée, en préparation, prête ou refusée. Une commande terminée ne peut plus être annulée (config/packages/winzou_state_machine.yaml, src/MessageHandler/Order/Command/CancelOrderHandler.php).
- **Écart avec la doc officielle :** elle indique qu'une commande peut être annulée par le client ([Orders](https://docs.coopcycle.org/en/food-tech/orders/)). Le logiciel ne lui donne pas cette action (src/Security/OrderActionsVoter.php).
- Une commande ne peut être refusée que si elle est encore « nouvelle ». Une fois acceptée, il faut l'annuler (config/packages/winzou_state_machine.yaml).
- Une commande livrée ne peut passer à « terminée » que si la tâche de remise est terminée. Cette condition ne s'applique pas aux commandes à emporter (src/Domain/Order/Workflow/Guard.php).
- Aucun délai ni frais d'annulation n'existe dans le logiciel. Annuler est possible à tout moment tant que la commande n'est pas terminée (src/MessageHandler/Order/Command/CancelOrderHandler.php).

**Les motifs d'annulation**
- Quatre motifs sont prévus : demande du client, rupture de stock, coup de feu (« heure de pointe »), client non présenté (src/Sylius/Order/OrderInterface.php).
- Le motif « client non présenté » n'est accepté que pour une commande **à emporter**. Pour une commande livrée, le logiciel le refuse (src/MessageHandler/Order/Command/CancelOrderHandler.php).
- Dans le tableau de bord des commandes, le bouton « client non présenté » n'apparaît que pour une commande à emporter déjà acceptée (js/app/foodtech/dashboard/components/ModalContent.js).

**Ce que l'annulation déclenche (cas général : motif autre que « non présenté »)**
- Toutes les tâches de livraison encore actives sont annulées (src/MessageHandler/Order/CancelTasks.php).
- Le paiement par carte n'est pas débité. Il passe au statut « annulé » dans le logiciel (src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Order/CapturePayment.php). Exception : une carte débitée dès la commande avec Mercado Pago reste débitée (src/Service/MercadopagoManager.php). Voir la page Paiement et remboursement.
- La part payée avec Edenred est annulée chez Edenred. Pour Conecs, Swile et Restoflash (via Paygreen), le logiciel n'envoie aucune annulation au prestataire (src/MessageHandler/Order/CancelEdenredTransaction.php, src/Service/PaygreenManager.php).
- La part payée en carte cadeau est recréditée sur la carte cadeau (src/MessageHandler/Order/ReleaseGiftCardHold.php).
- Le client reçoit un e-mail d'annulation (src/MessageHandler/Order/SendEmail.php).

**La somme réservée sur la carte après une annulation**
- Le logiciel ne libère pas lui-même la réservation. Le client peut donc voir la somme bloquée un certain temps (src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Order/Command/CheckoutHandler.php).
- Avec Stripe, une somme jamais débitée est rendue automatiquement 7 jours après la commande ([doc officielle, Planning](https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/#-planning)). Avec un autre prestataire, la durée dépend de lui ou de la banque : le logiciel ne la fixe pas.

**Annulation pour « client non présenté » (à emporter seulement)**
- Le paiement par carte est **débité** du montant réservé : le client paie la commande qu'il n'est pas venu chercher (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php).
- La part payée en carte cadeau n'est pas recréditée (src/MessageHandler/Order/ReleaseGiftCardHold.php).
- La part payée avec Edenred est quand même annulée chez Edenred (src/MessageHandler/Order/CancelEdenredTransaction.php).

> **Non vérifié :** pour Edenred, on ne sait pas si ce traitement différent du « non présenté » est voulu. Le code le signale comme une erreur possible, sans la corriger (src/MessageHandler/Order/ReleaseGiftCardHold.php). À la commande, le client est pourtant prévenu que tout sera encaissé s'il ne se présente pas (templates/order/index.html.twig, translations/messages.fr.yml).
> **Pour trancher :** la réponse d'un mainteneur de CoopCycle, puis un essai sur une instance reliée à un compte Edenred de test.

**Refus**
- Au refus, la part payée avec Edenred est annulée et la carte cadeau recréditée. Le client reçoit le même e-mail que pour une annulation (src/MessageHandler/Order/CancelEdenredTransaction.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/SendEmail.php).

- Au refus, le logiciel ne lance aucun débit, mais le statut du paiement par carte ne change pas : il reste « Autorisé ». Seule une annulation le fait passer à « Annulé » (src/MessageHandler/Order/UpdateState.php).
- Les régulateurs et les administrateurs voient donc encore « Autorisé » dans le tableau « Paiements » de la fiche d'une commande refusée (templates/order/_partials/payments.html.twig, translations/messages.fr.yml). Le client ne voit pas ce statut : le site et l'application lui affichent seulement que la commande est refusée (js/app/order/details/Timeline.js, coopcycle-app : src/navigation/checkout/OrderTracking.tsx).

**Retard**
- Retarder une commande décale de N minutes (10 par défaut) l'heure de préparation, l'heure de collecte, l'heure de remise, le créneau promis au client et les horaires des tâches du coursier. Le client reçoit un e-mail (src/Action/Order/Delay.php, src/Utils/OrderTimelineCalculator.php, src/MessageHandler/Order/SendEmail.php).

**Restauration d'une commande annulée**
- Possible seulement pour une commande qui avait été acceptée puis annulée. Une commande refusée puis annulée ne peut pas être restaurée (src/Domain/Order/Workflow/Guard.php).
- La commande revient au statut « acceptée ». Les tâches déjà terminées redeviennent terminées, les autres reviennent à « à faire » (src/MessageHandler/Order/UpdateState.php).
- Les paiements sont remis au statut « autorisé ». Le code précise que cela ne fonctionne que pour les moyens de paiement en deux temps (réservation puis débit), comme la carte bancaire (src/MessageHandler/Order/UpdateState.php).

- **Attention au délai.** Avec Stripe, la somme réservée est rendue au client 7 jours après la commande ([doc officielle, Planning](https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/#-planning)). Restaurer la commande ne crée pas de nouvelle réservation. Passé ce délai, il n'y a plus rien à débiter, et le paiement s'affiche quand même « débité » une fois la commande terminée (src/Service/StripeManager.php, src/MessageHandler/Order/UpdateState.php).

**Annulation par les tâches**
- Si toutes les tâches d'une livraison sont annulées, la commande liée est annulée automatiquement, sauf si elle était déjà annulée ou refusée (src/MessageHandler/Task/Command/CancelHandler.php).
- Pour une commande de repas, annuler une seule tâche ne modifie ni la commande ni son prix. Le code indique que seule la commande entière est censée être annulée (src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php).

- Le tableau de dispatch n'empêche pas d'annuler une seule tâche d'un repas : le menu le propose comme pour un colis. Pour arrêter un repas, annulez la commande entière (js/app/dashboard/components/context-menus/TasksContextMenu.js).

- **Le client n'est pas prévenu** quand une seule tâche de son repas est annulée : ni e-mail, ni SMS (src/MessageHandler/Task/SendEmail.php, src/MessageHandler/Task/SendSms.php). Sur le site comme dans l'application, son suivi n'affiche que les étapes de la commande, pas celles des tâches : la commande paraît toujours en cours (js/app/order/details/Timeline.js, coopcycle-app : src/navigation/checkout/OrderTracking.tsx).
- La commande reste alors bloquée. Si la collecte est annulée, le coursier ne peut plus valider la remise. Si la remise est annulée, la commande ne peut plus être terminée. Le débit prévu à la fin de la commande n'a donc pas lieu (src/MessageHandler/Task/Command/MarkAsDoneHandler.php, src/Domain/Order/Workflow/Guard.php).

**Livraisons de colis (stores)**
- Une livraison créée par un store est au statut « nouvelle ». Créée par un régulateur, elle est directement « acceptée » (src/Api/State/DeliveryCreateOrUpdateProcessor.php).
- Le store peut modifier ou annuler sa livraison tant qu'aucune tâche n'est affectée à un coursier. Ensuite, seul un régulateur peut intervenir. Si le store a un « Livreur·euse par défaut », c'est le cas dès la création de la livraison (src/Entity/Listener/DeliveryListener.php). Les régulateurs sont avertis quand un store modifie ou annule (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php).

## Ce qui dépend de votre coopérative

| Réglage | Qui le règle | Source |
|---|---|---|
| Acceptation automatique des commandes, par restaurant | Administrateur | src/Form/RestaurantType.php |
| Minimum de commande, délai de commande, précommande, activation du mode | Administrateur. Le restaurateur peut toujours régler la vente à emporter. Pour la livraison, il ne le peut que si l'administrateur l'y autorise. | src/Form/Restaurant/FulfillmentMethodType.php |
| E-mail à l'administrateur à chaque nouvelle commande | Administrateur (préférences de notification) | src/MessageHandler/Order/SendEmail.php |
| Liaison à une caisse Zelty (qui accepte automatiquement) | Configuration du restaurant | src/MessageHandler/Order/AutoAcceptOrder.php |

Le logiciel ne prévoit aucune politique d'annulation (délai, frais, nombre d'annulations). Si votre coopérative en a une, elle s'applique en dehors du logiciel.

## Questions fréquentes

**Un client veut annuler sa commande, comment faire ?**
Il ne peut pas le faire lui-même. Le restaurant ou un régulateur annule avec le motif « demande du client ». La carte n'est pas débitée, sauf si elle l'a déjà été à la commande : avec Mercado Pago, c'est en pratique le cas de toutes les cartes (src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php).

**Le client n'est pas venu chercher sa commande à emporter. Est-il débité ?**
Oui pour la carte, si vous annulez avec le motif « client non présenté ». La part payée avec Edenred, elle, est annulée (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/CancelEdenredTransaction.php). Ce motif n'existe pas pour une commande livrée.

**Le client était absent à la livraison. Peut-on le facturer ?**
Pas avec le motif « non présenté », réservé à l'emporter. Tout dépend de ce que fait le coursier quand il signale l'incident dans l'application (voir la page Livraison et incidents). S'il coche « Valider la tâche », la remise et la commande passent à « terminée », et la carte est débitée comme pour une remise réussie (coopcycle-app : src/navigation/task/components/SubmitButton.tsx ; src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php). S'il ne la coche pas, la commande n'est pas terminée et la carte n'est pas débitée, sauf avec Mercado Pago, où elle l'est en pratique dès la commande (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php, src/Service/MercadopagoManager.php).

**Peut-on annuler une commande déjà livrée ?**
Non. Il faut passer par un remboursement (voir la page Paiement et remboursement).

**On a annulé par erreur, peut-on revenir en arrière ?**
Oui, si la commande avait été acceptée avant l'annulation : utilisez « restaurer ». Elle revient au statut « acceptée ».

**Que se passe-t-il si le restaurant n'accepte jamais une commande ?**
Rien d'automatique. Il n'existe aucun délai d'expiration, et aucune tâche planifiée ne traite les commandes en attente (src/Scheduler/BaseProvider.php). La commande reste « nouvelle » jusqu'à ce que quelqu'un agisse.

**Le restaurant est débordé, que faire ?**
Retarder la commande (le client est prévenu par e-mail), ou l'annuler avec le motif « coup de feu ».

## Sources
- config/packages/winzou_state_machine.yaml
- js/app/dashboard/components/context-menus/TasksContextMenu.js
- js/app/foodtech/dashboard/components/ModalContent.js
- js/app/order/details/Timeline.js
- src/Action/Delivery/Cancel.php
- src/Action/Order/Delay.php
- src/Api/State/DeliveryCreateOrUpdateProcessor.php
- src/Domain/Order/Workflow/Guard.php
- src/Entity/Listener/DeliveryListener.php
- src/Form/Restaurant/FulfillmentMethodType.php
- src/Form/RestaurantType.php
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
- src/MessageHandler/Task/PickOrDrop.php
- src/MessageHandler/Task/SendEmail.php
- src/MessageHandler/Task/SendSms.php
- src/Scheduler/BaseProvider.php
- src/Security/OrderActionsVoter.php
- src/Service/MercadopagoManager.php
- src/Service/OrderManager.php
- src/Service/PaygreenManager.php
- src/Service/StripeManager.php
- src/Sylius/Order/OrderInterface.php
- src/Utils/OrderTimelineCalculator.php
- src/Validator/Constraints/OrderValidator.php
- src/Validator/Constraints/ShippingTimeRangeValidator.php
- templates/order/_partials/payments.html.twig
- templates/order/index.html.twig
- translations/messages.fr.yml

Application mobile (dépôt coopcycle-app, commit 0de4b8859) :
- coopcycle-app : src/navigation/checkout/OrderTracking.tsx
- coopcycle-app : src/navigation/task/components/SubmitButton.tsx

Documentation officielle :
- https://docs.coopcycle.org/en/food-tech/orders/
- https://docs.coopcycle.org/en/food-tech/restaurants/product-settings/
