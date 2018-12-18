---
title:
- Présentation de OneTwoGo
author:
- Margueron Raphaël
- Mottier Fabien
- Salomon Segan
theme:
- Warsaw
output:
  beamer_presentation:
    slide_level: 3
---

# Ajout d'histoires

## Thèmes

-   Carrousel de thème

## Contraintes

-   Génération de contraintes par thème
-   Deux types de contraintes
    -   Obligatoire
    -   Interdis
-   Récupération des nouvelles contraintes en AJAX

    -   Sauvegarde dans la session
        -   "Permet de ne pas devoir faire confiance à l'utilisateur" -> Sécurité
        -   Du thème choisi
        -   Des contraintes sélectionnées aléatoirement


# Ajout d'histoires

## Validations

-   Vérifications contraintes
    -   Côté client
    -   Côté serveur (à partir des données sauvegardées dans la session)
    -   Utilisation d’expression régulières.

# Les tris

-   L'affichage des pages se fait par pagination laravel
-   Combiné avec un scroll infini

# Les tris

### Aléatoire

-   Affichage des histoires dans un ordre aléatoire.
-   Utilisation de Model::inRandomOrder(seed)
    -   Étant donnée que de multiple appel asychrone (AJAX) devont être effectué
    -   Toute la finesse réside dans le choix de la seed, pour ne pas avoir plusieurs fois les mêmes histoires.
    -   Une seed est choisi uniquement à l'appel de la route "Affichage aléatoire"
    -   Est transmise par la session pour qu'a l'appel de la route AJAX se soit toujours celle-ci qui est utilisé
        <!-- - C'est plus comme ça
        La "graine" est générée pour chaque session et utilise le hashcode du token csrf de l'utilisateur -->

# Les tris

### Nouveaux

-   Affichage des histoires dans l'ordre de création du plus récent au plus ancien.

# Les tris

### Top !

-   Affichage des histoires dans un ordre aléatoire.
-   Utilisation d'une fonction évaluant le nombre de "like", "dislike" et commentaires
    -   Chaque critère possède un poids
    -   Le poids est utilisé pour trier les histoires
    -   Du meilleur score au plus mauvais

# Les tris

### Thèmes

-   Affichage de toutes les histoires pour un thème donné

# Les tris

### Utilisateurs

-   Affichage de toutes les histoires pour un utilisateur donné

# Les histoires

-   Chaque histoire chargée vient s'afficher en dessous d'une autre de manière dynamique
-   Chaque histoire est limitée par des contraintes
    -   Celles qu'elle doit posséder
    -   Celles qu'elle ne doit pas posséder
-   Possède un thème
-   Chargement par scroll "infini"
-   Les histoires trop longues sont tronquées et un bouton pour l'étendre apparait
-   Pour pouvoir interagir avec une histoire l'utilisateur doit être authentifié

# Les histoires

### Attributs des histoires

-   Chaque histoire possède un certain nombre de :
    -   Like
    -   Dislike
    -   Commentaire
-   Le nombre de chacun des attributs est affiché à côté de son icône

# Les histoires

### Like/Dislike

| Etat initial |  Action | Résultat |
| :----------: | :-----: | :------: |
|     rien     |   like  |   Like   |
|     rien     | dislike |  Dislike |
|     like     |   like  |   rien   |
|     like     | dislike |  dislike |
|    dislike   |   like  |   like   |
|    dislike   | dislike |   rien   |

# Les histoires

### Les commentaires

-   Les commentaires sont affichables en cliquant sur l'icône
    -   Ils sont alors triés dans l'ordre du plus récent au plus ancien
    -   Affichage du nom de l'auteur, de la date et du texte du commentaire

# Conclusion
