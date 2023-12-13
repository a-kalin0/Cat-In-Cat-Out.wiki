# Schémas

## Schéma de fonctionnement 

Blabla

## Schéma réseaux

### Schéma physique

Les données collectées par la caméra et les capteurs vont être envoyés via le wifi du client au routeur du domicile. Ceui-ci va ensuite joindre le serveur web qui traitera les données et avant de les envoyer à l'application web.

![Diagramme_logique_](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/419653cf-ab7b-487e-93e1-a8401ebb07f3)

### Schéma logique
A COMPLETER
Ce schéma risque d'encore un peu changer d'ici la présentation finale.

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/71372332/3e1fa715-dc32-4714-8ea0-0ccc14b2324b)


## Schéma électronique

Blabla

## Schéma DB

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/93054207/81aa74ab-4ddc-4df9-a049-bd12ec2520c9)



# Structure de l'application

Le serveur django fournis les pages html au client, dans certains cas il peut n'envoyer qu'un json qui sera utilisé pour modifier la page grace à du js chargé chez le client. Le client communique avec le serveur via une api structurée en vues, à chaque vue est associé un ensemble de méthodes et de fonctions qui traitent la requête. Une de ces vue est utilisée par le raspberry intégré au produit, qui envoie au besoin des informations au serveur

# Conception de la DB

- usercico: la table crée par django pour gerer les profils
- usersettings: table qui stocke les reglages d'un utilisateur (notifications, préférences, customisation, etc)
- devicerecords: table ui stocke ce que chaque module enregistre, le passage, l'heure, si l'animal est un chat reconnu ou inconnu
- trigger_animal: si l'animal qui a déclenché (to trigger) le module est un chat reconnu, quel chat est-il, cette table est nécessaire, car on est dans une association 0-1
- cats: table qui stocke les chats, leur propriétaire et leurs détails

# API 

Le site a été designé pour qu'un minimum de requêtes du client vers la DB soit possible, afin d'utiliser au maximum l'orm de django, ce qui assure une meilleure sécurité, mais certaines routes d'API vers la db on quand même été prévues, elles sont utiles pour ne pas avoir a rafraichir la page après l'obtention de données:

'add_cat/'

Recoit une requète POST qui permet d'ajouter un chat

'get_cats/'

Renvoie un json des chats de l'utilisateur actuellement connecté

'get_cat_details/<str:catId>/'

Renvoie un json avec le nom et l'image du chat avec l'id <catId>

'delete_cat/<str:catId>/'

Supprime le chat avec l'id <catId>

'modify_cat/<str:catId>/'

Recoit une requète POST qui permet de modifier le chat avec l'id <catId>

# Configurations

Blabla

# Déploiement de l'application

Blabla

# Autre fonctionnement intéressant

Blabla