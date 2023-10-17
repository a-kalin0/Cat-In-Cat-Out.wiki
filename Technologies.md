# Backend

Django Vs node.js:

Avantages de Django: 
* le meilleur pour mettre un place rapidement un site simple, utile dans le cadre de ce projet dont le temps et limité.
* Le projet aura une forte utilisation de la db, Django possède un ORM facilitant l'interaction avec elle
* Sécurité intégrée meilleure que node.js (anti-injection SQL, etc)

Avantages de nodes.js
* Possibilité de traiter des requêtes en asynchrone, ce qui n'est pas une priorité dans notre cas, car la cible est réduite de base.
*

# Frontend

Choix du langage et justification : Python. Ayant une contrainte de temps (3 mois) et ayant besoin de maitriser rapidement un langage simple, populaire et utile pour tous les aspects de notre projet, Python est le langage le plus approprié pour notre contexte car on travaillera avec un seul langage pour le backend et le frontend. Dès lors, il nous sera plus simple de programmer notre webapp et on pourra aisément la tester via des tests unitaires, des tests d'intégration et des tests end-to-end. 

Choix du framework et justification : Django. 

Comparaison avec d'autres langages et frameworks existants : 

Avis de Mr Dubruille : Lorsque nous avons demandé à Mr Dubruille si notre choix technologique pour le développement en frontend et backend était possible, il nous a répondu que oui si le frontend n'était pas trop gourmand en calculs de données ou en interactions clients. C'est excellent pour nous car notre webapp consiste simplement en de l'affichage de données traités côté backend.

# DB

Maria Db ou DB intégrée à la plateforme d'hébergement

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
En ce qui concerne le capteur perpendiculaire au sol, nous sommes parti sur le [capteur d'obstacle FC 51](https://www.otronic.nl/fr/module-infrarouge-devitement-dobstacles-hw-201.html) pour le capteur perpendiculaire aux sol car on a pas besoin d'une grande distance pour ce capteur là.

On la choisi pour plusieurs raison : 

- Il est compatible avec le microcontrôleur qu'on a choisi (le Raspberry Pi Zero 2W)
- Le capteur peut mesurer une distance entre 2-30 cm ce qui est suffisant pour comme capteur perpendiculaire 
- Le capteur ne consomme pas beaucoup en terme d'énergie et fonctionne en 3.3V et 5V selon l'usage
- Le poids du capteur est très léger moins de 10 grammes
- Le capteur a une taille compacte, environ 4.5 cm de longueur, 1.4 cm de largeur et 0.9 cm de hauteur

Code pour connecter le capteur d'obstacle FC 51 au microcontrôleur :

[Capteur de proximité Infrarouge – FC 51 – Raspberry PI](https://mataucarre.fr/index.php/2017/05/24/capteur-de-proximite-infra-rouge-fc-51-raspberry-pi)


***

Le deuxième capteurs dans l'angle de la caméra qui devra allumer la caméra sera le [PIR Mini Sensor](https://www.parallax.com/product/pir-mini-sensor).

- Il est compatible avec le Raspberry Pi Zero 2W
- Distance jusqu'à 3.65 m
- 100 degré d'angle de détection
- Dimension adapté a notre petit module ( 3cm , 1cm , 1cm)
- Voltage compatible (2.7 - 6 V)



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

Nous avons décidé de choisir une batterie externe rechargeable. Il y en aurait 2 pour que l'une puisse se charger pendant que l'autre est utilisée.
Nos contraintes pour le choix de cette batterie est qu'elle doit être la plus petite possible étant donné la taille de notre projet et avoir également une grande capacité pour permettre que le dispositif soit en marche le plus longtemps possible. Sans oublier le prix car l'utilisateur devra en avoir 2 et on veut rendre notre dispositif le plus accessible à ce niveau.

Nous avons choisis de prendre la [batterie externe 20000mAh PD 3.0 / QC 4.0](https://www.kubii.com/fr/batteries-piles/3298-1303-batterie-externe-20000mah-pd-30-qc-40-3272496306196.html#/couleur-noir).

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



## Système fixation ==> Collant double face , ventouse.

# Serveurs

# Outils DevOps

# Outils Testing

# ...

