## Schéma : Schéma d'architecture du projet Tower Defense 

![image](https://github.com/Hellisse/Dev-II/assets/92713802/328cc2c2-6ca1-48e4-9830-603cb994f387)

## Légende : 
La colorimétrie du schéma représente la possibilité local, en bleu, comme la possibilité en ligne, en rouge, du fonctionnement potentiel du jeu et des enregistrements des données du joueur.
## Description :

Dans le schéma ci-dessus, l'utilisateur pourra, via un ordinateur, jouer à mon jeu tower defense qui sera installé sur la machine même.

Ensuite deux possibilités s'offrira à lui : <br>
La première avec les numéros bleus. <br>

1) L'utilisateur pourra, une fois connecté à l'ordinateur, lancer notre jeu installé sur la machine.<br>
2) Il pourra sauvegarder ses données localement sur l'ordinateur même, occupant ainsi une place dans la mémoire de l'ordinateur hôte.

La deuxième avec les numéros rouges. <br>

1) L'utilisateur pourra, une fois connecté à l'ordinateur, lancer notre jeu installé sur la machine. <br>
2) Il pourra s'enregistrer en ligne via une création de compte, ce compte sera ensuite sauvegardé sur une base de données en liant à celui-ci les différentes statistiques du joueur pour que celui-ci ne perde pas sa progression même en changeant d'ordinateur.


Lors des étapes 1 des deux possibilités confondues, l'utilisateur aura accès à un interface graphique créé grâce à Pygame, dont les différents composants sont décrits dans le schéma UML de ce wiki.