# Réponses d'après la documentation

Source unique : les 6 pages de ce dossier.

## 1. Un client peut-il annuler lui-même sa commande ?

**Réponse :** Non. Le client peut composer, payer et consulter sa commande, mais il n'a aucune action d'annulation. Il doit s'adresser au restaurant ou à la coopérative : le restaurant ou un régulateur choisit le motif « demande du client », en refusant la commande si elle est encore « nouvelle », ou en l'annulant si elle est déjà acceptée.

**Conditions et exceptions :**
- Commande multi-restaurants : c'est un administrateur qui la refuse ou l'annule, sans motif, depuis la page de la commande.
- Une commande terminée ne peut plus être annulée, par personne.
- La carte n'est pas débitée, sauf si le client l'a déjà été à la commande (en pratique toujours le cas avec Mercado Pago et Pawapay).
- Si le « client » est un store (livraison de colis) : il peut annuler lui-même sa livraison tant qu'aucune tâche n'est affectée à un coursier.
- La doc officielle de CoopCycle dit le contraire ; notre page signale cet écart et précise que le logiciel ne donne pas cette action au client.

**Où :** `10-commandes-et-annulation.md`, sections « Qui peut faire quoi », « Quand peut-on annuler ? », « Livraisons de colis (stores) » et question fréquente « Un client veut annuler sa commande, comment faire ? ».

## 2. Si on annule après que le coursier a terminé ses tâches, que se passe-t-il ?

**Réponse :** Si la remise d'un repas est terminée, la commande passe automatiquement à « terminée » et ne peut plus être annulée : il faut passer par un remboursement. Si seule la collecte est faite, la commande peut encore être annulée : toutes les tâches sont alors annulées, même celles déjà terminées ou en échec, et la carte n'est pas débitée.

