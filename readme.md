#  TunnelGuessr

Un petit jeu web pour accompagner les voyageurs lors de leur traversée.Devine, à l'aide des indices la position du train, sur **5 manches** , **5 000 points** par manche.

## Comment jouer

1. Choix de la difficulté :
   - ** Facile** : temps écoulé, temps restant ou distance avant la sortie + zone générale (sous la mer, côté anglais ou français).
   - ** Moyen** : deux indices plus indirects (frontière, côtes, profondeur, durée).
   - ** Difficile** : un seul indice, parfois moins direct, et les repères kilométriques disparaissent de la coupe.
2. Clique ou fais glisser ton repère sur le tracé du tunnel pour placer le train, puis valide.
3. Compare ta position à la position réelle à la fin de chaque manche, et vise le meilleur score total sur 25 000 points[cite: 1].

## Ce qu'il y a sous le capot

- **Un seul fichier HTML** : tout est regroupé dans `TunnelGuessr.html` (HTML, CSS et JavaScript), sans dépendance externe ni serveur à installer[cite: 1].
- **Coupe dessinée en Canvas** : le profil du tunnel, la Manche, la frontière et les marqueurs sont rendus dynamiquement et s'adaptent au redimensionnement de l'écran[cite: 1].
- **Sauvegarde locale** : les meilleurs scores par niveau de difficulté sont gardés dans le navigateur via `localStorage`[cite: 1].
- **Données simplifiées** : le tracé repose sur des repères clés (50,45 km au total, côtes à 9,3 km et 47,2 km, frontière à 28,2 km, profondeur max de 115 m, et deux trains types : Eurostar en 19 min et Le Shuttle en 22 min)[cite: 1].

## Lancer le jeu

Ouvre simplement `TunnelGuessr.html` dans ton navigateur web[cite: 1].

## Choix ergonomie/accessibilité

- **Un projet entièrement local, indépendant de la qualité de la connexion (notament dans le tunnel).
- **Un jeu qui convient à toute la Famille, avec la possibilité d'avoir une compétition amicale grâce au système de sauvegarde des scores.
- **Une interface et un fonctionnement allégé, accessible au plus grand nombre.