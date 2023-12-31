# Sketchnote sur les 3 types de gestions de projets et le cycle de vie d'un projet informatique :

**Ce sketchnote illustre visuellement les trois approches distinctes de gestion de projets informatiques et les phases de vie d'un projet informatique.**
![image](https://github.com/Hellisse/Dev-II/assets/92713802/278a0b55-4320-446c-a6b2-e89d1c06de18)


## Explication sur le cycle de vie d'un projet en informatique :
Les différentes étapes du cycle de vie d'un projet informatique peuvent être décrites telles que : 
1. La prise de contact avec le client et la rédaction du CDC ou l'établissement des besoins : Elle permet à ce que les besoins du client soient bien compris par l'équipe informatique, afin de réaliser au mieux le projet et de répondre aux attentes du client.
En général, cette étape inclut la rédaction d'un cahier des charges, document permettant de définir les tenants et aboutissants du projet voulu par le client.

2. L'étape de l'analyse consiste à retranscrire les besoins du client ainsi que les contraintes du projets sous formes réelles à savoir mettre en place l'environnement de travail, ou faire des ajustements quant au cahier des charges si certaines contraintes ne sont pas réalisables.

3. L'étape du développement, comme son nom l'indique, est la réalisation réelle des besoins, à savoir la rédaction du code en tant que tel.

4. Une fois le code achevé, il est important de vérifier que tout fonctionne indépendamment comme il a été prévu (Test unitaire) mais également que tout fonctionne une fois assemblé, que ça soit par regroupement de module, de branches github afin que le comportement des différents aspects du projet respecte les contraintes et n'aient pas de comportements indésirables. (Test d'intégration)

5. Une fois notre projet finalisé, nous allons passé de l'environnement de travail et développement à l'environnement de déploiement, en fournissant une version utilisable de notre produit ou projet à des utilisateurs.

6. Néanmoins, une fois le projet déployé, le travail n'est pas fini car nous devons entretenir celui-ci au fil du temps surtout sur la sécurité de celui-ci qui pourrait devenir obsolète en cas de négligence mais aussi sur le retour des utilisateurs sur certaines features qui pourraient être soit corrigés soit abandonnées.


## Explication sur les modèles :

**Bases communes des modèles :**
Tout ces modèles suivent dans les grandes lignes les différents cycles du projet car ils ont tous besoin d'établir les besoins clients, créer un code adapté à ceux-ci pour enfin déployer le projet et capter les éventuels feed-back.

**Spécification du Modèle en V :**
Le modèle en V met l'accent sur la validation et la vérification en parallèle avec le développement. Chaque phase de conception est directement liée à une phase de test correspondante, permettant ainsi une meilleure séparation des catégories de tests mais aussi une meilleure vue d'ensemble du projet vu comme un "système" où chaque étapes est vu comme un composant, un module qui ensemble forment le "tout" qu'est le projet.

**Spécification du Modèle en cascade :**
Le modèle en cascade suit une progression linéaire et séquentielle, où chaque phase débute seulement lorsque la précédente est complétée. Il est simple et facile à comprendre, mais moins flexible face aux changements en cours de projet ce qui causa chez lui une dépréciation car son manque de flexibilité ne correspondait pas souvent avec les attentes du client qui pouvait fluctuer voir complètement changer au fur et à mesure que le projet n'avance.
Il faut également noter que cette obligation de finir la phase précédente pour commencer la suivante est un frein au bon fonctionnement du projet car si un retard est constaté dans une phase, tout le système est en pause.

**Spécification du Modèle en spirale :**
Le modèle en spirale est itératif, permettant des améliorations continues à travers des cycles de développement répétés. Il intègre l'analyse des risques et l'évaluation du client, le rendant adapté à des éventuelles changements le long du projet car le client pourrait formuler des attentes nouvelles ou différentes en voyant les résultats des différentes itérations.
Il permet de mettre l'accent sur les rencontres clients, petit à petit, où le projet prendrait forme par petite présentation de modules séparées et non plus par une grande présentation de fin où le projet serait présenté, déjà complet.
Il adopte de nombreuses valeurs dites "agile" que ça soit par sa forme itérative, sa gestion du risque ou sa flexibilité.

**Bibliographie :**
- [Schéma](https://whimsical.com/cycles-et-modeles-HP6imbyYMspGHHJvzKjxgJ)
- [Modèle en V](https://fr.wikipedia.org/wiki/Cycle_en_V)
- [Modèle en cascade](https://blog-gestion-de-projet.com/modele-en-cascade/)
- [Qu'est-ce que le modèle SDLC ou Waterfall ?](https://www.guru99.com/fr/what-is-sdlc-or-waterfall-model.html)
- [Notion de projet - PDF de cours](https://moodle.ephec.be/pluginfile.php/608344/mod_resource/content/0/1_notion_projet.pdf)