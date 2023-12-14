# Organisation du groupe

Nous organiserons une réunion en présentiel durant nos heures creuses le lundi ou le mardi à l'OpenLab où nous mettons en commun tout ce chaque personne a eu faire depuis la dernière fois avec démo si possible.
Nous avons 2 équipes, celle du code du site et celle de l'électronique, les réunions propres à chaque groupe et qui ne nécessite pas la présence de tout le monde se feront généralement en distanciel via notre serveur discord.

# Organisation du travail

## Pratiques mises en place 

Nous avons décidé d'assigner le rôle de Scrum Master et de Scribe par ronde en changeant à chaque sprint afin que tout le monde endosse un rôle un moment donnée et d'alléger le travail de tous pour se focaliser sur son travail.
Lors de chaque réunion nous faisons un tour de table où chacun parle librement et ce n'est qu'à la fin que le Scrum Master fait un bilan pendant que le Scribe note tout ce qui a été dit.

## Outils pour communiquer et travailler

* Outil de communication : Serveur Discord

* Gestionnaire de tâches : [Github Project](https://github.com/users/a-kalin0/projects/1)

Nous avons commencé à utiliser Trello dans un premier temps mais nous sommes passé sur Github Project pour tout centraliser sur Github, permettre a associer chaque US à une issues et ainsi une autre personne pourra review plus facilement l'issue.

* Gestionnaire de temps : [Clockify](https://app.clockify.me/dashboard)

## Consignes de sécurité

Les informations privées du code sont stockées dans un fichier .env afin qu'il ne soit pas visible dans le code.
Pour ce qui est du matériel nous veillons à ce que chaque pièce soit bien dans son emballage après chaque utilisation afin de minimiser les risques.

## Gérer le matériel

Une ronde est mise en place où chaque membre de l'équipe de l'électronique se retrouve à ramener le matériel chez lui afin de pouvoir avancer dans sa tâche assignée. Hormis ça plusieurs réunions en présentiel sont mise en place où l'équipe se retrouve pour bosser sur le matériel tout ensemble en présentiel.

# Organisation du code 

Nous utilisons VS Code et PyCharm comme environnement de développement.

## Linter utilisé

### VS Code : 
- Le linter par défaut pour Python
- HTML Format comme linter pour le code HTML et JS

### PyCharm :
- Linter par défaut

## Références ou paramétrages utilisés

### VS Code : 
- Github Copilot qui est parfois très utile pour la création automatique de certaines lignes de code
- Git Graph pour avoir un aperçu des branches locales et remotes dans lesquelles on travaille
- SQLite Viewer pour avoir accès à la DB et pouvoir la modifier
- Intégration GitHub pour faire du Git 

### PyCharm : 
- Aucune extension
- Git bash pour gérer git

# Utilisation de git

On est parti sur une branche 'dev' et sur cette branche chaque membre du groupe aura sa propre brache 'dev' qui développera des fonctionnalités, une fois une fonctionnalité fonctionnel il mergera vers la branche 'dev'. Quand on aura pas mal de fonctionnalités, on mergera vers la branche "main".

### Métodologie pensée pour le projet

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/114412816/861c0108-3b7d-4c22-8ba4-041021528e09)

### Comment nous avons implémenté cette idée

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/ebd3b43c-6b72-403f-b35c-1cb1754c0d16)

> [!NOTE]
> La branche verte c'est la branche de développement. Toutes les autres branches au dessous ce sont des branches *feature*


