**Pour valider les AAs suivante :**

![image](https://github.com/Hellisse/Dev-II/assets/92713802/71cddee0-d493-4788-9014-c3605e61b43b)


# Tests unitaires : 

J'ai créé un test unitaire en lien avec le wavemanagement, plus précisément en lien avec la création d'ennemie.
Le test unitaire a pour but de récréer une simulation de la génération d'ennemie, vérifier que les ennemies comportes bien les caractéristiques voulues et qu'elles sont bien associées au bon type d'ennemie. Il se base sur un tableau de valeurs représentant les différentes classes d'ennemies.


Si les tests sont satisfaisant la console nous renvoie un OK avec la catégorie testée.
```python
import unittest
from unittest.mock import Mock
from wave_management import WaveManagement  # Assurez-vous que le chemin d'importation est correct


class TestWaveManagement(unittest.TestCase):
    def test_generate_enemy(self):
        # Créer une instance de WaveManagement avec un mock pour la liste d'ennemis
        enemy_list_mock = Mock()
        wave_manager = WaveManagement((800, 600), enemy_list_mock)

        # Tableau de valeurs pour tester la méthode generate_enemy
        # Tableau de valeurs pour tester la méthode generate_enemy
        test_values = [
            ("SlowEnemy", 100, 0.25),
            ("FastEnemy", 30, 1),
            ("RegularEnemy", 50, 0.5)
        ]

        # Exécuter la méthode generate_enemy pour chaque valeur de test
        for enemy_type, expected_hp, expected_speed in test_values:
            with self.subTest(enemy_type=enemy_type):
                # Appeler la méthode generate_enemy
                wave_manager.generate_enemy()

                # Vérifier si un ennemi a été ajouté à la liste
                self.assertTrue(enemy_list_mock.append.called)

                # Récupérer l'ennemi ajouté
                added_enemy = enemy_list_mock.append.call_args[0][0]
                # Vérifier les attributs de l'ennemi ajouté
                if enemy_type.strip() == type(added_enemy).__name__.strip():
                    if added_enemy.hp == expected_hp:
                        print("HP OK")
                    if added_enemy.speed == expected_speed:
                        print("SPEED OK")
                    if type(added_enemy).__name__ == wave_manager.ENEMY_STATS[enemy_type]["class"].__name__:
                        print("TYPE OK")


if __name__ == '__main__':
    unittest.main()
```


J'ai également fait un test unitaire simulant l'augmentation d'une statistique parmis la liste existante, si l'augmentation jusqu'au niveau choisi est bien similaire à la valeur trouvée via ma méthode dans Player alors le test est validé.
```python
import unittest
from player import Player

class TestPlayer(unittest.TestCase):
    def test_upgrade_attribute(self):
        # Créer une instance de Player pour le test
        player = Player(800, 600)

        # Tableau de valeurs pour tester la méthode upgrade_attribute
        test_values = [
            ("max_hp", 2, 10),  # (attribut, niveau initial,valeur)
            ("max_range", 4, 102),
            ("attack_speed", 5, 1.1),
            ("damage", 8, 10)
        ]

        # Exécuter la méthode upgrade_attribute pour chaque valeur de test
        for attribute, initial_level, expected_level in test_values:
            with self.subTest(attribute=attribute):
                # Affecter le niveau initial à l'attribut du joueur
                player.upgrade_levels[attribute] = initial_level
                player.attributes[attribute] = player.formulas[attribute](initial_level)

                # Appeler la méthode upgrade_attribute
                player.upgrade_attribute(attribute)
                print(player.upgrade_levels[attribute])

                # Vérifier si le niveau de l'attribut a été mis à jour correctement
                self.assertEqual(player.upgrade_levels[attribute], initial_level)
                self.assertEqual(player.attributes[attribute], player.formulas[attribute](initial_level))


if __name__ == '__main__':
    unittest.main()

```
# Tableaux Input/Output d'une spécification :

Pour vérifier la robustesse de ma classe BattleSystem, j'ai pris en compte les différentes éventualités possibles d'entrées avec la sortie associée.<br>

<img src="https://github.com/Hellisse/Dev-II/assets/92713802/390fc6ef-c60f-44d7-b755-08fa93fad6bd" alt="Tableau de robustesse" width="600" height="400">

## Explication 1 : 

Tout d'abord deux grandes éventualités sont à prendre en compte, l'ennemie est-il vivant ou mort ? S'il est mort, la méthode update(), le fera disparaître de l'écran et l'effacera de la liste des ennemies sinon :
 
1. L'ennemie est hors de portée, aucune attaque ne sera donc faite.
2. L'ennemi est à portée et le plus proche, le système de combat va donc se déclencher en prenant en compte les points de vie de l'ennemie ainsi que les statistiques du joueur.
3. l'ennemi est à portée mais n'est pas le plus proche du joueur, il sera alors rangé dans la liste d'ennemie en attendant que sa distance avec le joueur soit la plus courte parmis la liste d'ennemie.
4. Enfin, il se peut également, si le joueur est trop fort par rapport à la génération d'ennemie, qu'aucun n'ennemie ne soit encore là, aucune attaque ne se fera car la liste d'ennemie est vide



<img src="https://github.com/Hellisse/Dev-II/assets/92713802/ecdf97bc-52af-487d-8355-a27badb87236" alt="Tableau de robustesse" width="600" height="400">

## Explication 2 : 

Dans cet exemple, la tableau représente différents exemples pour tester la robustesse de la méthode click_action()

En effet cette méthode permet à la validation de l'augmentation de l'attribut, seulement si le joueur a assez d'argent.
Dans le cas contraire, l'argent devient rouge pour symboliser un manque de fond.
Si la méthode est effectuée sans le contexte de joueur ou d'argent, elle renvoie une erreur afin d'éviter les bugs

