# Analyse de la sécurité

## Biens à protéger

- La base de données
- Les échanges entre le serveur et l'utilisateur
- Le serveur web

## Risques

- Usurpation : La page de profil du site est normalement accessible que par un utilisateur authentifié et lui présente des données propre. Une usurpation d'identité permettrait d'accéder a ces données.
- Vol de données : Certains échanges entre frontend et backend/entre raspberry et serveur peuvent contenir des informations sensibles

## Contre-mesures Mises en places

- Usurpation : système de session avec id unique et aléatoire, donc aucune information n'est incluse dedans. Lors d'une authentification, le serveur enregistre un couple données/id de session, tout deux hashés, il envoie l'id de session qui est contenus par la suite dans un cookie. Afin de rajouter une couche de sécurité qui défend un peu plus contre l'utilisation de l'id de session suite a un vol de celui-ci, une vérification de l'adresse IP est effectuée à chaque requète.

- Vol de données: https sera mis en place pour chiffrer les données transportées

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

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

Blabla

## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

Blabla

# Tests End-To-End

Blabla

# Tests physiques

Blabla

# Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]

Blabla


