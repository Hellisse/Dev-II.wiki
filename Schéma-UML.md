## Validation des AAs liées : 

![image](https://github.com/Hellisse/Dev-II/assets/92713802/d8f9d16c-a23f-4258-8a7b-6b7f18654c78)



## Schéma UML

https://www.figma.com/file/2H7WHV4rKZIcY3pPzg5n8o/UML-diagram-(Community)?type=whiteboard&node-id=0-1&t=ecHcyFldE6SGifFk-0


## Texte explicatif

Dans le contexte de mon jeu Tower Defense, notre joueur, placé au milieu de l'écran, devra faire face à des vagues d'ennemies apparaissant aléatoirement dans un rayon prédéfini.

Les ennemies sont gérés grâce au Wavemanagement et peuvent être de trois catégories enfants (Slow, Regular et Fast) issues de la classe parente Ennemy.
De plus le nombre d'ennemies augmente au fil du chrono, à la fois en vitesse d'apparition mais aussi en nombre par vague.<br>


Une fois généré, la classe BattleSystem va déterminer quand et quel ennemie le joueur pourra attaquer automatiquement, le calcul de combat sera fait en fonction des points de vie de l'ennemie et des statistiques du joueur grâce au lien avec la classe Game, regroupant les aspects esthétiques comme l'HUD ou les buttons, et les caractéristiques du joueur venant de la classe Player.

Le joueur pourra augmenter ses statistiques grâce à de l'argent gagné passivement, en cliquant sur les boutons liés à celles-ci, le prix s'incrémente au fil des clics.