**Conditions et exceptions :**
- Livraison de colis à plusieurs remises : la commande est « terminée » dès la première remise faite. Un régulateur peut encore annuler une autre tâche, non terminée, et le prix est recalculé (sauf prix saisi à la main, prix provisoire de 0 €, formulaire public ou devis confirmé par l'API). Le logiciel refuse seulement l'annulation qui ne laisserait plus aucune tâche active.
- Livraison de store non payée en ligne : rien à rembourser dans le logiciel. On corrige le prix, ou la facture si elle est déjà faite.
- Client déjà débité avant l'annulation (Mercado Pago, Pawapay, lien de paiement) : l'annulation ne lui rend pas l'argent.

**Où :** `10-commandes-et-annulation.md`, sections « Comment ça marche » (étape 7), « Quand peut-on annuler ? », « Ce que l'annulation déclenche », « Annulation par les tâches » et question fréquente « Peut-on annuler une commande déjà livrée ? » ; `40-livraison-et-incidents.md`, section « Incidents » (action « annuler la tâche »).

## 3. Peut-on restaurer une commande annulée par erreur ?

**Réponse :** Oui, pour un repas d'un seul restaurant qui avait été accepté avant d'être annulé : on utilise « restaurer » sur le tableau de bord du site. La commande revient au statut « acceptée ». Les tâches déjà terminées le redeviennent, les autres reviennent à « à faire ».

**Conditions et exceptions :**
- Impossible pour une commande refusée puis annulée.
- Aucun écran ne le permet pour une livraison de colis. Restaurer ses tâches ne suffit pas : la commande reste « annulée » et n'est pas facturée. Il vaut mieux recréer la livraison, par exemple avec « Cloner » sur la page de la commande.
- Aucun écran non plus pour une commande multi-restaurants, « d'après le code ».
- Les parts payées par carte cadeau ou Edenred ne seront plus débitées, même si elles s'affichent « autorisé ». Exception : après une annulation « client non présenté », la carte cadeau a bien été débitée.
- Avec Stripe, la somme réservée est rendue 7 jours après la commande, et restaurer ne crée pas de nouvelle réservation. Passé ce délai, il n'y a plus rien à débiter, même si le paiement finit par s'afficher « Terminé ».

**Où :** `10-commandes-et-annulation.md`, section « Restauration d'une commande annulée » et question fréquente « On a annulé par erreur, peut-on revenir en arrière ? ».

## 4. Le restaurant peut-il retirer ou remplacer un article en rupture ?

**Réponse partielle.** La doc ne décrit aucune action pour retirer ou remplacer un article dans une commande déjà passée : elle n'apparaît pas dans la liste des actions du restaurateur, mais la doc ne dit pas non plus que c'est impossible. Elle décrit seulement deux autres voies : annuler toute la commande avec le motif « rupture de stock » (ou la refuser si elle est encore « nouvelle »), ou, après la livraison, faire rembourser le plat manquant par un régulateur (remboursement partiel depuis un incident) ou lui faire créer un avoir.

**Conditions et exceptions :**
- Le restaurateur ne peut pas rembourser lui-même.
- Le remboursement partiel à l'écran n'est pas possible pour une commande à emporter, les titres-restaurant, les espèces, ni avec Paygreen, Mercado Pago ou Pawapay. Il faut alors passer par le prestataire de paiement (ou rendre l'argent pour des espèces), ou faire un avoir.
- Un panier qui contient un produit désactivé est bloqué avant le paiement. La caisse Zelty peut activer ou désactiver des produits.

**Ce qui manque :** si l'on peut modifier le contenu d'une commande passée, si un remplacement est prévu (et avec quel effet sur le prix), et comment un restaurant sans Zelty désactive un produit.

**Où :** `10-commandes-et-annulation.md`, sections « Qui peut faire quoi », « Comment ça marche » (étape 1) et « Les motifs d'annulation » ; `30-paiement-et-remboursement.md`, section « Qui peut faire quoi » et question fréquente « Comment rembourser seulement un plat manquant ? ».

## 5. Comment est calculé le prix d'une livraison B2B ?

**Réponse :** Le prix d'une livraison de colis (store) est calculé par un jeu de règles : celui choisi par un régulateur pour cette livraison, sinon celui déjà choisi pour la commande, sinon celui du store. Chaque règle a une condition (distance, poids, colis, zone, horaires, créneau…) et un prix (fixe, par palier, par colis ou en pourcentage). Elle s'applique à la livraison entière ou à chaque point, puis tous les résultats sont additionnés.

**Conditions et exceptions :**
- Deux modes : « toutes les règles qui correspondent », ou « la première règle qui correspond ». Dans ce second mode, une règle au plus compte pour la livraison entière **et** une au plus pour chaque point.
- La distance ne s'utilise que dans une règle « livraison entière », le créneau que dans une règle « par point » (cas particulier : les anciennes « Règles héritées », déconseillées).
- Un régulateur peut remplacer le calcul par un prix saisi à la main, ou ajouter des suppléments. Le store ne peut faire ni l'un ni l'autre.
- Une livraison récurrente peut avoir son propre prix fixe ou son propre jeu de règles.
- Sans jeu de règles, ou si aucune règle ne donne de prix, la livraison est créée à 0 € (voir question 6).

**Où :** `20-tarification-et-frais.md`, sections « Livraison de colis (store) », « Qui peut faire quoi » et « Quand le prix ne peut pas être calculé ». Les montants eux-mêmes dépendent des règles de votre coopérative et ne sont pas dans la doc.

## 6. Pourquoi j'ai le message « le prix n'a pas pu être calculé » ?

**Réponse :** Le formulaire de livraison affiche ce message quand aucun jeu de règles de prix n'est configuré, ni pour la livraison, ni pour le store. La livraison est alors créée à 0 €, sans incident, et ce 0 € ne se corrige jamais tout seul. Il faut qu'un administrateur attribue un jeu de règles au store, et qu'un régulateur corrige le prix de chaque livraison déjà créée (« Appliquer le nouveau prix », autre tarification ou prix saisi).

**Conditions et exceptions :**
- Autre cas d'échec du calcul : un jeu de règles existe, mais aucune règle ne donne de prix (aucune ne correspond, ou seulement une règle par palier sous son seuil). La livraison est aussi à 0 €, mais un incident « Prix à vérifier » est ouvert sur la collecte.
- Une livraison créée sans ce formulaire (API, import, récurrence) n'affiche rien et peut être facturée 0 €.
- Un formulaire public de livraison refuse la demande dans les deux cas, sans créer de livraison.
- Pour un repas dont les frais de livraison sont variables, un calcul échoué est remplacé par le montant fixe du contrat.

**Réponse partielle sur un point :** la doc rattache ce message au cas « aucun jeu de règles ». Elle ne dit pas si le formulaire l'affiche aussi quand un jeu de règles existe mais qu'aucune règle ne donne de prix.

**Où :** `20-tarification-et-frais.md`, section « Quand le prix ne peut pas être calculé » et question fréquente « Une livraison est à 0 €, est-ce normal ? » ; `01-glossaire.md`, entrées « Incident » et « Jeu de règles de prix ».

## 7. Combien la coopérative prélève-t-elle à un restaurant sur une commande ?

**Réponse :** Il n'y a pas de montant unique : tout dépend du contrat du restaurant. Les frais de plateforme = total des produits × taux de commission (livraison ou à emporter), plus le montant de livraison facturé au restaurant, plus le pourboire (commande livrée seulement), plus certains frais de contenants réutilisables, moins les promotions qui réduisent la commission. Exemple fictif de la doc : produits 30 €, commission 20 %, livraison 3 €, pourboire 2 € = 11 €.

**Conditions et exceptions :**
- Le résultat n'est jamais négatif. À l'emporter, le montant de livraison vaut 0 et le pourboire reste dans la part du restaurant.
- Avec Stripe, le restaurant paie en plus les frais de paiement en ligne, sauf si le contrat les met à la charge de la coopérative ou si la commande est multi-restaurants.
- Paiement tout en espèces : le logiciel ne prélève rien, les frais se règlent à la main.
- Titre-restaurant : rien n'est prélevé au passage, ni sur le titre ni sur le complément par carte. La coopérative facture ses frais à part.
- Paygreen : si le client choisit Conecs, Swile ou Restoflash puis paie tout par carte, Apple Pay ou Google Pay, aucun frais n'est prélevé d'après le code. Il faut les réclamer au restaurant.
- Commande multi-restaurants ou passée avec un compte entreprise : les taux viennent du contrat du hub ou du groupe de restaurants.
- Un nouveau contrat a tous ses montants et taux à 0 par défaut.

**Ce qui manque :** les taux de votre coopérative ne sont pas dans la doc. Il faut lire le contrat du restaurant.

**Où :** `20-tarification-et-frais.md`, sections « Commande de repas » (étapes 3 et 4, et exemple), « Pourboire » et « Ce qui dépend de votre coopérative » ; `30-paiement-et-remboursement.md`, sections « Comment ça marche » (étape 5, « Répartition ») et « Titres-restaurant ».

## 8. Si l'adresse change, le prix est-il recalculé ?

**Réponse :** Pour une livraison de colis, cela dépend de qui fait le changement. Si le store modifie sa livraison, ou si un régulateur corrige l'adresse depuis un incident « Adresse à vérifier », le prix est recalculé. Si un régulateur modifie directement la livraison, l'ancien prix est gardé, sauf s'il demande le recalcul. Pour un repas, corriger l'adresse depuis un incident ne change pas le prix.

**Conditions et exceptions :**
- Trois prix ne bougent pas d'eux-mêmes : un prix saisi à la main, le prix provisoire de 0 €, et le prix d'une commande venue d'un formulaire public ou d'un devis confirmé par l'API.
- Accepter une suggestion de modification depuis un incident force le recalcul et remplace même ces trois prix. Vérifiez alors le prix : d'après le code, il peut passer à 0 € (livraison sans store, ou aucun jeu de règles).
- Le store ne peut plus modifier sa livraison dès qu'une tâche est affectée à un coursier (exception d'après le code : modification envoyée par Woopit).
- La correction d'adresse depuis un incident n'est plus proposée si la tâche est déjà « terminée ».
- Si le client a déjà payé en ligne, changer le prix ne change pas la somme prise sur sa carte.

**Où :** `20-tarification-et-frais.md`, sections « Quand le prix est recalculé » et « Différence de prix appliquée depuis un incident » ; `40-livraison-et-incidents.md`, section « Incidents » et question fréquente « Comment corriger une mauvaise adresse ? » ; `10-commandes-et-annulation.md`, section « Livraisons de colis (stores) ».

## 9. Une livraison annulée plusieurs jours après est-elle quand même facturée ?

**Réponse :** Ce n'est pas le délai qui compte, mais le statut de la commande. Si elle n'est pas « terminée », on peut l'annuler à tout moment, sans frais prévus par le logiciel, et elle ne figure pas dans la page « Facturation », qui ne liste que les commandes « terminées ». Si elle est déjà « terminée », elle ne peut plus être annulée et reste donc à facturer : il faut corriger le prix, ou la facture si elle est déjà faite.

**Conditions et exceptions :**
- Les commandes dont toutes les tâches sont annulées et les livraisons de colis sans store ne figurent pas non plus dans la page « Facturation ».
- Si une seule tâche d'une livraison de colis est annulée, la livraison reste active et son prix est recalculé (sauf prix saisi à la main, prix provisoire de 0 €, formulaire public ou devis confirmé par l'API).
- Un client qui a déjà payé par un lien de paiement reste débité après l'annulation. Il faut le rembourser avant d'annuler.
- Évitez de changer un prix après l'export vers Odoo : la facture et l'historique ne correspondraient plus.
- Si votre coopérative a une politique d'annulation (délai, frais), elle s'applique en dehors du logiciel. La doc ne la contient pas.

