# Compléments issus du contrôle final

Date : 23/12/2026. Arbitrage des rapports `controle-final-argent.md` et `controle-final-autres.md` (commit `f4dc280`), puis compléments appliqués par Claude (session de suivi).

## Résultat du contrôle final

| | Pages 20 et 30, en entier | Pages 01, 10, 40, 50, lignes ajoutées | Total |
|---|---|---|---|
| Affirmations | 131 | 37 | 168 |
| Exactes | 107 | 29 | 136 |
| Incomplètes | 24 | 8 | 32 |
| Fausses | 0 | 0 | 0 |
| Invérifiables | 0 | 0 | 0 |

Arbitrage : 31 incomplètes complétées, 1 rejetée. 3 écarts avec la doc officielle ajoutés (N13, N18, N25).

## Alerte rejetée

- **Page 20, l. 67** : accepter une suggestion supprimerait les suppléments. À la création de l'incident, le serveur ajoute à la suggestion les suppléments déjà présents sur la commande, sauf si le coursier les a modifiés (src/Action/Incident/CreateIncident.php, scénario « pre-fill missing manual supplements » dans features/incidents.feature).

## Compléments appliqués

N5 et N21 : la phrase ajoutée a été placée en fin de ligne dans la page, pour la clarté.

| N° | Page | Ancien texte | Nouveau texte |
|---|---|---|---|
| N1 | 30 | Pour une livraison de store, il reste au statut « Nouveau ». | Pour une livraison de store, il reste au statut « Nouveau », sauf si un administrateur termine lui-même la commande depuis sa page : il passe alors à « Terminé », même sans argent reçu. |
| N2 | 30 | Le circuit dépend du prestataire, et le contrat ne joue qu'avec Stripe : | **Pour un paiement en espèces, le logiciel ne déplace aucun argent** : la part du restaurant et les frais se règlent à la main. Sinon, le circuit dépend du prestataire, et le contrat ne joue qu'avec Stripe : |
| N3 | 30 | que si tout est payé par carte (src/Service/PaygreenManager.php). | que si tout est payé par carte (src/Service/PaygreenManager.php). Si le restaurant a aussi un compte Stripe relié, la carte passe par Stripe, et seuls les titres-restaurant passent par Paygreen (src/Payment/GatewayResolver.php). |
| N4 | 30 | les installations qui n'exigent pas ce compte, et Mercado Pago | les installations qui n'exigent pas ce compte ou qui ont activé les espèces pour tous, et Mercado Pago |
| N4 | 30 | Dans ce cas, elle affiche moins que la somme due (src/Utils | Dans ce cas, elle affiche moins que la somme due. Elle retire aussi les remboursements, même ceux à la charge de la coopérative (src/Utils |
| N4 | 30 | il part donc une fois le compte relié ( | il part donc une fois le compte relié. Un transfert refusé par Stripe, lui, n'est pas retenté ( |
| N5 | 30 | - Commande multi-restaurants : le transfert part au moment du débit. | - Commande multi-restaurants, avec Stripe : le transfert part au moment du débit. Avec Mercado Pago, aucun transfert ne part : la coopérative garde tout et règle les restaurants à la main. |
| N6 | 30 | Ils ne peuvent donc pas être remboursés depuis le logiciel (src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Task/PickOrDrop.php). | Ils ne peuvent donc pas être remboursés depuis le logiciel (src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Task/PickOrDrop.php). - **Exception : le lien de paiement.** Un administrateur peut l'envoyer depuis la page de la commande. Le client qui paie ainsi est débité tout de suite, et le paiement passe à « Terminé ». **Attention :** la page « Facturation » compte quand même toute la commande comme restant à payer. Les formulaires publics de livraison font aussi payer en ligne (templates/order/item.html.twig, src/Controller/PublicController.php, src/Api/State/InvoiceLineItemAmountCalculator.php, src/Controller/EmbedController.php). |
| N7 | 30 | par exemple un repas dont les frais ont déjà été prélevés ( | par exemple un repas dont les frais ont déjà été prélevés. **Attention :** un repas sans titre-restaurant est toujours considéré comme réglé, même payé en espèces ou chez un restaurant sans compte relié. Ses frais ne sont pas dans le fichier Odoo : réclamez-les à part (src/Api/State/InvoiceLineItemAmountCalculator.php, |
| N8 | 30 | proportionnelle au montant remboursé ; | proportionnelle au montant remboursé. Si Stripe refuse cette reprise, l'erreur est seulement notée dans les journaux ; |
| N9 | 30 | utilisable chez le même restaurant (src/Api/State/CreateCreditNoteProcessor.php | utilisable chez le même restaurant. D'après le code, cela échoue pour une commande multi-restaurants (src/Api/State/CreateCreditNoteProcessor.php |
| N10 | 30 | \| Utilisation de Paygreen \| Fiche restaurant (administrateur), restaurant par restaurant \| | \| Utilisation de Paygreen \| À activer sur l'installation, puis sur chaque fiche restaurant (administrateur) \| |
| N11 | 30 | Avec Mercado Pago et Pawapay, il est en pratique débité dès la commande ( | Avec Mercado Pago et Pawapay, il est en pratique débité dès la commande. Un client de store qui paie par un lien de paiement est débité tout de suite (src/Controller/PublicController.php, |
| N12 | 30 | Soit, avec Stripe, il ne restait plus rien de réservé, par exemple parce que la réservation avait expiré : rien n'est noté ( | Soit, avec Stripe ou Paygreen, la réservation n'était plus valable, par exemple parce qu'elle avait expiré : rien n'est noté (src/Service/PaygreenManager.php, |
| N13 | 30 | - **Écart avec la doc officielle :** elle dit que l'argent part toujours du compte Stripe du restaurant | - **Écarts avec la doc officielle :** elle décrit un bouton de remboursement et un commentaire sur la page de la commande ; dans le logiciel, on passe par un incident, sans commentaire. Elle dit aussi que l'argent part toujours du compte Stripe du restaurant |
| N14 | 20 | \| Store \| Créer et modifier ses livraisons. | \| Store \| Créer ses livraisons, et les modifier tant qu'aucune tâche n'est affectée à un coursier. |
| N15 | 20 | Exception : la part payée en titre-restaurant | Exceptions : pour un paiement en espèces, le logiciel ne verse et ne prélève rien. La part payée en titre-restaurant |
| N16 | 20 | le poids, le type de véhicule, les colis, les adresses de collecte et de remise (zone, horaires, remise à la porte) et le créneau. | le poids, les colis, les adresses de collecte et de remise (zone, horaires) et le créneau. « Type de véhicule » et « remise à la porte » sont marqués « Obsolète » : ne les utilisez plus. Le véhicule compte toujours comme un vélo. |
| N17 | 20 | (src/Entity/Delivery/PricingRule.php, src/Pricing/PriceCalculationVisitor.php). La distance | (src/Entity/Delivery/PricingRule.php, src/Pricing/PriceCalculationVisitor.php). Il peut rester d'anciennes « Règles héritées », déconseillées : en mode « toutes les règles », elles comptent une fois jusqu'à deux points, et une fois par point au-delà. La distance |
| N18 | 20 | Plusieurs règles peuvent donc s'appliquer à la même livraison. | Plusieurs règles peuvent donc s'appliquer à la même livraison. **Écart avec la doc officielle :** elle dit qu'une seule règle s'applique ([Method of calculation](https://docs.coopcycle.org/en/admin/pricing_method_of_calculation)). |
| N19 | 20 | Jusqu'au seuil inclus, la règle vaut 0. | Jusqu'au seuil inclus, la règle vaut 0, **mais compte comme trouvée** : en mode « première règle », les suivantes ne sont pas lues. Si aucune autre règle ne donne de prix, la livraison passe au prix provisoire de 0 €. Prévoyez une règle de base. |
| N20 | 20 | une majoration ou une remise appliquée au sous-total déjà calculé par les lignes précédentes | une majoration ou une remise. Dans une règle « livraison entière », elle porte sur le prix de tous les points et des règles « livraison entière » placées avant. Dans une règle « par point », elle ne porte que sur le prix de ce point |
| N21 | 20 | la livraison est créée quand même, au prix provisoire de **0**. | la livraison est créée quand même, au prix provisoire de **0**. Exception : un formulaire public de livraison refuse la demande, sans créer ni livraison ni incident (src/Controller/EmbedController.php). |
| N22 | 20 | Les règles qui dépendent du créneau ne s'appliquent alors pas ( | Une règle « créneau égal à » ne s'applique alors pas, mais une règle « créneau différent de » s'applique : la doc officielle la conseille en secours ([Pricing rule](https://docs.coopcycle.org/en/admin/pricing_rule)) (src/ExpressionLanguage/TaskExpressionLanguageVisitor.php, |
| N23 | 20 | Soit aucune règle ne correspond : un incident | Soit aucune règle ne donne de prix (aucune ne correspond, ou seulement une règle par palier sous son seuil) : un incident |
| N24 | 20 | La coopérative, si la case est cochée ou s'il s'agit d'un avoir, | La coopérative, si la case est cochée, ou s'il s'agit d'un avoir, d'une récompense de fidélité ou d'une promotion créée pour toute la plateforme, |
| N25 | 20 | Par défaut, un nouveau contrat a tous ses montants | **Écart avec la doc officielle :** elle demande d'activer ou non le montant variable pour le client et pour le restaurant en même temps ([Settlement](https://docs.coopcycle.org/en/food-tech/restaurants/general-settings/#settlement)). Le logiciel accepte deux choix différents (src/Sylius/OrderProcessing/OrderFeeProcessor.php).  Par défaut, un nouveau contrat a tous ses montants |
| N26 | 01 | Exception : avec Mercado Pago ou Pawapay, la carte est en pratique débitée dès la commande, qu'elle accepte ou non le débit différé ( | Exception : avec Mercado Pago, la carte est en pratique débitée dès la commande, qu'elle accepte ou non le débit différé. Avec Pawapay (paiement par téléphone, au Ghana), le client est aussi débité dès la commande ( |
| N26 | 10 | ou si la carte avait déjà été débitée à la commande ( | ou si le client avait déjà été débité à la commande ( |
| N26 | 10 | sauf avec Mercado Pago ou Pawapay, où la carte l'est en pratique dès la commande | sauf avec Mercado Pago ou Pawapay, où le client est en pratique débité dès la commande |
| N26 | 10 | sauf si elle l'a déjà été à la commande : avec Mercado Pago ou Pawapay, c'est en pratique le cas de toutes les cartes | sauf si le client a déjà été débité à la commande : c'est en pratique toujours le cas avec Mercado Pago ou Pawapay |
| N26 | 10 | sauf avec Mercado Pago ou Pawapay, où elle l'est en pratique dès la commande | sauf avec Mercado Pago ou Pawapay, où le client est en pratique débité dès la commande |
| N27 | 10 | Aucun produit du panier ne doit être désactivé. | Aucun produit du panier ne doit être désactivé. Pour une livraison, l'adresse doit être renseignée et dans la zone du restaurant (src/Validator/Constraints/ShippingAddressValidator.php). |
| N27 | 10 | Le créneau choisi ne doit pas être passé ni, | Le créneau choisi ne doit pas avoir commencé ni, |
| N28 | 10 | le propose encore : annulez depuis l'application ( | le propose encore : annulez depuis l'application. Si vous n'y avez pas accès (régulateur) ou si la commande est multi-restaurants, marquez-la « terminée » sur le site : le client est débité aussi ( |
| N28 | 10 | passez par l'application du restaurant. Il n'existe pas | passez par l'application du restaurant, ou marquez la commande « terminée ». Il n'existe pas |
| N29 | 10 | Tout dépend de ce que fait le coursier quand il signale | Tout dépend de la remise : terminée ou non. Le coursier choisit quand il signale |
| N29 | 10 | comme pour une remise réussie (coopcycle-app | comme pour une remise réussie. Un régulateur peut aussi terminer la remise plus tard depuis le tableau de dispatch, avec le même effet (coopcycle-app |
| N26 | 40 | où la carte l'est en pratique dès la commande | où le client est en pratique débité dès la commande |
| N30 | 40 | Pas de notification si la commande a été passée | La surveillance commence quand la collecte est terminée : si le coursier est déjà à moins de 300 m à ce moment, la notification peut ne pas partir. Pas de notification non plus si la commande a été passée |
| N31 | 50 | avec trois exceptions : un fichier d'import peut indiquer le coursier (src/Spreadsheet/TaskSpreadsheetParser.php), | avec quatre exceptions : un import de tâches (mais pas de livraisons) peut indiquer le coursier (src/Spreadsheet/TaskSpreadsheetParser.php), un logiciel relié par l'API aussi (src/Api/State/DeliveryProcessor.php), |
| N32 | 50 | Avec Stripe sur le site, la somme peut alors rester réservée sur la carte : le logiciel ne la libère pas. | **Mais l'argent peut déjà être bloqué ou pris, et le logiciel ne le rend pas.** Avec Stripe ou Paygreen, la somme peut rester réservée. Avec Pawapay, ou Mercado Pago dans l'application, le client est déjà débité : remboursez-le chez le prestataire. |
| N32 | 50 | (src/MessageHandler/Order/Command/CheckoutHandler.php, src/Controller/StripeController.php). | (src/MessageHandler/Order/Command/CheckoutHandler.php, src/Controller/StripeController.php, src/Controller/PaygreenController.php, src/Controller/PawapayController.php, src/Action/Order/Pay.php). |
| N33 | 50 | mais ce mode n'a pas d'effet en créneaux fixes, ni si le restaurant a | mais ce mode ne change pas les créneaux proposés en créneaux fixes, et n'a aucun effet si le restaurant a |

## Mise en cohérence entre les pages

Après les compléments, les 6 pages ont été comparées entre elles. N1 contredisait deux autres phrases de la page 30 (R2, R3). R1, R4 et R5 précisent Pawapay, qui n'est pas une carte. R6 et R7 alignent la page 50 sur ses quatre exceptions. R8 couvre aussi une règle par palier sous son seuil.

| N° | Page | Ancien texte | Nouveau texte |
|---|---|---|---|
| R1 | 30-paiement-et-remboursement.md | Exception : une carte débitée dès la commande avec Mercado Pago ou Pawapay (voir plus bas) | Exception : avec Mercado Pago ou Pawapay, le client est en pratique débité dès la commande (voir plus bas) |
| R2 | 30-paiement-et-remboursement.md | Ils ne peuvent donc pas être remboursés depuis le logiciel (src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Task/PickOrDrop.php). | Ils ne peuvent donc pas être remboursés depuis le logiciel. Si un administrateur termine lui-même la commande depuis sa page, ils passent à « Terminé » sans que l'argent ait été reçu. Le logiciel propose alors un remboursement, mais il ne peut pas aboutir : rien n'a été encaissé en ligne (src/Controller/Utils/IncidentTrait.php, src/MessageHandler/Task/PickOrDrop.php, src/MessageHandler/Order/UpdateState.php, src/Service/StripeManager.php). |
| R3 | 30-paiement-et-remboursement.md | Le logiciel ne note pas que l'argent a été reçu : ce paiement reste lui aussi au statut « Nouveau » | Le logiciel ne note pas que l'argent a été reçu : ce paiement suit la même règle, « Nouveau », sauf si un administrateur termine lui-même la commande |
| R4 | 30-paiement-et-remboursement.md | \| Prestataire de paiement par carte : Stripe, Mercado Pago ou Pawapay (Ghana) \| | \| Prestataire de paiement en ligne : Stripe ou Mercado Pago (carte), ou Pawapay (paiement par téléphone, Ghana) \| |
| R5 | 30-paiement-et-remboursement.md | Si la carte a été débitée dès la commande (Mercado Pago), remboursez depuis Mercado Pago. | Si le client a été débité dès la commande (Mercado Pago, Pawapay), remboursez-le depuis le compte du prestataire. Si un client de store a payé par un lien de paiement, il est déjà débité : le remboursement est proposé depuis un incident (src/Controller/PublicController.php, src/Controller/Utils/IncidentTrait.php). |
| R6 | 50-dispatch-et-creneaux.md | Dans les autres cas, non. L'optimisation | Dans les autres cas, non : le choix du coursier vient d'une personne ou d'un autre logiciel. C'est le régulateur qui affecte, ou le coursier qui scanne un colis, ou bien le coursier est indiqué dans un import de tâches ou par un logiciel relié par l'API. L'optimisation |
| R7 | 50-dispatch-et-creneaux.md | sauf si elle l'a déjà été automatiquement au « Livreur·euse par défaut » du store (src/Entity/Listener/DeliveryListener.php). | sauf si elle l'est déjà (voir les quatre exceptions en haut de page). |
| R8 | 50-dispatch-et-creneaux.md | si aucune règle du jeu utilisé ne correspond, | si aucune règle du jeu utilisé ne donne de prix, |
| R8 | 40-livraison-et-incidents.md | mais qu'aucune règle ne correspond. | mais qu'aucune règle ne donne de prix. |
| R8 | 20-tarification-et-frais.md | S'il a un jeu de règles mais qu'aucune règle ne correspond, | S'il a un jeu de règles mais qu'aucune règle ne donne de prix, |
| R8 | 20-tarification-et-frais.md | Si un jeu de règles existe mais qu'aucune règle ne correspond, | Si un jeu de règles existe mais qu'aucune règle ne donne de prix, |
| R8 | 01-glossaire.md | aucune règle de prix ne correspond, | aucune règle ne donne de prix, |
