
# Pour valider les AA liés aux respects des bonnes pratiques, voici les différents exemples dans mon code.
![image](https://github.com/Hellisse/Dev-II/assets/92713802/f38f23bd-f6fc-4e6b-9ae1-9329060b148b)


## IDE et linter : 
L'environnement de développement se passe sur Pycharm, celui-ci possède Pylint comme linter par défaut
## Structure de contrôle et de données : 

Pour les données: 

```python

class Player:
    def __init__(
        self,
        screen_width,
        screen_height,
        hp_level=1,
        max_range_level=1,
        attack_speed_level=1,
        damage_level=1,
        money=0
    ):
        # Paramètres initiaux pour les dimensions de l'écran et la position du joueur
        self.screen_width = screen_width
        self.screen_height = screen_height
        self.x = self.screen_width / 2
        self.y = self.screen_height / 2
        self.radius = 10  # Le rayon du cercle représentant le joueur
        self.money = money

        # Dictionnaire stockant les niveaux d'amélioration pour chaque attribut
        self.upgrade_levels = {
            'max_hp': hp_level,
            'max_range': max_range_level,
            'attack_speed': attack_speed_level,
            'damage': damage_level,
        }

        # Dictionnaire contenant des fonctions pour calculer la valeur de chaque attribut en fonction de son niveau
        self.formulas = {
            'max_hp': lambda n: 10 + (n - 1) * math.log(10 + n),
            'max_range': lambda n: 100 * (1.02 ** (n - 1)),
            'attack_speed': lambda n: 1 + (n - 1) * (0.1 * n),
            'damage': lambda n: n * 10
        }

        self.price_formulas = {
            'max_hp': lambda n: 10 * n,
            'max_range': lambda n: 10 * n,
            'attack_speed': lambda n: 10 * n,
            'damage': lambda n: 10 * n
        }

        # Dictionnaire qui stocke les valeurs actuelles de chaque attribut
        self.attributes = {key: func(self.upgrade_levels[key]) for key, func in self.formulas.items()}
        self.current_hp = self.attributes['max_hp']
```

Dans le code ci-joint, extrait du fichier player.py dans le projet Tower Defense, nous constatons comment mes données, à savoir, les caractéristiques du joueur, sont structurées dans mon code, elles sont toutes déclarées de manière claire et restent modulables.



