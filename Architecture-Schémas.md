# Schémas

## Schéma de fonctionnement 

Blabla

## Schéma réseaux

Blabla

### Schéma physique

Les données collectées par la caméra et les capteurs vont être envoyés via le wifi du client au routeur du domicile. Ceui-ci va ensuite joindre le serveur web qui traitera les données et avant de les envoyer à l'application web.

![Diagramme_logique_](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/419653cf-ab7b-487e-93e1-a8401ebb07f3)

### Schéma logique

Blabla

## Schéma électronique

Blabla

## Schéma DB

Blabla

## Schéma UML

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/93054207/81aa74ab-4ddc-4df9-a049-bd12ec2520c9)

# Structure de l'application

Blabla

# Conception de la DB

- usercico: la table crée par django pour gerer les profils
- usersettings: table qui stocke les reglages d'un utilisateur (notifications, préférences, customisation, etc)
- devicerecords: table ui stocke ce que chaque module enregistre, le passage, l'heure, si l'animal est un chat reconnu ou inconnu
- trigger_animal: si l'animal qui a déclenché (to trigger) le module est un chat reconnu, quel chat est-il, cette table est nécessaire, car on est dans une association 0-1
- cats: table qui stocke les chats, leur propriétaire et leurs détails

# API 

Blabla

# Configurations

Blabla

# Déploiement de l'application

Blabla

# Autre fonctionnement intéressant

Blabla