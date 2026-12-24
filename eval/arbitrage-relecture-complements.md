# Arbitrage de la relecture des compléments

Date : 24/12/2026. Rapport arbitré : `relecture-complements.md` (commit `a57d0d7`). Chaque alerte a été vérifiée dans le code serveur et les écrans.

## Résultat

- 75 affirmations relues : 61 exactes, 8 incomplètes, 5 fausses (dont 4 sur l'argent), 1 invérifiable.
- Les 10 problèmes de la partie A et les 5 incohérences de la partie B sont confirmés. Aucune alerte rejetée.
- A8 : le refus de paiement ne s'applique pas avec Paygreen sur le site, mais l'état final de la commande n'a pas été testé. Signalé « Non vérifié » dans la page 50.
- L'affirmation invérifiable (notification si le coursier est déjà à moins de 300 m) est déjà formulée comme une possibilité (« peut ne pas partir »). Elle est laissée telle quelle.
- **Seuil « 0 affirmation fausse sur l'argent » : non atteint sur la version relue.** À revérifier sur la version corrigée.

B1 est corrigé avec A2, et B3 avec A4.

## Corrections

| Alerte | Page | Ancien texte | Nouveau texte |
|---|---|---|---|
| A1 | 20-tarification-et-frais.md | Jusqu'au seuil inclus, la règle vaut 0, | Jusqu'au seuil inclus, la règle ajoute 0 €, |
| A1 | 20-tarification-et-frais.md | Si aucune autre règle ne donne de prix, la livraison passe au prix provisoire de 0 €. Prévoyez une règle de base. | Si rien d'autre ne donne de prix, la livraison est à 0 €, avec ou sans incident selon le cas (voir les questions fréquentes). Prévoyez une règle de base. |
| A1 | 20-tarification-et-frais.md | Soit le store n'a pas de jeu de règles : aucun incident n'est créé. Soit aucune règle ne donne de prix (aucune ne correspond, ou seulement une règle par palier sous son seuil) : un incident « Prix à vérifier » doit exister. Dans les deux cas, corriger les règles ne suffit pas : les livraisons déjà créées restent à 0 €. | Les causes les plus fréquentes : le store n'a pas de jeu de règles, et aucun incident n'est créé. Ou aucune règle ne donne de prix (aucune ne correspond, ou seulement une règle par palier sous son seuil), et un incident « Prix à vérifier » doit exister. Ou bien les règles ont donné 0 €, par exemple une règle fixe à 0 €, un palier exactement à son seuil ou un pourcentage seul, et aucun incident n'est créé (src/Pricing/PriceCalculationVisitor.php). Dans tous les cas, corriger les règles ne suffit pas à changer les livraisons déjà créées. |
| A2 | 30-paiement-et-remboursement.md | **Pour un paiement en espèces, le logiciel ne déplace aucun argent** : la part du restaurant et les frais se règlent à la main. Sinon, | **Pour un paiement tout en espèces, le logiciel ne déplace aucun argent** : la part du restaurant et les frais se règlent à la main. **Carte cadeau complétée en espèces :** si le restaurant a un compte Stripe relié, le logiciel lui transfère toute sa part, même celle payée en espèces. La coopérative avance donc cet argent (src/Payment/Gateway/GiftCard.php, src/Service/GiftCard/GiftCardSettlement.php). Dans les autres cas, |
| A2 | 20-tarification-et-frais.md | pour un paiement en espèces, le logiciel ne verse et ne prélève rien. | pour un paiement tout en espèces, le logiciel ne verse et ne prélève rien. |
| A3 | 30-paiement-et-remboursement.md | les frais de plateforme sont prélevés au passage (src/Service/MercadopagoManager.php) ; | les frais de plateforme sont prélevés au passage (src/Service/MercadopagoManager.php) ;    - **Pawapay** : le logiciel ne reverse rien au restaurant, sa part se règle à la main (src/Service/PawapayManager.php ; recherche faite dans src/) ; |
| A4 | 10-commandes-et-annulation.md | marquez-la « terminée » sur le site : le client est débité aussi ( | marquez-la « terminée » sur le site : le client est débité aussi, y compris de la part Edenred ( |
| A4 | 10-commandes-et-annulation.md | ou marquez la commande « terminée ». Il n'existe pas | ou marquez la commande « terminée » : la part Edenred est alors débitée aussi. Ce motif n'existe pas |
| A5 | 30-paiement-et-remboursement.md | **Attention :** un repas sans titre-restaurant est toujours considéré comme réglé, même payé en espèces ou chez un restaurant sans compte relié. Ses frais ne sont pas dans le fichier Odoo : réclamez-les à part ( | **Attention :** un repas commandé à un seul restaurant, sans titre-restaurant, est considéré comme réglé, même payé en espèces ou chez un restaurant sans compte relié. Ses frais ne sont pas dans le fichier Odoo : réclamez-les à part. À l'inverse, une commande multi-restaurants y figure sans nom de client, avec son montant total à facturer, même si elle est déjà payée : vérifiez ces lignes avant de facturer ( |
| A6 | 20-tarification-et-frais.md | « Type de véhicule » et « remise à la porte » sont marqués « Obsolète » : ne les utilisez plus. | « Type de vélo » et « Dépôt au pas de la porte » sont classés « Obsolète » (sauf dans les « Règles héritées », décrites au point 3) : ne les utilisez plus. |
| A7 | 20-tarification-et-frais.md | d'une récompense de fidélité ou d'une promotion | d'une récompense de fidélité ou de parrainage, ou d'une promotion |
| A8 | 50-dispatch-et-creneaux.md | Avec Stripe ou Paygreen, la somme peut rester réservée. | Avec Stripe, ou Paygreen dans l'application, la somme peut rester réservée. |
| A8 | 50-dispatch-et-creneaux.md | À cette dernière étape, une commande gratuite passe quand même. | **Non vérifié :** avec Paygreen sur le site, ce refus ne s'applique pas. On ne sait pas, sans test, si la commande est enregistrée : vérifiez la commande et le paiement. À cette dernière étape, une commande gratuite passe quand même. |
| A9 | 50-dispatch-et-creneaux.md | un import de tâches (mais pas de livraisons) peut indiquer le coursier (src/Spreadsheet/TaskSpreadsheetParser.php) | un import peut indiquer le coursier (import de tâches) ou une tournée déjà affectée à un coursier (import de livraisons) (src/Spreadsheet/TaskSpreadsheetParser.php, src/Spreadsheet/DeliverySpreadsheetParser.php) |
| A9 | 50-dispatch-et-creneaux.md | ou bien le coursier est indiqué dans un import de tâches ou par un logiciel relié par l'API. | ou bien le choix est indiqué dans un import ou par un logiciel relié par l'API. |
| A10 | 30-paiement-et-remboursement.md | Si le restaurant a aussi un compte Stripe relié, la carte passe par Stripe, | Si Stripe est aussi configuré, et que le restaurant a un compte Stripe relié ou que l'installation ne l'exige pas, la carte passe par Stripe, |
| B2 | 10-commandes-et-annulation.md | S'il n'en reste aucun, le paiement est refusé. Ce blocage | S'il n'en reste aucun, le paiement est en principe refusé, mais l'argent peut déjà être bloqué ou pris (voir la page Dispatch et créneaux). Ce blocage |
| B4 | 10-commandes-et-annulation.md | Non. Il faut passer par un remboursement, depuis un incident sur la livraison (voir la page Paiement et remboursement). | Non. Il faut passer par un remboursement : depuis un incident sur la livraison si le moyen de paiement le permet, sinon chez le prestataire de paiement (voir la page Paiement et remboursement). |
| B5 | 20-tarification-et-frais.md | ne signale que celles où aucune règle ne correspond. | ne signale que celles où aucune règle ne donne de prix. |

## Contrôle contradictoire avant livraison

Chaque phrase corrigée a été confrontée dans le code aux cas qui pourraient la contredire : carte cadeau, espèces, multi-restaurants, Mercado Pago, Pawapay, Paygreen, Edenred, imports, livraisons récurrentes. Les 19 corrections sont maintenues. Trois autres phrases ont été précisées.

| N° | Page | Ancien texte | Nouveau texte |
|---|---|---|---|
| V1 | 10-commandes-et-annulation.md | si le moyen de paiement le permet, sinon chez le prestataire de paiement (voir la page Paiement et remboursement). | si le moyen de paiement le permet, sinon chez le prestataire de paiement, ou en rendant l'argent directement pour des espèces (voir la page Paiement et remboursement). |
| V2 | 30-paiement-et-remboursement.md | ou payée en tout ou en partie par carte cadeau, le paiement est toujours encaissé sur le compte de la coopérative. | ou payée en tout ou en partie par carte cadeau, le paiement par carte bancaire est toujours encaissé sur le compte de la coopérative. |
| V3 | 30-paiement-et-remboursement.md | Avec Mercado Pago, aucun transfert ne part : la coopérative garde tout et règle les restaurants à la main. | Avec Mercado Pago ou Pawapay, aucun transfert ne part : la coopérative garde tout et règle les restaurants à la main. |
