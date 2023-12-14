# Choix de l'hébergement 
<img src="https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/1dd408fd-33b5-403f-aa0e-e7db55964fc6" width="250" height="250" alt="DigitalOcean_logo svg"/>


### 1. Facilité d'Utilisation :
Digital Ocean se distingue par sa plateforme conviviale, facilitant ainsi la gestion des ressources et la configuration des services, même pour les membres de notre équipe moins familiers avec les environnements cloud.

### 2. Tarification Transparente et Abordable :
Avec des plans tarifaires clairs et compétitifs, Digital Ocean nous permet de maîtriser notre budget tout en bénéficiant de services de haute qualité, un aspect crucial pour la réussite et la pérennité de notre projet. En plus, nous disposons du GitHub Student Pack, ce qui nous donne $200 dollars en crédits pour utiliser lors de notre projet.

### 3. Performance et Fiabilité :
La stabilité et la réactivité des serveurs de Digital Ocean sont des atouts indéniables pour assurer une expérience utilisateur optimale et un fonctionnement sans interruption de notre application de suivi.

### 4. Évolutivité :
À mesure que notre projet se développe et attire de nouveaux utilisateurs, la flexibilité de Digital Ocean en matière de ressources nous permet d'ajuster nos capacités en fonction des besoins, assurant ainsi une performance constante.

### 5. Large Gamme de Services :
L'accès à un large éventail de services et de solutions intégrées facilite la mise en œuvre de notre architecture, optimise les flux de travail et centralise la gestion des ressources.

### 6. Communauté et Ressources :
La présence d'une communauté active et la disponibilité de ressources éducatives constituent un support précieux pour notre équipe de développement, favorisant la résolution rapide des problèmes et l'adoption des meilleures pratiques.

### 7. Emplacements des Data Centers :
La répartition géographique des centres de données de Digital Ocean nous permet de minimiser la latence et d'améliorer la rapidité d'accès à notre application, un avantage significatif pour nos utilisateurs finaux.

### 8. Engagement envers la Sécurité :
La sécurité étant au cœur de nos préoccupations, l'engagement de Digital Ocean en matière de protection des données et des infrastructures renforce la confiance en la robustesse de notre solution.

# Configuration de l'hébergement

Nous avons utilisés les crédits qui sont donnés par GitHub Student Pack, nous avons $200 dollars pour avoir plusieurs composants pour l'hébergement.

Grâce à DigitalOcean il ne faut pas faire beaucoup de configurations en dehors du panneau de configuration, tout ce qui est "déploiement du serveur" est geré automatiquement dans un conteneur Docker par l'outil de création d'applications de Digital Ocean.

# Mise en place 

## Application

<details>
<summary> Pour configurer l'hébergement nous avons utilisé le déploiement par application offert par DigitalOcean, de cette manière nous pouvons sélectionner le _repository_ sur GitHub directement</summary>

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/ebcbd551-aa87-43a4-853f-9722e749d9a7)
</details>

De cette façon nous allons simplifier beaucoup d'étapes.

Nous pouvons sélectionner les branches que nous voulons déployer dans notre site. 

> [!IMPORTANT]
> À chaque fois qu'on met à jour la branche qui a été choisi pour le déploiement, DigitalOcean fait un redéploiement du site. C'est-à-dire que si le serveur Django a des mises à jour, il sera déployer immédiatement, il garde une étape du site en cache de cette manière pour l'utilisateur il n'y aura pas de coupures du service.

<details>
<summary>
Nous pouvons choisir directement si nous voulons attacher un space de stockage pour notre application, ajouter les variables d'environnement avec option de chiffrement directement intégré. Protégeant ainsi les clés d'accès ou les mots de passe qui seront utilisés.</summary>

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/aee440d4-ac50-40ac-b6b6-a7d20a458f21)
</details>

## Domaine

<details>
<summary>
Le domaine que nous avons acheté chez le Registrar OVH : **cico.ovh ** a été migré vers les name serveurs de DigitalOcean pour avoir une gestion automatique du DNS.</summary>

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/0bcc7700-382a-4993-853f-c8c0d5c1b302)
</details>

Ensuite, quand l'application a déjà été déployée nous pouvons assigner directement le domaine dans les paramètres de notre composant c'est-à-dire le projet CICO.

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/266fcf1f-3bb7-4138-b3d9-e6b9028edea3)

> [!NOTE]
> DigitalOcean offre un nom de domaine gratuit que nous pourrions utiliser dans l'application, mais nous avons considéré que c'est plus profesionnel d'avoir un nom de domaine qui répresente notre application.

## Base de données
<details>
<summary>
La DB a été déployée dans un composant qui peut être offert par DigitalOcean. Nous avons finalement décidé d'utiliser un composant PostGreSQL. 

Dans ce composant il y a déjà du monitoring qui est implémenté pour voir l'utilisation des ressources et les queries qui sont utilisés. Nous avons un suivi de tout ce qui se passe dans la base de données.
</summary>

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/219ff0d7-0cd9-45a0-bb9b-2d893bf0d5e5)
![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/afc4843d-7842-45a7-8d54-461627a1f853)


</details>

> [!NOTE]
> Nous pourrions même mettre en place des alertes pour prévenir le gestionnaire du site s'il y a des problèmes avec les ressources de la DB, l'application, etc.

## Media

Dans notre application les utilisateurs peuvent ajouter des images de leur(s) chat(s). Nous stockons les images ailleurs dans ce que nous appelons des "spaces", ici nous pouvons gérer le téléchargement des données des utilisateurs.

Nous stockons aussi dans ces "spaces" les ressources *statiques* que notre application utilise, ces données consistent dans les images, polices, du code accesible par tout le monde.

![image](https://github.com/a-kalin0/Cat-In-Cat-Out/assets/92795126/341511ce-6a5f-44c6-8d38-6e62b57636eb)


> [!NOTE]
> Nous avons mis en place, bien évidemment des mécanismes de sécurité pour empêcher n'importe quel utilisateur d'accéder aux ressources qui ne sont pas a lui.


