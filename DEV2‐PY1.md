**Pour valider les AA liés aux respects des bonnes pratiques, voici les différents exemples dans mon code.**
![image](https://github.com/Hellisse/Dev-II/assets/92713802/f38f23bd-f6fc-4e6b-9ae1-9329060b148b)

**IDE et linter : **
L'environnement de développement se passe sur Pycharm, celui-ci possède Pylint comme linter par défaut
**Structure de contrôle et de données : **

L'application respecte bien les différentes structures imposées ainsi que l'orienté objet.<br>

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
```

Dans le code ci-joint, extrait du fichier player.py dans le projet Tower Defense, nous constatons comment mes données, à savoir, les caractéristiques du joueur, sont structurées dans mon code, elles sont toutes déclarées de manière claire et restent modulables.


Pour le contrôle :

```python
    def update(self):
        current_time = pygame.time.get_ticks()
        if current_time - self.last_enemy_generation_time >= self.spawn_time:
            if self.spawn_time > 100:
                self.spawn_time -= 100
            else:
                if self.number_enemy < 10:
                    self.spawn_time = 1000
                    self.number_enemy += 1
            for i in range(self.number_enemy):
                self.generate_enemy()
            self.last_enemy_generation_time = current_time

```
Pour cet exemple de code, extrait de ma page wave_management.py, vers la fin de cette page, la méthode Update est un bon exemple de contrôle car celle-ci gère la vitesse de génération des ennemies.

Elle permet à l'initalisation d'avoir un rythme croissant d'apparition des ennemies, celui-ci accélère en fonction du temps mais aussi, une fois la cadence maximale atteinte, par le nombre d'ennemies par apparition.




