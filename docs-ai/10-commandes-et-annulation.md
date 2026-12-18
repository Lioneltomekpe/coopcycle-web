# Commandes et annulation

> Basé sur le commit f54da230c du 2026-12-17.

## En bref
Une commande de repas passe par les statuts nouvelle, acceptée, en préparation, prête, puis terminée. Le restaurant, un régulateur ou un administrateur peut la refuser, l'annuler ou la retarder. Le client ne peut pas annuler lui-même.
À l'annulation, la carte du client n'est pas débitée, sauf si la commande à emporter est annulée parce que le client ne s'est pas présenté.

## Qui peut faire quoi

| Rôle | Actions possibles |
|---|---|
| Client (avec ou sans compte) | Composer et payer sa commande, la consulter. Il n'a aucune action d'annulation, de refus ou de retard (src/Security/OrderActionsVoter.php). |
| Restaurateur | Sur les commandes de son restaurant : accepter, refuser, retarder, passer en préparation, marquer prête, marquer terminée, annuler, restaurer (src/Security/OrderActionsVoter.php). |
| Régulateur, administrateur | Les mêmes actions, sur toutes les commandes de l'instance (src/Security/OrderActionsVoter.php). |
| Logiciel de caisse connecté | Voir et accepter les commandes de son propre restaurant, et rien d'autre (src/Security/OrderActionsVoter.php). |
| Store (livraison de colis) | Modifier ou annuler sa livraison tant qu'aucun coursier n'y est affecté (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php). |

## Comment ça marche

1. **Panier.** Avant le paiement, le logiciel vérifie trois points. Le mode choisi (livraison ou à emporter) doit être activé. Le total des produits doit atteindre le minimum de ce mode. Aucun produit du panier ne doit être désactivé (src/Validator/Constraints/OrderValidator.php).
2. **Paiement.** Si le client a choisi « dès que possible », le premier créneau disponible est réservé avant le paiement. S'il n'en reste aucun, le paiement est refusé (src/MessageHandler/Order/Command/CheckoutHandler.php). Voir la page Paiement et remboursement.
3. **Commande nouvelle.** Le client reçoit un e-mail de confirmation. Les restaurateurs reçoivent aussi un e-mail, sauf pour une commande multi-restaurants : ils le reçoivent alors à l'acceptation. L'administrateur reçoit un e-mail si cette notification est activée (src/MessageHandler/Order/SendEmail.php).
4. **Acceptation.** Le restaurateur ou un régulateur accepte la commande. Elle est acceptée automatiquement si le restaurant a l'option « acceptation automatique » ou s'il est relié à la caisse Zelty (src/MessageHandler/Order/AutoAcceptOrder.php). L'acceptation est bloquée si le stock de contenants réutilisables Loopeat est insuffisant (src/MessageHandler/Order/Command/AcceptOrderHandler.php). Le client reçoit un e-mail (src/MessageHandler/Order/SendEmail.php).
5. **Création de la livraison.** À l'acceptation, et seulement pour une commande livrée, le logiciel crée une tâche de collecte au restaurant et une tâche de remise chez le client. Rien n'est créé pour une commande à emporter (src/MessageHandler/Order/CreateTasks.php).
6. **Préparation.** Le restaurant peut indiquer « en préparation » puis « prête ». Ces étapes sont facultatives : une commande acceptée peut être marquée prête directement (config/packages/winzou_state_machine.yaml).
7. **Fin.** Pour une commande livrée, elle passe à « terminée » automatiquement quand le coursier termine la tâche de remise. Le paiement est alors débité (src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/CapturePayment.php). Pour une commande à emporter, c'est le restaurant ou un régulateur qui la marque terminée.

## Règles et cas particuliers

