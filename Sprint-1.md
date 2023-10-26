Auteur: Lucas Pironet

# Sprint Planning Meeting

Effectué le 21/09. Le groupe à décidé de focaliser ce meeting sur la préparation du projet, la recherche de technologie, séparation des US en tanche techniques. Chaque membre est responsable d'une partie. Les technologies doivent être trouvée pour la moitié du wiki, l'avancement du projet en lui-même commencera apres cette moitié.

Nous avons essayé de diviser les us, mais nous avons du mal a les diviser en us suffisament petites pour qu'elle correspondent à l'idée de vdm (suffisemment petites pour etre faite en 1-2 jour)

choix du Product owner: antoine
choix du scrum master: lucas

on a réparti les taches principales de chacun (qui fait du dev, qui de l'elec, etc...)


# Daily Scrum Meeting

Nous communiquons au travers discord et occasionnellement en présentiel durant la semaine. Chaque "découverte" est annoncée au préalable sur discord, puis notée dans le wiki si elle est bien envisageable.
Les meeting de quart de sprint sont organisés le lundi ou mardi, en fonction de l'horaire de cours de membre, afin de mettre en commun les avancements fait pendant le weekend et préparer la semaine.

28/9


```
Autheur: Lucas

Olivia a terminé ses TT

olivia a trouvé des micro controlerus: arduino mini, petit et python, mais pour connecter la caméra il faudra des extentions mais possible
raspberry, plus grand, mais il a des module prédisposé pour les caméras   micropython.

pour assurer la compatibilité avec la caméra, il faut voir l'alimentation des pins du microcontroleur

arduino ne fait pas de vrai multithreading.

le traitement d'image ne se fait pas sur le microcontroleur

pour traiter l'image: 2 options: screenshots a intervale régulier ou garder les 5 dernieres secondes en memoire

! si on traite les image sur le serveur, il faudra faire des tests de charge si il y a plusieurs chatiere/caméra.


a priori on partirait sur un raspberry, car il y a des ports dédiés pour un caméra

si le raspberry est un mini-pc, on pourrait faire du traitement d'image dessus immédiatement + si il y a une carte mémoire on peut stocker les images sans les envoyer sur le réseau

On découvre que django semble aussi etre un framework frontend, il semble etre parfait pour la situation

on semble avoir trouvé le module caméra pour le pcb, mais il faut prévoir un accessoire supplémentaire (nappe orange)

cloud: firebase, mais nosql -> voir si c'est adaptable
sinon, hebergeur classique

Ne pas oublier de demander a un véterinaire

Il faut completer la partie intégration

un canal groupe a été ouvert

il faut prévoir un endroit dans le wiki pour décrire la méthodologie de programmation

avancement hebergement:
firebase peut etre fait avec un base extere, mais trouvé un alternative open source avec db sql, avec l'authentification par reseau/num téléphone -> supabase

sotero: programme pour génerer les bilbliographie automatiquement

capteur: capteur de mouvement ? sauf que angle de 110 -> rique de faux positif
capteur d'obstacle, placer pour vzerifier l'ouverture de la catière -> verifier compatibilité avec pcb


materiaux 3impression : petg

outils de modélisation: freecat ou oneshape



django: peut generer des pages html, mais travaille coté serveur-> travail complique si le site est fort dynamique => client side faible

arduino est tout de suite mort, car pas de caméra

pour traitement local ou serveur -> il faut voir la différence de consomation

opencv pour detection d'image, mais installer ça sur raspberry est difficile, donc mieux de tester le code sur le pc


=> django validé pour frontend front et back

la parite intégration est finie

```


28/09

```

Autheur: Lucas

Olivia a terminé ses TT

olivia a trouvé des micro controlerus: arduino mini, petit et python, mais pour connecter la caméra il faudra des extentions mais possible
raspberry, plus grand, mais il a des module prédisposé pour les caméras   micropython.

pour assurer la compatibilité avec la caméra, il faut voir l'alimentation des pins du microcontroleur

arduino ne fait pas de vrai multithreading.

le traitement d'image ne se fait pas sur le microcontroleur

pour traiter l'image: 2 options: screenshots a intervale régulier ou garder les 5 dernieres secondes en memoire

! si on traite les image sur le serveur, il faudra faire des tests de charge si il y a plusieurs chatiere/caméra.


a priori on partirait sur un raspberry, car il y a des ports dédiés pour un caméra

si le raspberry est un mini-pc, on pourrait faire du traitement d'image dessus immédiatement + si il y a une carte mémoire on peut stocker les images sans les envoyer sur le réseau

On découvre que django semble aussi etre un framework frontend, il semble etre parfait pour la situation

on semble avoir trouvé le module caméra pour le pcb, mais il faut prévoir un accessoire supplémentaire (nappe orange)

cloud: firebase, mais nosql -> voir si c'est adaptable
sinon, hebergeur classique

Ne pas oublier de demander a un véterinaire

Il faut completer la partie intégration

un canal groupe a été ouvert

il faut prévoir un endroit dans le wiki pour décrire la méthodologie de programmation

avancement hebergement:
firebase peut etre fait avec un base extere, mais trouvé un alternative open source avec db sql, avec l'authentification par reseau/num téléphone -> supabase

sotero: programme pour génerer les bilbliographie automatiquement

capteur: capteur de mouvement ? sauf que angle de 110 -> rique de faux positif
capteur d'obstacle, placer pour vzerifier l'ouverture de la catière -> verifier compatibilité avec pcb


materiaux 3impression : petg

outils de modélisation: freecat ou oneshape



django: peut generer des pages html, mais travaille coté serveur-> travail complique si le site est fort dynamique => client side faible

arduino est tout de suite mort, car pas de caméra

pour traitement local ou serveur -> il faut voir la différence de consomation

opencv pour detection d'image, mais installer ça sur raspberry est difficile, donc mieux de tester le code sur le pc


=> django validé pour frontend front et back

la parite intégration est finie

```
# Sprint Review

Très peu d'avancement, la review ne correspondant pas a ce qui est attendu d'une sprint review. Il est impératif qu'on commence des US et qu'on retravaille le backlog.

# Sprint Retrospective

```
Sprint Retrospective 08-10-2023

scribe : sprint 1 -> Arthur

==> Remplissage de l'excel du sprint retrospective 1 

==> Migration de gestionnaire de tâches de trello à github project

==> Discussion interne dans le groupe (par ordre alphabétique) 

- Iglesias Carlos : Bon feeling mais comme chacun a fait ses trucs de son côté c'était dur de savoir les avancements ==> Réunions courtes de 10 minutes par jours pour savoir les avancées. Notifier les avancements dès qu'il y en a et pas attendre les sprints meetings (Lucas). 

- Iv Anthony : Bon feeling. Point négatif : même chose que Carlos. 

- Kalinowska Arthur : Mitigé. Problèmes de communication (beaucoup d'interruptions). Même point de vue que Carlos et Anthony 

- Kinnen Olivia : Communication ==> Tour de table sans interruption en se mordant la langue. Pas assez d'initiatives prises (==> formations, recherches, travaux) ==> Ne pas hésiter à communiquer. Positif : personne n'a et ne désertera le groupe. On veut tous réussir ce cours 

- Moens Pennewaert Antoine : Négatif -> initiatives (même point de vue qu'Olivia). Communication -> idem que Carlos, Anthony, Arthur et Olivia. Positif : Groupe soudé. 

- Pironet Lucas : Positif -> organisation bien meilleure que les groupes que l'année passée, plus pro. Aspects négatifs déjà bien expliqués par les autres membres du groupe (communication, interruptions !!!). Pour les US -> Plus efficace qu'une personne s'occupe du reformatage des US ? Dans l'ensemble, bon espoir

- Saragossi Tatiana : Bonne entente, même longueur d'onde, on veut tous réussir. Bon équilibre au nniveau de la répartition des rôles. Points négatifs idem que les autres ==> Proposition : quand on discute, se déconnecter des écrans et ne pas faire des sous groupes dans le groupe

==> Sprint planning pour le sprint 2 

Commandes : Antoine paye tout 

Trucs à faire pour les 2 prochaines semaines : 

1. Avancer sur le site web ==> Pages principales, texte, etc. + backend 
2. Avoir tout le matériel 
3. Avancer dans la conception des schémas et autres 
4. Faire les maquettes
5. 

Prochain scribe : Tatiana

Prochain scrum master : Arthur

Prochain modérateur de parole : Carlos
```


Sprint Retrospective : [Lien](https://ephec.sharepoint.com/:x:/r/sites/Projetdintgrationtudiants2023-Groupe2-CICOCatInCatOut/Documents%20partages/G2%20-%20CICO%20(Cat%20In%20Cat%20Out)/G02_Int%C3%A9gration-2023_Resume-activites_Retrospective.xlsx?d=w372bf428ddeb4132b25767812c9dd23e&csf=1&web=1&e=hK8eoF)


![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/114411228/c619bea2-71bc-420e-92a7-4fc9f066e85e)
![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/114411228/511cf294-5215-4b31-b7c4-374253250438)