**Où :** `10-commandes-et-annulation.md`, sections « Quand peut-on annuler ? », « Annulation par les tâches », « Ce qui dépend de votre coopérative » et question fréquente « Peut-on annuler une commande déjà livrée ? » ; `30-paiement-et-remboursement.md`, sections « Livraisons de colis (stores) » et « Rembourser ».

## 10. Quand le client est-il réellement débité ?

**Réponse :** À la commande, la somme est seulement réservée sur la carte. Le client est débité quand la commande passe à « terminée » : quand le coursier termine la remise, ou quand le retrait est marqué pour l'emporter.

**Conditions et exceptions :**
- Mercado Pago et Pawapay : le client est en pratique débité dès la commande.
- Lien de paiement (livraison de store) : débité tout de suite.
- Formulaire public de livraison avec Stripe : somme réservée, puis débitée quand la commande est terminée.
- Commande à emporter annulée avec le motif « client non présenté » : débité au moment de l'annulation, sauf la part Edenred et les espèces.
- Une livraison commandée par un store n'est pas payée en ligne par défaut : elle est facturée plus tard.
- Si le débit échoue, le logiciel ne réessaie pas et le paiement peut quand même s'afficher « Terminé ». Il faut le traiter à la main avec le prestataire de paiement.

**Où :** `30-paiement-et-remboursement.md`, sections « Comment ça marche » (étapes 1 et 4), « Débit », « Mercado Pago », « Livraisons de colis (stores) » et question fréquente « Quand le client est-il réellement débité ? ».

