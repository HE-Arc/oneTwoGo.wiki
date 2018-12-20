# Comptes

Avec le seeder de base, il existe deux comptes
* Admin
* User

N'importe quel utilisateur peut afficher les histoires.

User est un utilisateur standard (status obtenu à la création de n'importe quel compte), il peut ajouter des histoires, aimer des histoires (likes/dislikes) et poster des commentaires.

Admin peut en plus gérer les thèmes et les contraintes.

## Connexion

1. Cliquer sur le bouton connexion, en haut à droite.
2. Saisir l'un des comptes ci-dessous
    * **Admin : email : admin@onetwogo.ch / pass : 123456**
    * User : email : user@onetwogo.ch / pass : 123456
    * Ou un autre compte créer (voir ci-dessous)

## Inscription

1. Cliquer sur le bouton inscription
2. Remplir les champs demandés

# Histoires

## Poster une histoire

1. Cliquer sur le menu "Ecrire" en étant connecté (voir ci-dessus).
2. Choisir son thème parmis ceux disponibles.
3. Écrire son histoire en respectant les contraintes.
    1. Les contraintes "Doit contenir" doivent toutes être à plus de 1 (compris) pour pouvoir valider le formulaire.
    2. Les contraintes "Ne doit pas contenir" doivent toutes être à moins de 0 (compris) pour pouvoir valider le formulaire.
4. Choisir un titre pour son histoire.
5. Valider

Il est possible d'obtenir de nouvelles les contraintes pour le thèmes actuel en cliquant sur l'icone des flèches qui se croisent.

## Consulter une histoire

Pour consulter des histoires, il faut choisir parmis les 4 flux d'histoires :
* Aléatoire : Des histoires vont apparaître aléatoirement sans doublons.
* Nouveau : Les histoires les plus récentes sont affiché en premier dans la liste
* Top : Les histoires qui on le meilleurs score sont en premier :
    * Fonction de score : (2 * nombre de likes) + (-3 * nombres de dislikes) + (5 * nombre de commentaires));
* Par thème : Permet d'afficher les histoires uniquement sur un thème. Il est également accessible en cliquant sous les titres de histoires en plus du menu.
* Par utilisateur : En cliquant sur le nom de l'utilisateur en bas d'une histoire, il est possible d'accèder à la page des histoires posté par cet utilisateur. Il est également possible d'accèder sa propre page avec le menu en haut à droite puis "Mes histoires".

Si l'histoire ne s'affiche pas entièrement, il est possible de l'afficher en cliquant sur la flèche vers le bas.

## Evaluer une histoire

Pour evaluer les histoires il suffi de cliquer sur l'un des pouces en bas à gauche d'une histoire.

## Commentaires

Il est possible d'ouvrir la section commentaire en cliquant sur le bouton en forme de bulle.

Une fois la section commentaire ouverte, il est possible d'en poster un avec les champs disponibles.

# Gestion

En étant connecté avec le compte admin, il est possible d'activer et désactiver des thèmes et contraintes, et d'en ajouter.

Pour accèder aux menus de gestion en suffi de cliquer sur le nom de l'utilisateur connecté (en l'occurance admin, en haut à droite) puis Thèmes ou Contraintes.

Il n'est ni possible de supprimer un Thème ou une Contrainte par souci de cohérance. En effet si un utilisateur poste une histoire avec cette contrainte ou avec ce thème, il ne serai  plus possible de savoir sous quel thème ou avec quelle contrainte il a été posté.

Nous avons donc préférer d'uniquement pouvoir désactiver thèmes et contraintes, pour pouvoir retirer de la création ceux-ci.

# Thèmes

## Ajout

1. Cliquer sur Nouveau.
2. Puis remplisser les champs :
    1. Un titre au thème (afficher sous les histoires)
    2. Et une proposition de titre.
    3. Et des contraintes.

# Contraintes

Pareil que pour thèmes, l'ajout se fait très simplement.

En cliquant sur une contrainte il est possible de l'affecté ou la dé-affecté à un thème.

On peut également choisr si la contrainte devera se trouver dans la zone de contenir ou non.
