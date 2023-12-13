Auteur: Anthony Iv

# Sprint Planning Meeting
**Tatiana** : 
- Valider son US perso en electronique
- Bien faire le backlog tache tech
- Compléter le wiki sécurité schéma logique 
- Penser à la communication Raspberry - serveur

**Olivia** : 
- Faire le Backlog électronique
- Photo prise sur la détection de mouvement
- Trouver sa US perso
- Faire les Maquettes US dev

**Lucas** : 
- Ordre de priorité du backlog
- Sécurité dev

**Antoine** : 
- Faire le Backlog électronique
- US électronique
- Trancher alimentation , besoin PCB , système de fixation 

**Anthony** : 
- Faire le Backlog électronique
- Trouver US perso

**Carlos** : 
- Va faire sa US perso

**Arthur** : 
- Trouver sa US perso 
- Avancer dans les US de compte
- Finir la réinitialisation de mdp

# Daily Scrum Meeting
## Sprint meeting du 14/11/2023
**Tatiana** :
- recherche sur la connexion entre le Raspberry et le serveur
- rechercher si le microcontrôleur sera un microserveur ?
- Travaille sur la TT01

**Olivia** :
- Recherche pour changer le wifi sans devoir aller sur l'os du Raspberry
- Choisi US perso (TT06) et va travailler dessus
 
**Antoine** :
- Recherche alimentation/Bilan de puissance
- Va travailler sur la fixation du module et voir si PCB nécessaire

**Arthur** : 
- A travailler sur l'US 19

**Carlos** :
- A fini sa US perso (US 32)

**Lucas** :
- A fini l'US 3 et 4
- Va merger les branches
- A commencer l'US 11

**Anthony** :
- Choisi US perso (TT02) et va travailler dessus

## Sprint meeting du 21/11/2023
**Tatiana** :
- Travaille sur la connexion entre le Raspberry et le serveur
- Recherche comment envoyer des données du Raspberry au serveur
- Va faire le schéma réseau une fois que la connexion entre le Raspberry et le serveur est fait

**Olivia** :
- A Travailler sur la TT06
- A compléter le Wiki (le point : backlog, GDPR et RSE)

**Lucas** :
- US 20 et 21 sur la modification/suppr du compte
- A Fait la US15
- Va se pencher sur l'optimsation/refactoring du code
- Peut aider l'équipe électronique si besoin comme il a déjà fait pas mal d'US coté Dev
- Proposer une pull request à M.Castieux pour l'évaluation. Validée 3/3
- Ouvert une pull request pour mettre la branche dev -> main

**Arthur** :
- A travailler sur l'US25 et va continuer à travailler sur cette US

**Carlos** :
- Bientôt fini la modification/supp du compte chat
- Regarde pour l'hébergement

**Antoine** :
- A parler à M.Dewulf et M.PETIEAU pour le traitement d'image (US Perso)
- Remarquer que sa US était une Epic et donc va devoir diviser sa US
- Commander une nouvelle nappe pour la caméra

**Anthony** :
- Travailler sur les capteurs
- A commencer à travailler sur la TT sur le mode veille 
- Aider Tati sur la connexion entre le Raspberry et le serveur

## Sprint meeting du 23/11/2023
**Tatiana** :
- A travailler sur la connexion entre le Raspberry et serveur

**Antoine** :
- Une idée pour le traitement d'image mais pas la meilleur solution, c'était de partir sur du Machine Learning mais avec le temps qui reste insuffisant
- A trouver une solution avec opencv (des algo qui existe)
- Divise sa US car il a remarqué que sa US était plus une Epic 

**Olivia** :
- Trouver la solution pour la caméra
- Peut faire maintenant le lien avec la caméra et les capteurs

**Anthony** :
- Va travailler sur le mode veille/lien entre la caméra et les capteurs

**Carlos** :
- Corriger les bugs
- Fini la modification/supp du compte du chat

**Lucas** :
- A Aider Tatiana avec Git et va aider également la connexion et le serveur
- Peut aider l'équipe électronique dans la code

**Arthur** :
- A avancer dans sa US
- Va faire les commit/testing

# Sprint Review
**Présentation** : 
- Présentation du graphique des entrées/sorties du chats
- Présentation sur la modification/suppression d'un compte et le filtre sur l'historique
- Présentation sur la modification/suppression d'un chat qui est enregistré sur un profil 

**Remarque des professeurs** : 
- Ajouter le fait de savoir qui a fait la modification/suppr d'un compte (dans la db)
- Mettre dans les US, les tests
- Si on met le openCV sur le Raspberry pi, risque d'avoir du chipotage mais à tester
- Bonne idée, d'envoyer l'image et pas une vidéo au serveur
- Pour les tests (électronique), c'est au cas par cas

# Sprint Retrospective
**Lucas** :
- Stress avec le temps qui reste pour le projet. Donc veut donner un max à l'équipe électronique pour avancer dans le projet

**Arthur** :
- Donner son max même si la motivation était pas là (situation personnelle)

**Carlos** :
- Un peu de stressé aussi avec le temps qu'il reste

**Anthony** :
- Stresser avec les problèmes qu'on a eu avec l'électronique

**Tatiana** :
- Stresser/agacé, Quand un problème est résolu, un autre problème vient

**Olivia** :
- Stresser, un peu déçu ne de pas avoir résolu le problème de caméra plus tôt 

**Antoine** :
- Un peu déçu de ne pas avoir fait des choses "concret" car bcp réfléchi/discussion à comment faire