## 11. Comment rembourser un client, en tout ou en partie ?

**Réponse :** Un régulateur ou un administrateur rembourse depuis un incident ouvert, et de nulle part ailleurs à l'écran. Il choisit le paiement, puis le montant : l'écran propose ce qui n'est pas encore remboursé, à garder pour tout rendre ou à baisser pour un remboursement partiel. Il vérifie enfin la partie responsable, car « Marchand » est présélectionné, pas « Plateforme ».

**Conditions et exceptions :**
- Seul un paiement déjà débité se rembourse. Une commande en cours s'annule. Exception : une livraison de store payée par un lien de paiement peut être remboursée avant la fin. Il faut le faire **avant** d'annuler ou de mettre le prix à 0 €.
- Plusieurs paiements : les rembourser un par un, le bouton « Rembourser la totalité » est toujours grisé.
- Pas possible depuis les écrans : Edenred, tout paiement passé par Paygreen, Mercado Pago, Pawapay, espèces, commande annulée, commande à emporter. Il faut passer par le prestataire, ou rendre l'argent directement.
- Carte cadeau : la somme est recréditée sur la carte, pas rendue en argent, et cela ne marche qu'une fois par paiement. Remboursez donc en une seule fois.
- Le statut du paiement reste « Terminé » après un remboursement. Il faut regarder le « montant remboursé » sur la commande.
- Autre solution pour un repas : un avoir (code promotionnel).

**Où :** `30-paiement-et-remboursement.md`, sections « Rembourser », « Ce qui ne se rembourse pas depuis les écrans du logiciel », « Effets d'un remboursement », « Après un remboursement » et « Avoirs ».

## 12. Que se passe-t-il pour le paiement si la livraison échoue (client absent à domicile) ?

