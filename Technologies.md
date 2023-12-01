# Backend

Django Vs node.js:

Avantages de Django: 
* le meilleur pour mettre un place rapidement un site simple, utile dans le cadre de ce projet dont le temps et limité.
* Le projet aura une forte utilisation de la db, Django possède un ORM facilitant l'interaction avec elle
* Sécurité intégrée meilleure que node.js (anti-injection SQL, etc)

Avantages de nodes.js
* Possibilité de traiter des requêtes en asynchrone, ce qui n'est pas une priorité dans notre cas, car la cible est réduite de base.
* Orienté single page application, qui est un très grand avantage quand la page est fort dynamique. Nous comptons faire un site simple, donc cet avantage ne serait pas utilisé a son plein potentiel

# Frontend

Choix du langage et justification : Python. Ayant une contrainte de temps (3 mois) et ayant besoin de maitriser rapidement un langage simple, populaire et utile pour tous les aspects de notre projet, Python est le langage le plus approprié pour notre contexte car on travaillera avec un seul langage pour le backend et le frontend. Dès lors, il nous sera plus simple de programmer notre webapp et on pourra aisément la tester via des tests unitaires, des tests d'intégration et des tests end-to-end. 

Choix du framework et justification : Django. 

Comparaison avec d'autres langages et frameworks existants : 

Avis de Mr Dubruille : Lorsque nous avons demandé à Mr Dubruille si notre choix technologique pour le développement en frontend et backend était possible, il nous a répondu que oui si le frontend n'était pas trop gourmand en calculs de données ou en interactions clients. C'est excellent pour nous car notre webapp consiste simplement en de l'affichage de données traités côté backend.

# DB

Nous utilisons la DB interne à Django, sqlite. Afin de minimiser les applications tierces, dans l'objectif de permettre l'implémentation rapide et simple du site.

# Techno intégrée

# Caméra
Nous avons choisis d'utiliser 2 caméra afin de pouvoir voir les rentrée et sortie du chat. Il y aurait donc 2 caméra : une à l'extérieur de la maison et une à l'intérieur.

Voici la caméra que nous comptons utiliser:

