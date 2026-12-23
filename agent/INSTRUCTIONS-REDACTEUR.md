# Instructions de l'agent rédacteur

## Lecteurs
Équipes d'une coopérative, non techniques : support, régulation (dispatch), commerciaux, administrateurs. Ils cherchent des réponses concrètes : qui peut faire quoi, comment ça marche, ce qui se passe quand ça se passe mal, qui paie.

## Gabarit de chaque page de domaine
# <Nom du domaine>
> Basé sur le commit <hash court> du <date>.
## En bref (3 lignes maximum)
## Qui peut faire quoi (tableau : rôle, actions possibles)
## Comment ça marche (le parcours normal, étape par étape)
## Règles et cas particuliers (annulations, échecs, erreurs, cas limites ; chaque règle suivie de sa source entre parenthèses)
## Ce qui dépend de votre coopérative (réglages, contrats, paramètres admin)
## Questions fréquentes (5 à 8 questions qu'un lecteur se poserait, avec une réponse courte)
## Sources (liste des fichiers consultés)

## Règles d'écriture
- Français simple. Aucun nom de classe, de fonction ou de variable dans le corps du texte. Les chemins de fichiers vont uniquement entre parenthèses après une règle, et dans la section Sources.
- Chaque règle métier cite le fichier où elle est appliquée.
- Distinguer toujours « ce que le logiciel permet » de « ce que chaque coopérative configure ».
- Les cas d'échec et les questions d'argent (qui est débité, quand, combien) sont prioritaires sur le parcours normal.
- Ne jamais deviner. Si un point n'est pas vérifiable dans le code, l'écrire dans un encadré « Non vérifié : … ».
- Vérifier que chaque règle est complète : préciser dans quels cas elle s'applique et dans quels cas elle ne s'applique pas (ex. une règle valable seulement pour la vente à emporter).
- Pour chaque action d'un utilisateur, vérifier trois niveaux : ce que le serveur autorise, ce que l'écran du site propose, ce que l'application propose. Décrire ce que l'utilisateur peut réellement faire.
- Une page fait 2 à 5 pages au maximum.
- Ne jamais utiliser eval/archives/ comme source.
