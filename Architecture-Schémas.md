# Schémas

## Schéma de fonctionnement 

Blabla

## Schéma réseaux

### Schéma physique

Les données collectées par la caméra et les capteurs vont être envoyés via le wifi du client au routeur du domicile. Ceui-ci va ensuite joindre le serveur web qui traitera les données et avant de les envoyer à l'application web.

![Diagramme_logique_](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/419653cf-ab7b-487e-93e1-a8401ebb07f3)

### Schémas de fonctionnement
<img width="1095" alt="image" src="https://github.com/a-kalin0/Cat-In-Cat-Out/assets/71372332/27829c75-4492-48fa-84b9-3efc47cc75ab">

<img width="1090" alt="image" src="https://github.com/a-kalin0/Cat-In-Cat-Out/assets/71372332/a2e5bac6-b5da-4f6e-a85e-8aeb05e7cfe3">


### Schéma logique

<img width="640" alt="image" src="https://github.com/a-kalin0/Cat-In-Cat-Out/assets/71372332/f71b8b37-19f1-4997-9830-5ecfa1f90f4e">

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
A chaque url est associé une vue, la vue regarde quel méthode http est utilisée et traite la requête en conséquence.

"connexion/<str:formType>"

Renvoie la page de connexion, avec un formulaire différent en fonction du formtype

"logout"

déconnecte l'utilisateur et redirige vers la page de connexion

"faq"

Renvoie la page de faq

"contact"

Renvoie la page de contact

"profileIndex"

Vérifie l'identité de l'utilisateur et renvoie sa page de profil si bien authentifié

"postRaspberry"

url utilisée par le raspberry, traite la requête post pour enregistrer les informations reçues 

"forgotpassword"

Renvoie la page permettant d'envoyer le mail de réinitialisation de mot de passe

'mail_sent'

Renvoie la page demandant le code de validation envoyé par mail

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