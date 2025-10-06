## architecture globale
    - Base de données mySQL et mongoDB
    - Back-end Spring/Java
    - Front-end ReactJS avec Material UI comme bibliothèque de composants

## Back-end
API REST

Architecture MVC "moderne" en couches avec par entité :
    - Un repository permettant l'accès à la table correspondante de la base de données et la conversion des données en objets Java
    - Un service prenant comme dépendance le repository correspondant et servant au traitement/logique métier sur les objets pour les transmettre à la couche suivante
    - Un Controller prenant comme dépendance le service correspondant, gérant le routing de l'API lié à l'entité donnée, appelant les méthodes du service correspondant en fonction de la requête http reçue.

Gestion de la sécurité :
    - AuthController pour gestion de l'authentification et l'autorisation liée, génération de JWTtoken à renvoyer au front-end pour la connexion.
    - Gestion des CORS (qui permet tout, mais qui a le mérite d'être là)

Initialisation : 
    - Fuzzing des bases de données avec de la fake data en utilisant la librairie Faker

## Front-end
    - Point d'entrée App.js utilisant React-Router pour la redirection vers les différentes pages de l'application en fonction des interactions utilisateur
    - Interfaçage en "composants" fonctionnels React. Les pages sont des fonctions qui gèrent la logique métier et retournent du JSX dans lequel est imbriquée les données traitées dans les fonctions (ou celles passées en props, mais ce n'est pas le cas ici). Elles-mêmes sont faites de composants, ici importés de materialUI, mais qui peuvent être définis directement dans le code (comme c'est ici le cas pour la div "centeredSpinner" dans "EmployeeForm", qui crée un layout pour ses composants enfants à l'aide de la props children)
    - Des fonctions services appelées par les composants au moment où ils sont "montés" (via useEffect) pour gérer la communication avec l'API et les requêtes HTTP correspondantes avec la librairie Axios

## Dockerisation/Déploiement

    - Un dockerfile pour le front permettant de créer une image de l'application à partir d'une image nginx
    - Un dockerfile pour le bqck permettant de créer une image de l'application à partir d'une image maven
    - un dockerCompose créant le build final en gérant l'ordre des dépendances de chaque "stage"

