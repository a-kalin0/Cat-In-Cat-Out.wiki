# Analyse de la sécurité

## Biens à protéger

La base de données
Les échanges entre le serveur et l'utilisateur
le site web

## Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  
voir ci-dessus

usurpation:
vol de données:

## Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]


usurpation: système de session avec id unique et aléatoire, donc aucune information n'est incluse dedans. Une vérification de l'adresse IP est effectuée en cas de vol de l'identifiant

vol de données: https sera mis en place pour chiffrer les données transportées

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 


# Tests End-To-End

# Tests physiques

# Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]