[Module caméra v3 Raspberry Pi](https://www.kubii.com/fr/accessoires-officiels-raspberry-pi/3878-1690-module-camera-v3-raspberry-pi-3272496313699.html#/angle-grand_angle_120)

Elle a plusieurs avantages:
* présence  d'un mode HDR pour capturer des photos et vidéos nettes et détaillée
* capteur 12 mégapixel (5 MP sur d'autres caméras)
* angle de vision de 120° en plus de 75° qui est le standard (75° ailleurs seulement)
* Autofocus à détection de phase (PDAF) pour une mise au point rapide  : important pour prendre des clichés nettes du chat et pouvoir traiter les images capturées.

Son poids est un des seuls désavatange : 4,3g

Pour la connecter au Rasbery Pi, nous devrions utiliser ce cable:

[Nappe pour Caméra Pi Zero](https://www.kubii.com/fr/cables-adaptateurs-convertisseurs/1830-cable-pour-camera-pi-zero-edition-kubii-3272496006768.html)

# Capteurs
En ce qui concerne le capteur perpendiculaire au sol et dans l'angle de la caméra, nous sommes parti sur le [capteur infrarouge AM312](https://www.tinytronics.nl/shop/en/sensors/motion/ir-pyroelectric-infrared-pir-motion-sensor-detector-module-mini).

On la choisi pour plusieurs raison : 

- Il est compatible avec le Raspberry Pi Zero 2W
- Distance jusqu'à 3.65 m
- 100 degré d'angle de détection
- Dimension adapté a notre petit module (12 mm x 25 mm)
- Voltage compatible (2.7 - 6 V)
- Consommation faible (15 micro-ampère)
- Poids léger (~20 grammes)



# Microcontrôleur

[Arduino Nano 33 IoT](https://store.arduino.cc/products/arduino-nano-33-iot) VS [Raspberry Pi Zero 2W](https://www.kubii.com/fr/cartes-raspberry-pi/3455-raspberry-pi-zero-2-w-5056561800004.html)

Avantages de l'Arduino Nano 33 IoT
* Taille est compacte, il est petit et léger, ce qui le rend idéal pour notre projet 
* Il a une consommation d'énergie faible ce qui est intéressant étant donné que notre projet demandera à être alimenté pendant plusieurs heures voir jours.
* On peut le programmer en MicroPython, ce qui est fort avantageux pour nous qui l'avons déjà utilisé.
* Il est plus cher que le Raspberry.

Désavantages de l'Arduino Nano 33 IoT
* Sa puissance de calcul est limitée par rapport au Raspberry Pi, ce qui rendra le traitement des données et des images plus complexe.
* Il ne dispose pas de port prévu pour une caméra ce qui demandera d'installer des modules complémentaires ainsi rendant la tâche plus compliquée.

Avantages du Raspberry Pi Zero 2W
* Puissance de calcul plus élevée que le Nano 33 IoT.
* Il peut également être programmé en MicroPython.
* Dispose d'un port pour caméra ce qui rend la manipulation des images plus accessible.

Désavantages du Raspberry Pi Zero 2W
* Taille plus grande.
* Consommation d'énergie plus élevée.

Nous avons décidé de choisir le Raspberry Pi Zero 2W dû à ses avantages qui sont plus importants pour mener à bien le plus rapidement notre projet. 

# Alimentation


# Électronique 
## Matériaux pour coque 
* On a besoin d'une coque résistante aux chocs, pas nécessairement résistant à l'environnement car le module est en intérieur.
* Il faut que l'on puisse l'imprimer le plus aisément avec une imprimante Creality Ender 3.
* Réduire le coût sans rechigner sur la solidité.
* Un matériaux éco-responsable serait un plus.
* Mieux si facilité de retouche en post-traitement.

Matériaux | solidité | compatible imprimante | prix | post-traitement | écologique 
--------- | -------- | --------------------- | ---- | --------------- | ----------
PLA | cassant/peu résistant | oui | 23 euros/kg | facile | éco-sourcé(amidon/maïs)
PETG | solide/flexible | oui | 28 euros/kg | faisable | non
ABS | très solide/pas flex | oui mais compliqué  | 23 euros/kg | difficile(via acétone) | non

PLA vs PETG : 
* Le PLA est trop cassant et fragile au possible chocs aux quotidien alors que le PETG est solide et un peu flexible.
* Le PLA est de source écologique et est biodégradable dans certaines condition alors que le PETG ne l'est pas.
* Le PLA est un peu moins cher mais le désavantage de la faible solidité est un facteur décisif sur sa disqualification.

  ==> PETG GAGNE

PETG vs ABS : 
* Les deux filaments sont très solide, l'ABS est plus résistant aux chocs et le PETG est un peu flexible.
* L'ABS est difficile à l'impression et demande du paramétrage complexe, il faut prévoir de rater plusieurs impressions.
* Le PETG est plus accessible et facile d'impression et ne demande pas beaucoup de paramétrage complexe.

  ==> PETG GAGNE : on a toujours une bonne solidité aux chocs et 

 **On choisis le PETG comme matériaux d'impression 3d.**

## Logiciel de modélisation coque
* On a besoin d'un logiciel n'ayant pas une grosse barrière de difficulté pour commencer à modéliser.
* Le logiciel devrait permettre de faciliter le travail en équipe.
* Il doit être optimiser pour faire du modeling de pièce mécaniques/industrielles
* Qu'il soit utilisable gratuitement sans mettre des battons dans les roues avec des fonctionnalités utiles bloquées.



## Système fixation 
* Il faut que la méthode soit la plus flexible pour pouvoir s'adapter aux maximum de surfaces sur lesquelles le module pourrait être accroché.
* Faire que l'installation soit la plus facile et intuitive possible pour le client.
* Il faut que le système puisse supporter le module avec une marge pour éviter les mouvements et rotations, dans le but de garder le module perpendiculaire à la surface de support et parallèle aux sol.

  ==> Pour essayer de valider les critères ci-dessus et par faciliter de développement, on a choisit un système d'aimantation via des [aimants rond avec surface adhésive en néodyme](https://www.brico.be/fr/atelier-materiaux/quincaillerie/fixations/aimants/disque-magnetique-fix-o-moll-neodym-argent-12mm-6pcs/10095546).


  * Une puissance magnétique capable de supporter 4kg par aimant, on en aura 2 intégrés à l'arrière du module et 2 que le client fixera sur la surface de support du module.
  * Pas de placage au nickel ce qui rend les aimants en néodyme sujet à la corrosion. Mais dans notre cas les aimants seront dans un environnement sec à l'intérieur donc non sujet à l'eau et grande température (80°c pour que l'aimant perde en efficacité).
  * Vu la force de tels aimants, un simple coup ou choc occasionnel ne devrait pas faire bouger le module.

**Visualisation de la solution :**
 
![fixation](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/93075494/436a1172-1d39-4911-a88d-050e5f79a715)



<!-- # Serveurs -->

<!-- # Outils DevOps -->

<!-- # Outils Testing -->

<!-- # ... -->

