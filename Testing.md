# Présentation globale des tests

Toutes les US perso seront testées, les autres US peuvent être testées en fonction du temps disponible, nous favorisons un projet pleinement fonctionnel avec le minimum de tests à un projet à moitié fonctionnel, mais bien testé.

Les tests unitaires seront réalisés grâce aux fonctionnalités de tests inclues dans django, afin d'éviter un maximum des problèmes de compatibilités et augmenter la rapidité de pise en place.

Les tests d'intégrations seront effectués via postman

# Tests unitaires et code coverage : Bilan

2 Tests unitaires pour l'US 03

Environs 70% de coverage

1) Vérifie qu'un tableau apparait bien dans la page

2) Vérifie que le tableau possede bien les bonnes valeurs quand il y a dans la db:
   -un chat pour l'user testé
   -un record IN, puis un record OUT, puis un autre record IN dans cet ordre

https://github.com/a-kalin0/Cat-In-Cat-Out/blob/main/CICO/tests.py

1)testDisplayOnProfileIndex

2)testListContainsAll

[A indiquer : 
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

Blabla

# Tests d'intégration : Bilan 

Blabla

# Tests end-to-end : Bilan 

Blabla

# Tests physiques : Bilan

Blabla

# Bilan général des tests

Il est indéniable que le projet aurais pu être d'avantage testé, mais en considérant le fait que seul 3-4 personnes modifiaient le code, la possibilité de nuire au fonctionnement d'une fonctionnalité d'un autre est assez faible, ou du moins testable manuellement, facilement et rapidement.