**Quand peut-on annuler ?**
- Une commande peut être annulée si elle est nouvelle, acceptée, en préparation, prête ou refusée. Une commande terminée ne peut plus être annulée (config/packages/winzou_state_machine.yaml, src/MessageHandler/Order/Command/CancelOrderHandler.php).
- Une commande ne peut être refusée que si elle est encore « nouvelle ». Une fois acceptée, il faut l'annuler (config/packages/winzou_state_machine.yaml).
- Une commande livrée ne peut passer à « terminée » que si la tâche de remise est terminée. Cette condition ne s'applique pas aux commandes à emporter (src/Domain/Order/Workflow/Guard.php).
- Aucun délai ni frais d'annulation n'existe dans le logiciel. Annuler est possible à tout moment tant que la commande n'est pas terminée (src/MessageHandler/Order/Command/CancelOrderHandler.php).

**Les motifs d'annulation**
- Quatre motifs sont prévus : demande du client, rupture de stock, coup de feu (« heure de pointe »), client non présenté (src/Sylius/Order/OrderInterface.php).
- Le motif « client non présenté » n'est accepté que pour une commande **à emporter**. Pour une commande livrée, le logiciel le refuse (src/MessageHandler/Order/Command/CancelOrderHandler.php).
- Dans le tableau de bord des commandes, le bouton « client non présenté » n'apparaît que pour une commande à emporter déjà acceptée (js/app/foodtech/dashboard/components/ModalContent.js).

**Ce que l'annulation déclenche (cas général : motif autre que « non présenté »)**
- Toutes les tâches de livraison encore actives sont annulées (src/MessageHandler/Order/CancelTasks.php).
- Le paiement par carte n'est pas débité. Il passe au statut « annulé » dans le logiciel (src/MessageHandler/Order/UpdateState.php, src/MessageHandler/Order/CapturePayment.php).
- La part payée en titres-restaurant est annulée chez Edenred (src/MessageHandler/Order/CancelEdenredTransaction.php).
- La part payée en carte cadeau est recréditée sur la carte cadeau (src/MessageHandler/Order/ReleaseGiftCardHold.php).
- Le client reçoit un e-mail d'annulation (src/MessageHandler/Order/SendEmail.php).

> **Non vérifié :** à l'annulation, le code ne libère pas activement la réservation faite sur la carte bancaire du client. D'après un commentaire du code, une réservation non utilisée reste visible sur la carte « environ une semaine » (src/Service/StripeManager.php). Le délai exact dépend du prestataire de paiement et n'est pas dans ce code.

**Annulation pour « client non présenté » (à emporter seulement)**
- Le paiement par carte est **débité** du montant réservé : le client paie la commande qu'il n'est pas venu chercher (src/MessageHandler/Order/CapturePayment.php, src/MessageHandler/Order/UpdateState.php).
- La part payée en carte cadeau n'est pas recréditée (src/MessageHandler/Order/ReleaseGiftCardHold.php).
- La part payée en titres-restaurant est quand même annulée chez Edenred (src/MessageHandler/Order/CancelEdenredTransaction.php).

> **Non vérifié :** pour les titres-restaurant, ce traitement différent du « non présenté » est signalé dans le code comme une erreur possible, sans être corrigé (src/MessageHandler/Order/ReleaseGiftCardHold.php). On ne sait pas si c'est voulu.

**Refus**
- Au refus, la part en titres-restaurant est annulée et la carte cadeau recréditée. Le client reçoit le même e-mail que pour une annulation (src/MessageHandler/Order/CancelEdenredTransaction.php, src/MessageHandler/Order/ReleaseGiftCardHold.php, src/MessageHandler/Order/SendEmail.php).

> **Non vérifié :** au refus, le statut du paiement par carte n'est pas modifié par le code (il reste « autorisé »). Seule une annulation le fait passer à « annulé » (src/MessageHandler/Order/UpdateState.php). L'effet visible dans les écrans n'a pas été vérifié.

**Retard**
- Retarder une commande décale de N minutes (10 par défaut) l'heure de préparation, l'heure de collecte, l'heure de remise, le créneau promis au client et les horaires des tâches du coursier. Le client reçoit un e-mail (src/Action/Order/Delay.php, src/Utils/OrderTimelineCalculator.php, src/MessageHandler/Order/SendEmail.php).

