# Analyse de la sécurité

## Biens à protéger

- La base de données
- Les échanges entre le serveur et l'utilisateur
- Le site web

## Risques

- Usurpation : La page de profil du site est normalement accessible que par un utilisateur authentifié et lui présente des données propre. Une usurpation d'identité permettrait d'accéder a ces données.
- Vol de données : Certains échanges entre frontend et backend/entre raspberry et serveur peuvent contenir des informations sensibles

## Contre-mesures

- Usurpation : système de session avec id unique et aléatoire, donc aucune information n'est incluse dedans. Une vérification de l'adresse IP est effectuée en cas de vol de l'identifiant

- Vol de données: https sera mis en place pour chiffrer les données transportées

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


