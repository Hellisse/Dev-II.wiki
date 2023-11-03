# Cahier des Charges - Projet de Développement Informatique

## 1. Contexte de la Problématique

### 1.1 Le Client
- **Nom** : Geraldine Durant
- **Secteur d'Activité** : Développement informatique
- **Description** : Indépendante 

### 1.2 Le Besoin du Client
Le client souhaite améliorer la gestion et la maintenance de ses sites web, qui sont de nature variée, en allant des sites statiques aux sites dynamiques. La maintenance actuelle prend beaucoup de temps, ce qui entraîne des problèmes opérationnels.

## 2. Description du Projet
Le projet consiste à concevoir et développer un outil de gestion et de surveillance centralisée des sites web du client. Cet outil permettra aux administrateurs de surveiller en temps réel l'état de chaque site, de recevoir des notifications en cas de dysfonctionnement ou de performances insatisfaisantes, d'investiguer les problèmes spécifiques à chaque site via une interface en ligne de commande, de gérer de manière centralisée les configurations variables des sites, et de disposer d'un tableau de bord offrant une vue globale des sites surveillés.

## 3. Objectif du Projet

### 3.1 Justification
Les besoins du client sont de simplifier la maintenance de ses sites web tout en améliorant leur performance. Cela permettra d'optimiser le temps et les ressources consacrés à la maintenance.

### 3.2 Valeur Attendue
Le projet vise à apporter une valeur significative au client en réduisant le temps consacré à la maintenance, en améliorant la disponibilité des sites web, en permettant une gestion centralisée de tous les sites, et en fournissant des fonctionnalités avancées pour une meilleure gestion.

## 4. Profil des Utilisateurs

Les utilisateurs concernés sont principalement la cliente, qui aura le rôle d'administratrice, ainsi que les éventuels membres de l'équipe de maintenance.

## 5. Fonctionnalités

Les fonctionnalités sont organisées de manière claire et logique en catégories, correspondant aux besoins métier, et sont précisément décrites :

### 5.1 Gestion des Sites
- **Description** : Permet à l'administrateur d'ajouter, modifier, ou supprimer un site web de la surveillance. Inclut la gestion des informations essentielles telles que l'URL, les mots de passe, et les paramètres de sécurité.
- **Priorité** : Élevée
- **Type d'Utilisateur** : Administrateur

### 5.2 Surveillance en Temps Réel
- **Description** : Surveille en temps réel l'état de chaque site web, y compris l'accès, les performances, et la disponibilité. Réalise des tests automatiques réguliers pour garantir le bon fonctionnement.
- **Priorité** : Élevée
- **Type d'Utilisateur** : Administrateur

### 5.3 Notifications en Temps Réel
- **Description** : Envoie des notifications immédiates par e-mail, SMS, ou notifications push en cas de dysfonctionnement, de performance insatisfaisante, ou de toute autre situation critique liée à un site surveillé.
- **Priorité** : Élevée
- **Type d'Utilisateur** : Administrateur

### 5.4 Investigation Avancée
- **Description** : Fournit une interface avancée pour investiguer un site en particulier, y compris une invite de commande, un historique des performances, un journal d'accès, et un journal d'erreurs.
- **Priorité** : Moyenne
- **Type d'Utilisateur** : Administrateur

### 5.5 Gestion Centralisée des Configurations
- **Description** : Permet la gestion centralisée des configurations variables des sites, y compris les paramètres de sécurité, les mots de passe, les URL, et les tests spécifiques à chaque site.
- **Priorité** : Moyenne
- **Type d'Utilisateur** : Administrateur

### 5.6 Interface en Ligne de Commande
- **Description** : Offre une interface en ligne de commande pour des commandes spécifiques, y compris la gestion des sites, l'investigation avancée, la gestion des configurations, et la génération de rapports.
- **Priorité** : Basse
- **Type d'Utilisateur** : Administrateur

### 5.7 Tableau de Bord
- **Description** : Présente un tableau de bord interactif avec une vue globale des sites surveillés, leurs performances, les notifications en temps réel, et un historique des événements.
- **Priorité** : Élevée
- **Type d'Utilisateur** : Administrateur

## 6. Exigences Non Fonctionnelles

- **Sécurité** : Le système doit garantir la sécurité des données sensibles, y compris les mots de passe et les données d'accès. Toutes les communications doivent être chiffrées.
- **Ergonomie** : L'interface utilisateur doit être conviviale, intuitive, responsive et respecter les normes d'accessibilité pour une utilisation sur différentes plateformes.

## 7. Contraintes

- **Techniques** : Le système devra être développé en Python, avec une base de données sécurisée.
- **Légales** : Le projet doit respecter toutes les lois relatives à la protection des données et à la sécurité en ligne.

## 8. Gestion du Projet

Le projet sera géré selon une approche Agile, avec des itérations d'une durée de 2 semaines. Les étapes de gestion comprennent :
- Planification des itérations.
- Mise en place d'un tableau de bord de gestion.
- Réunions bihebdomadaires avec la cliente pour la revue des fonctionnalités développées.
- Durée totale du projet estimée à 6 mois.
- Budget estimé en fonction du nombre d'itérations, du nombre de ressources nécessaires, et des coûts liés à l'infrastructure.

## 9. Budget

Le budget du projet est estimé à 10000 euros. Cette estimation comprend les coûts liés aux ressources humaines, à l'infrastructure, et aux éventuels frais annexes. Voici une répartition approximative du budget :

1. **Ressources Humaines** (50% du budget) : Cette part du budget sera allouée aux développeurs, designers et autres membres de l'équipe travaillant sur le projet. Les coûts de main-d'œuvre incluront les salaires, les honoraires des consultants, et les avantages sociaux.

2. **Infrastructure et Outils de Développement** (30% du budget) : Les coûts liés à l'infrastructure comprennent l'hébergement des serveurs, l'achat de licences de logiciels, et tout autre outil ou ressource nécessaire pour le développement, le test et le déploiement de l'application.

3. **Frais de Gestion et Autres Frais** (20% du budget) : Cette portion du budget couvrira les frais de gestion de projet, les coûts liés aux réunions avec la cliente, les frais de déplacement, et d'autres dépenses imprévues qui pourraient survenir en cours de projet.


## 10. MVP (Minimum Viable Product)

Le MVP du projet se compose d'une interface de surveillance en temps réel pour les sites web de Geraldine Durant. Cette interface permettra à l'administratrice de réaliser les actions suivantes :
- Surveiller en temps réel l'état de chaque site.
- Recevoir des notifications immédiates en cas de dysfonctionnement ou de performances insatisfaisantes.
- Ajouter ou supprimer des sites de la surveillance.

Le MVP fournit une vue essentielle pour garantir le bon fonctionnement des sites web, simplifiant ainsi la gestion et la maintenance. Les fonctionnalités plus avancées, telles que l'investigation détaillée et la gestion centralisée des configurations, seront ajoutées dans les itérations ultérieures. Avec le MVP, l'administratrice dispose d'un outil de base pour améliorer la gestion de ses sites tout en assurant leur disponibilité et leur performance.

## 11. Durée du Projet

Le projet devrait être achevé dans un délai de 6 mois à partir du lancement, avec des itérations de 2 semaines chacune. La date de livraison du MVP est prévue après 4 itérations, soit juste après les vacances de Toussaint