**Restauration d'une commande annulée**
- Possible seulement pour une commande qui avait été acceptée puis annulée. Une commande refusée puis annulée ne peut pas être restaurée (src/Domain/Order/Workflow/Guard.php).
- La commande revient au statut « acceptée ». Les tâches déjà terminées redeviennent terminées, les autres reviennent à « à faire » (src/MessageHandler/Order/UpdateState.php).
- Les paiements sont remis au statut « autorisé ». Le code précise que cela ne fonctionne que pour les moyens de paiement en deux temps (réservation puis débit), comme la carte bancaire (src/MessageHandler/Order/UpdateState.php).

> **Non vérifié :** si la réservation sur la carte a expiré entre l'annulation et la restauration, le débit à la livraison peut échouer. Le code ne prévoit rien pour ce cas.

**Annulation par les tâches**
- Si toutes les tâches d'une livraison sont annulées, la commande liée est annulée automatiquement, sauf si elle était déjà annulée ou refusée (src/MessageHandler/Task/Command/CancelHandler.php).
- Pour une commande de repas, annuler une seule tâche ne modifie ni la commande ni son prix. Le code indique que seule la commande entière est censée être annulée (src/MessageHandler/Order/ProcessOrderAfterTaskCancellationHandler.php).

> **Non vérifié :** on ne sait pas si l'écran de dispatch empêche d'annuler une seule tâche d'une commande de repas, ni ce que voit alors le client.

**Livraisons de colis (stores)**
- Une livraison créée par un store est au statut « nouvelle ». Créée par un régulateur, elle est directement « acceptée » (src/Api/State/DeliveryCreateOrUpdateProcessor.php).
- Le store peut modifier ou annuler sa livraison tant qu'aucune tâche n'est affectée à un coursier. Ensuite, seul un régulateur peut intervenir. Les régulateurs sont avertis quand un store modifie ou annule (src/Api/State/DeliveryCreateOrUpdateProcessor.php, src/Action/Delivery/Cancel.php).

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
Il ne peut pas le faire lui-même. Le restaurant ou un régulateur annule avec le motif « demande du client ». La carte n'est pas débitée.

**Le client n'est pas venu chercher sa commande à emporter. Est-il débité ?**
Oui, si vous annulez avec le motif « client non présenté ». Ce motif n'existe pas pour une commande livrée.

**Le client était absent à la livraison. Peut-on le facturer ?**
Pas avec le motif « non présenté », réservé à l'emporter. Le coursier déclare l'échec de la remise (voir la page Livraison et incidents). Tant que la remise n'est pas terminée, la commande n'est pas terminée et la carte n'est pas débitée.

**Peut-on annuler une commande déjà livrée ?**
Non. Il faut passer par un remboursement (voir la page Paiement et remboursement).

**On a annulé par erreur, peut-on revenir en arrière ?**
Oui, si la commande avait été acceptée avant l'annulation : utilisez « restaurer ». Elle revient au statut « acceptée ».

**Que se passe-t-il si le restaurant n'accepte jamais une commande ?**
Le code lu ne contient aucun délai d'expiration. La commande reste « nouvelle » jusqu'à ce que quelqu'un agisse.

**Le restaurant est débordé, que faire ?**
Retarder la commande (le client est prévenu par e-mail), ou l'annuler avec le motif « coup de feu ».

## Sources
- config/packages/winzou_state_machine.yaml
- js/app/foodtech/dashboard/components/ModalContent.js
- src/Action/Delivery/Cancel.php
- src/Action/Order/Delay.php
- src/Api/State/DeliveryCreateOrUpdateProcessor.php
- src/Domain/Order/Workflow/Guard.php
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
- src/MessageHandler/Task/PickOrDrop.php
- src/Security/OrderActionsVoter.php
- src/Service/OrderManager.php
- src/Service/StripeManager.php
- src/Sylius/Order/OrderInterface.php
- src/Utils/OrderTimelineCalculator.php
- src/Validator/Constraints/OrderValidator.php
