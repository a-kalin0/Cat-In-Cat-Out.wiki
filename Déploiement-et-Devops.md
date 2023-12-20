# Déploiement du projet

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

# Devops et CI/CD

Pour garantir la stabilité du projet tout au long du développement, un GitHub action a été mis en place pour effectuer les tests unitaires de Django automatiquement lors d'un push sur la branche main.

Le script installe les dépendances nécessaire, la migration de la base de données et enfin lance les tests. 

Lien du script :

https://github.com/a-kalin0/Cat-In-Cat-Out/blob/main/.github/workflows/django.yml

