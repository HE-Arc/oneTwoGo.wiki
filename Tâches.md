### MVP
  - Squelette de base
    * app.blade.php
    * Home
      * Affichage des histoires (par thèmes, dans un second temps les trier)
      * INFO:(Affichage d'aperçus des histoires en utilisant (Tell/index.blade.php))

  * Histoire (extends app.blade.php)
    * Création
      * Contraintes
      * Thèmes
    * Consultation (Tell/show.blade.php)
    * etc

  - Administration
    * CRUD des contraintes
    * CRUD des thèmes

### AfterMVP

  * Home
    * Ranking des histoires
      * Trend (AfterMVP)
      * Fresh (AfterMVP)  

  - Algorithme
    * Contraintes des thèmes
    * Censures

  * Histoire->Interactions
    * Commentaires
    * Evaluations
      * UpVote
      * DownVote

### NiceToHave

  * Utilisateur
    * Dashboard
      * Ses histoires
      * (Statistiques)
    * Ranking des utilisateurs
      * Visiteur à modérateur

  - Administration/Modération
    * Suppression d'une histoire