**Réponse :** Pour un repas, si la remise n'est pas terminée, la commande ne l'est pas non plus et la carte n'est pas débitée tant que personne n'agit. Le régulateur décide ensuite de reprogrammer la tâche ou d'annuler la commande. Mais si le coursier coche « Valider la tâche » en signalant l'incident, ou si un régulateur termine la remise plus tard, la commande passe à « terminée » et la carte est débitée comme pour une remise réussie.

**Conditions et exceptions :**
- Mercado Pago et Pawapay : le client est en pratique déjà débité dès la commande. L'annulation ne lui rend pas l'argent.
- Le motif d'annulation « client non présenté », qui débite le client, est réservé à l'emporter. Le logiciel le refuse pour une commande livrée.
- Si la commande est annulée, le logiciel ne libère pas lui-même la somme réservée. Avec Stripe, elle est rendue 7 jours après la commande.

**Réponse partielle pour les livraisons de colis :** la doc dit qu'un échec envoie un e-mail aux responsables du store, et qu'une livraison de store n'est pas payée en ligne par défaut. Elle ne dit pas clairement si la commande est facturée au store quand la remise a échoué.

**Où :** `10-commandes-et-annulation.md`, sections « Les motifs d'annulation », « La somme réservée sur la carte après une annulation » et question fréquente « Le client était absent à la livraison. Peut-on le facturer ? » ; `40-livraison-et-incidents.md`, section « Échec d'une tâche » et question fréquente « Le client était absent, que se passe-t-il ? ».

## 13. Le paiement en espèces est-il possible ?

**Réponse :** Oui, si la coopérative l'a activé : soit pour toute l'installation, soit au choix sur la fiche d'un restaurant ou d'un store. Il est valable en livraison comme à emporter. Sur le site, le client voit « Espèces » au moment de payer.

**Conditions et exceptions :**
- Activé seulement par fiche : proposé pour une commande d'un seul restaurant où l'option est activée, ou pour une livraison d'un store où l'option est activée.
- Activé pour tous : proposé pour toutes les commandes, sauf si une carte cadeau couvre déjà tout le montant, ou pour une commande multi-restaurants avec Pawapay.
- Non vérifié dans la doc : hors Mexique et Argentine, choisir les espèces sur le site peut afficher une erreur si l'option n'est pas aussi activée sur la fiche du restaurant. Pour une commande multi-restaurants ou un formulaire public, l'erreur peut apparaître même avec cette option.
- Si les espèces sont activées pour toute l'installation, la commande en invité (sans compte) n'est pas proposée comme réglage.
- Pour un paiement tout en espèces, le logiciel ne déplace aucun argent : la part du restaurant et les frais se règlent à la main. Un remboursement se fait aussi directement, hors du logiciel.

**Où :** `30-paiement-et-remboursement.md`, sections « Espèces à la livraison », « Livraisons de colis (stores) », « Comment ça marche » (étape 5) et « Ce qui dépend de votre coopérative » ; `01-glossaire.md`, entrées « Client » et « Paiement à la livraison ».

## 14. Que doit faire un coursier si le client est absent ?

**Réponse partielle.** Dans l'application, le coursier signale un incident avec le motif « client absent », **sans** cocher « Valider la tâche ». La tâche garde alors son statut et le régulateur décide de la suite : reprogrammer, ou annuler la commande.

**Conditions et exceptions :**
- S'il coche « Valider la tâche », la remise passe à « terminée ». Pour un repas, la commande est alors terminée et le client débité comme pour une remise réussie.
- Pour signaler l'incident, il glisse la tâche vers la gauche dans l'application.
- L'application ne permet pas de déclarer un échec. Cela se fait depuis le site web, sans motif demandé, et n'ouvre pas d'incident à lui seul.
- La liste des motifs peut être différente si le store ou le restaurant a sa propre liste.

**Ce qui manque :** la doc ne donne aucune consigne de terrain : combien de temps attendre, s'il faut appeler le client, si l'on peut laisser la commande sur place ou à un voisin, et que faire du repas ou du colis non remis.

**Où :** `40-livraison-et-incidents.md`, sections « Échec d'une tâche » et « Incidents », et question fréquente « Le client était absent, que se passe-t-il ? ».

## 15. Comment relivrer une course échouée, et est-elle refacturée ?

**Réponse partielle.** Pour relivrer, un régulateur reprogramme la tâche à de nouveaux horaires, depuis un incident ou avec « Replannifier » dans le tableau de dispatch. La tâche revient à « à faire » et perd son coursier : il faut la réaffecter. Pour la refacturation, la doc ne donne pas de réponse explicite : elle ne cite pas la reprogrammation parmi les cas où le prix est recalculé, et n'indique aucun supplément automatique.

