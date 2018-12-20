# One Two GOooo !<!-- .element: id="title" -->
Fabien Mottier, Segan Salomon, Raphaël Margueron

20 décembre 2018


# **Introduction**
- Écriture d'histoires thématisées


# **Sommaire**
- Introduction
- Écriture
- Histoire validée
- Mode d'affichage
- Administration
- Amélioration


# **Écriture**
- Thème
- Contraintes
- Validation


## Contraintes
-   Génération de contraintes par thème
-   Deux types de contraintes
    -   Obligatoires
    -   Interdites
-   Récupération de nouvelles contraintes en AJAX
    -   Sauvegarde dans la session
        -   "Permet de ne pas devoir faire confiance à l'utilisateur" -> Sécurité
        -   Du thème choisi
        -   Des contraintes sélectionnées aléatoirement


## Validation
- Vérifications des contraintes
    - Côté client
    - Côté serveur (à partir des données sauvegardées dans la session)
    - Utilisation d’expression régulières.


# **Histoire validée**
Attributs par histoires :
- Like / Dislike
- Section commentaire


# **Mode d'affichage**
- Pagination
- Infinite Scroll
- Les types d'affichage
    - Aléatoire
    - Nouveau
    - Top
    - Par thème
    - Par utilisateur
    - Seul


## Pagination
L'affichage des histoires se fait par pagination Laravel
```php
App\Model::paginate(15);
```
```json
{
   "total": 50,
   "per_page": 15,
   "current_page": 1,
   "last_page": 4,
   "first_page_url": "http://laravel.app?page=1",
   "last_page_url": "http://laravel.app?page=4",
   "next_page_url": "http://laravel.app?page=2",
   "prev_page_url": null,
   "path": "http://laravel.app",
   "from": 1,
   "to": 15,
   "data":[...]
}
```


## Infinite Scroll
![infinite scroll](images/infinitescroll.jpeg)


## Aléatoire
```php
Model::inRandomOrder(seed)
```
- Multiples appels asychrones (AJAX)
- Conservation de l'ordre -> Conservation seed
    - Choix -> Premier chargement
    - Session
    - Réutilisation -> AJAX


## Top !
Formule de ranking

```php
$score = (2 * $nbLikes)
       - (3 * $nbDislikes)
       + (5 * $nbComments);
```


# **Administration**
- 3 types d'utilisateur:
    - Visiteur
    - Inscrit
    - Administrateur


## Visiteur
- Lecture des histoires
- Lecture des commentaires
- Visionnage du nombre de likes/dislikes


## Inscrit
- Écrire des histoires
- Commenter
- Liker / Disliker


## Administrateur
- Gérer les contraintes
- Gérer les thèmes


## Thèmes et contraintes
- Relation N<-->N
- Activation


# **Améliorations**
- Vue.js
- Fonctionnalités
    - Gestion de comptes
    - Modération
    - Utilisation de texte riche pour les histoires
    - Broullions
