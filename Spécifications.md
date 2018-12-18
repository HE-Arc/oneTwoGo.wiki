# Spécifications

  * **Système d'authentification**
    * Connexion
    * Déconnexion
    * Récupération de compte

  - **Resources**
    * histoires
    * utilisateurs
    * contraintes
    * thèmes
    * évaluations
    * commentaires

  * **Type de client**
    * Administrateur
    * Modérateurs (s'ajoutant au fil du temps)
    * Visiteurs

  - **Rédaction des histoires**
    * Sélection d'un thème
    * Distribution de contraintes pour le thème choisi (5)
    * Rédaction d'une histoire
    * Validation par le serveur
    * Publication sur la page de l'utilisateur
    * Ajout dans les nouveautés (Trend Fresh)

  * **UI**
    * Affichage des histoires par trends
    * Système de évaluations
    * Système de commentaires
    * Gestion et sélection des "trends"
    * Dashboard utilisateur avec la galerie de ses propres histoires
      * Consultation de toutes les histoires rédigées par l'utilisateur en question
      * Suppression d'une de ses propres histoires

  - **Gestion des histoires**
    * Interdiction de modifier une histoire déjà publiée

#### NiceToHave
  * **Recherche**
    - Recherche par mots-clefs, thèmes, nom d'utilisateurs, etc

  - **Rédaction des histoires**
    - Validation en temps réel côté client

  * **Utilisateurs**
    - Rang de l'utilisateur (utilisateur à modérateur)
    - Eligibilité pour devenir modo, 300 jours, 20 histoires avec de bonnes appréciations

  - **Gestion des histoires (Administration)**
    1. Suppression d'une histoire
    2. Requête de suppression
    3. Visible par les modos
    4. La supprime si ~60% des modos votent oui.

##### Informations
  * Table associative -> histoire => contraintes