**Conditions et exceptions :**
- Une tâche en échec se reprogramme, elle ne se restaure pas.
- Un échec n'ouvre pas d'incident à lui seul.
- Depuis un incident, reprogrammer n'est plus proposé si la tâche est déjà « terminée » (par exemple si le coursier a coché « Valider la tâche »).
- Une tâche annulée peut encore être reprogrammée, mais une commande annulée n'est pas rétablie et le prix n'est pas recalculé.
- Pour faire payer le second passage d'une livraison de colis rattachée à un store et non annulée, un régulateur peut ajouter un montant depuis l'incident (« différence de prix »). Pour un repas, ce bouton est grisé.

**Ce qui manque :** une règle disant si un second passage doit être facturé, à qui et à quel prix. C'est à fixer par votre coopérative.

**Où :** `40-livraison-et-incidents.md`, sections « Ordre et statuts des tâches », « Échec d'une tâche » et « Incidents » (actions possibles) ; `50-dispatch-et-creneaux.md`, section « Affectation » et question fréquente « Faut-il réaffecter une tâche reprogrammée ? » ; `20-tarification-et-frais.md`, sections « Quand le prix est recalculé » et « Différence de prix appliquée depuis un incident ».

## 16. Un incident peut-il modifier le prix, et la TVA est-elle incluse ?

**Réponse partielle.** Oui pour le prix d'une livraison de colis rattachée à un store : depuis l'incident, un régulateur peut ajouter ou retirer un montant. Déclarer un incident ne change rien à lui seul, c'est l'action du régulateur qui modifie le prix. Pour la TVA, la doc dit que cette différence de prix est taxée au taux « service », ou exonérée si le réglage « Assujetti à la TVA » est désactivé, mais pas si le montant saisi est TTC ou hors taxes.

**Conditions et exceptions :**
- La commande ne doit pas être annulée, et le total ne peut pas devenir négatif.
- Pour un repas ou une livraison sans store, le bouton est grisé. Pour un repas, on fait un avoir ou un remboursement. Pour une livraison sans store, un remboursement une fois la commande terminée.
- Annuler la tâche, corriger l'adresse ou accepter une suggestion depuis l'incident recalcule aussi le prix d'une livraison de colis. Les deux premières actions ne touchent pas un prix saisi à la main, le prix provisoire de 0 €, ni celui d'un formulaire public ou d'un devis confirmé par l'API.
- Si le client a déjà payé en ligne, changer le prix ne change pas la somme prise sur sa carte.
- La doc officielle de CoopCycle dit qu'un incident ne peut pas encore changer le prix ; notre page signale cet écart.

**Ce qui manque :** si le montant saisi dans l'incident inclut la TVA. La doc indique que les taxes sont comprises dans les prix (sauf en Colombie-Britannique), mais elle le dit pour les commandes de repas, pas pour ce montant.

**Où :** `20-tarification-et-frais.md`, sections « Différence de prix appliquée depuis un incident », « TVA » et « Commande de repas » (étape 1) ; `40-livraison-et-incidents.md`, section « Incidents ».

## 17. Le client est-il prévenu quand le coursier approche ?

**Réponse :** Oui, dans certains cas. Quand le coursier arrive à moins de 300 m du point de remise, le client de la commande reçoit une notification dans l'application, s'il a un compte et si la tâche est toujours affectée à un coursier. Ce n'est pas un SMS.

