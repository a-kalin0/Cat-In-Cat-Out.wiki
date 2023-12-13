# Analyse de la sécurité

## Biens à protéger

- La base de données
- Les échanges entre le serveur et l'utilisateur
- Le serveur web

## Risques

- Usurpation : La page de profil du site est normalement accessible que par un utilisateur authentifié et lui présente des données propre. Une usurpation d'identité permettrait d'accéder a ces données.
- Vol de données : Certains échanges entre frontend et backend/entre raspberry et serveur peuvent contenir des informations sensibles

## Contre-mesures Mises en places

- Usurpation : système de session avec id unique et aléatoire, donc aucune information n'est incluse dedans. Lors d'une authentification, le serveur enregistre un couple données/id de session, tout deux hashés, il envoie l'id de session qui est contenus par la suite dans un cookie. Afin de rajouter une couche de sécurité qui défend un peu plus contre l'utilisation de l'id de session suite a un vol de celui-ci, une vérification de l'adresse IP est effectuée à chaque requête.

- Vol de données: https sera mis en place pour chiffrer les données transportées

- Sécurisation des mots de passes: Django hashe automatiquement les mots de passes dans la base de donnée, deux mots de passes identiques n'on pas le même hash, donc il utilise du salage. 

## Contres mesures idéales

- Les identifiants/mots de passes devraient être chiffrés/hashés avant l'envois vers le serveur
- D'autres paramètres que l'adresse IP devraient être vérifiés (langue du navigateur, etc)

## Failles connues et contre-mesures théoriques

- Le serveur ne vérifie pas que c'est bien un raspberry qui envoie la requete post

=> Envoyer dans la requète post un parametre que seul le raspberry est sensé connaite et vérifier qu'il est bien présent lors de la réception.

- Le raspberry est en http

=> Afin de sécuriser le contenu des requètes, il faudrait le passer en https

-Le nom de certaines routes API est visible dans le code de la page

=>Trouver comment cacher/encoder ces noms du point de vue de l'utilisateur

## Suivi de la sécurisation

Django affiche un log de toutes les requêtes qui lui parviennent.

## Validation de la sécurité

Ca aurait été l'idéal, mais par manque de temps et de recherches, ça n'a pas été fait.

# Tests End-To-End

Blabla

# Tests physiques

Blabla

# Bilan de la sécurisation

Par rapport a l'ampleur du site, la sécurisation est assez suffisante, car il ne contiens pas d'informations critiques comme des adresses bancaires. 