**Conditions et exceptions :**
- Livraison créée par un store : personne ne reçoit cette notification, car aucun client n'est enregistré.
- Formulaire public : le « client » est la personne qui a rempli le formulaire.
- Pas de notification si un régulateur a passé la commande pour le compte du client.
- La surveillance commence quand la collecte est terminée. Si le coursier est déjà à moins de 300 m à ce moment, la notification peut ne pas partir.
- À ne pas confondre avec le SMS de suivi : pour une livraison de colis, il part au démarrage de la remise (pas à l'approche), si les SMS sont activés et le téléphone connu. Il n'y en a pas pour un repas.

**Où :** `40-livraison-et-incidents.md`, section « Comment ça marche » (étapes 3 à 5) et question fréquente « Le client reçoit-il un SMS ? » ; `01-glossaire.md`, entrée « Géorepérage (geofencing) ».

## 18. L'attribution des courses est-elle automatique ou manuelle ?

**Réponse :** Elle est manuelle : c'est un régulateur qui affecte les tâches aux coursiers. Une seule affectation est vraiment automatique : si la fiche d'un store indique un « Livreur·euse par défaut », chaque nouvelle livraison de ce store lui est affectée dès sa création.

**Conditions et exceptions :**
- Le livreur par défaut ne reçoit pas les tâches déjà placées dans une tournée. Ce champ est vide par défaut. Quand il est rempli, le store ne peut plus modifier ni annuler lui-même ces livraisons, sauf si leurs tâches sont désaffectées.
- Le coursier peut aussi être indiqué par un import (coursier, ou tournée déjà affectée) ou par un logiciel relié par l'API.
- Un coursier peut prendre une livraison libre en scannant un colis. Le scan est désactivé par défaut sur son téléphone.
- L'optimisation n'affecte aucune tâche : elle calcule un ordre d'arrêts, et peut même retirer des tâches de la liste d'un coursier.

**Où :** `50-dispatch-et-creneaux.md`, sections « En bref », « Affectation » et « Optimisation », et question fréquente « Le logiciel affecte-t-il les courses tout seul ? » ; `40-livraison-et-incidents.md`, section « Scan de colis ».

## 19. Jusqu'à quelle heure un commerçant peut-il commander pour une livraison le jour même ?

**Réponse partielle.** Il n'y a pas d'heure unique : cela dépend des créneaux qu'un administrateur a attribués au store. Deux réglages jouent : l'« heure limite pour le jour même », après laquelle plus aucune plage du jour n'est proposée, et le « délai de prévenance », compté depuis la **fin** de la plage. Exemple de la doc : plage 10h-12h avec un délai de 2 h, elle reste proposée jusqu'à 10h.

**Conditions et exceptions :**
- Une plage déjà terminée n'est jamais proposée.
- « Jours ouvrés seulement » est activé par défaut : pas de plage le week-end ni les jours fériés, sauf si le logiciel n'a pas le calendrier du pays.
- Si aucun créneau n'est attribué au store, il saisit des horaires libres.
- Par l'API, une plage envoyée sans indiquer le créneau (« timeSlot » seul) est acceptée sans contrôle.
- Les fermetures exceptionnelles ne bloquent pas les plages proposées aux stores.

**Ce qui manque :** l'heure limite et le délai réglés dans votre coopérative, leurs valeurs par défaut, et s'il existe une limite horaire quand le store saisit des horaires libres. Un administrateur peut lire les réglages dans le créneau du store.

**Où :** `50-dispatch-et-creneaux.md`, sections « Règles d'un créneau store », « Créneau envoyé par un store via l'API », « Fermetures exceptionnelles », « Qui peut faire quoi » et question fréquente « Pourquoi un store ne voit plus le créneau de ce matin ? ».

## 20. Peut-on limiter le nombre de commandes d'un restaurant par créneau ?

**Réponse :** Oui, mais seulement en mode « dès que possible ». Un administrateur règle, pour chaque restaurant, un nombre maximum de commandes sur une durée, comptées selon leur heure de collecte. Quand la limite est atteinte, les plages concernées ne sont plus proposées au client.

**Conditions et exceptions :**
- En mode créneaux fixes, la limite ne retire aucune plage de la liste.
- Exception, d'après le code : si l'emporter est en créneaux fixes mais que la livraison du même restaurant est en « dès que possible » (réglage par défaut), la limite est quand même vérifiée. Le client voit le créneau, mais il peut être refusé. Pour l'éviter, mettez aussi la livraison en créneaux fixes.
- La limite ne s'applique pas aux commandes multi-restaurants.
- Pour ralentir les commandes autrement : augmenter le délai de dispatch (réglage global, posé par un régulateur) ou passer le restaurant en mode rush. Ces deux moyens ne retirent pas non plus de plage en créneaux fixes.

**Où :** `50-dispatch-et-creneaux.md`, sections « Créneaux des restaurants » (sous « Règles et cas particuliers »), « Ce qui dépend de votre coopérative » et question fréquente « Les restaurants sont débordés de commandes, comment ralentir ? ».
