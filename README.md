# Anis Supercars

Application web de présentation et de gestion d'une collection de voitures de luxe et de supercars.

## Présentation

**Anis Supercars** propose une interface vitrine permettant aux visiteurs de découvrir une sélection de véhicules, de consulter leurs caractéristiques et de prendre contact avec l'équipe.

Le projet contient également une interface d'administration ainsi qu'une API PHP prévue pour communiquer avec une base de données MySQL.

## Fonctionnalités

### Côté visiteurs
- Page d'accueil avec une présentation de la marque et une mise en avant de véhicules.
- Catalogue de voitures.
- Recherche et filtres du catalogue (marque, prix, année et motorisation).
- Page de détails d'un véhicule : description, prix, caractéristiques techniques et galerie d'images.
- Formulaire de contact.
- Formulaire de demande d'essai.

### Administration
- Page de connexion administrateur.
- Tableau de bord avec des sections de gestion des véhicules, des demandes d'essai et des messages.
- Fonctions de gestion prévues dans les scripts JavaScript et les points d'accès PHP.

> **Important — état actuel du code :** les pages publiques utilisent actuellement des données d'exemple définies dans `js/script.js`. Le formulaire de contact et la connexion administrateur côté navigateur utilisent également une logique locale/de démonstration. Les fichiers PHP fournissent des points d'accès API et le schéma MySQL, mais l'ensemble du parcours front-end n'est pas encore connecté de bout en bout à ces API. L'authentification visible dans le JavaScript n'est pas une authentification sécurisée et ne doit pas être utilisée en production.

## Technologies utilisées

- **HTML5** : structure des pages.
- **CSS3** : mise en forme et responsive design.
- **JavaScript** : interactions, recherche, filtres, galerie et interface d'administration.
- **PHP** : API serveur.
- **MySQL** : stockage des véhicules, demandes d'essai, messages et comptes administrateurs.
- **XAMPP** : environnement local recommandé pour Apache, PHP et MySQL.

Des ressources externes sont chargées depuis Google Fonts, Font Awesome, Pexels et Unsplash. Une connexion Internet peut donc être nécessaire pour afficher certaines polices, icônes et images.

## Arborescence du projet

```text
SuperAuto--main/
├── README.md
├── LICENSE
├── Présentation Programmation Web.pdf
├── Rapport AutoConnect.pdf
└── VENTE DE VOITURE/
    └── VENTE DE VOITURE/
        ├── index.html
        ├── cars.html
        ├── car-details.html
        ├── contact.html
        ├── admin.html
        ├── css/
        │   └── style.css
        ├── js/
        │   ├── script.js
        │   ├── cars.js
        │   ├── car-details.js
        │   ├── contact.js
        │   └── admin.js
        ├── php/
        │   ├── config.php
        │   └── api/
        │       ├── cars.php
        │       ├── contact.php
        │       └── testdrives.php
        └── DataBase/
            └── Base/
                └── Cars.sql
```

## Installation et lancement en local

### 1. Prérequis

Installer [XAMPP](https://www.apachefriends.org/) ou un environnement équivalent contenant :
- Apache ;
- PHP ;
- MySQL ou MariaDB ;
- phpMyAdmin (facultatif, mais pratique pour importer la base).

### 2. Copier le projet

1. Décompresser l'archive du projet.
2. Copier le dossier `VENTE DE VOITURE` dans le dossier `htdocs` de XAMPP.
3. Vérifier le chemin obtenu. Avec l'arborescence actuelle, les fichiers du site se trouvent dans :

```text
htdocs/VENTE DE VOITURE/VENTE DE VOITURE/
```

### 3. Créer la base de données

1. Démarrer **Apache** et **MySQL** depuis le panneau de contrôle XAMPP.
2. Ouvrir phpMyAdmin à l'adresse `http://localhost/phpmyadmin`.
3. Importer le fichier :

```text
VENTE DE VOITURE/VENTE DE VOITURE/DataBase/Base/Cars.sql
```

Le script SQL crée la base `luxury_supercars`, ses tables et des données de démonstration.

### 4. Vérifier la configuration PHP

Ouvrir `php/config.php` et adapter les constantes à votre installation MySQL :

```php
define('DB_HOST', 'localhost');
define('DB_USERNAME', 'root');
define('DB_PASSWORD', '');
define('DB_NAME', 'luxury_supercars');
```

Ces valeurs correspondent à une configuration XAMPP locale courante. Si votre compte MySQL possède un mot de passe, renseignez-le dans `DB_PASSWORD`.

### 5. Ouvrir le site

Dans un navigateur, accéder à :

```text
http://localhost/VENTE%20DE%20VOITURE/VENTE%20DE%20VOITURE/index.html
```

Les autres pages sont accessibles depuis le menu : `cars.html`, `contact.html` et `admin.html`.

## API PHP

Les points d'accès présents dans `php/api/` sont :

| Fichier | Rôle |
|---|---|
| `cars.php` | Lecture, création, modification et suppression des véhicules (GET, POST, PUT, DELETE). |
| `contact.php` | Création et gestion des messages de contact. |
| `testdrives.php` | Création et gestion des demandes d'essai. |

La configuration PDO et plusieurs fonctions communes (réponses JSON, validation et nettoyage des entrées) se trouvent dans `php/config.php`.

Exemple d'URL locale pour consulter les véhicules via l'API :

```text
http://localhost/VENTE%20DE%20VOITURE/VENTE%20DE%20VOITURE/php/api/cars.php
```

## Structure de la base de données

La base `luxury_supercars` contient les tables suivantes :

| Table | Description |
|---|---|
| `cars` | Informations sur les voitures : marque, modèle, prix, année, motorisation, kilométrage, puissance, vitesse maximale et images. |
| `test_drive_requests` | Coordonnées et date souhaitée pour les demandes d'essai, avec leur statut. |
| `contact_messages` | Messages envoyés depuis le formulaire de contact et leur statut de traitement. |
| `admin_users` | Comptes administrateurs. |

Le fichier `Cars.sql` insère également plusieurs véhicules de démonstration.

## Identifiants de démonstration

Le script SQL contient un compte d'exemple et le JavaScript de l'interface d'administration vérifie actuellement les identifiants suivants :

- **Nom d'utilisateur :** `admin`
- **Mot de passe :** `admin123`

Ces identifiants sont réservés à la démonstration locale. **Ne les conservez pas en production.** Le contrôle JavaScript peut être contourné ; il faut mettre en place une authentification côté serveur, stocker uniquement des mots de passe hachés et protéger chaque opération d'administration.

## Sécurité et améliorations avant mise en production

Avant tout déploiement public :

- remplacer les identifiants et secrets de démonstration ;
- implémenter une authentification et une gestion de session sécurisées côté PHP ;
- vérifier l'autorisation sur chaque opération d'administration de l'API ;
- ne jamais transmettre de jeton administrateur fixe dans le code JavaScript ;
- valider les données côté serveur et utiliser des requêtes préparées ;
- configurer les origines CORS de façon restrictive plutôt que d'autoriser toutes les origines ;
- activer HTTPS et désactiver l'affichage des erreurs sensibles ;
- connecter les formulaires et les pages front-end aux API PHP si l'on souhaite utiliser réellement MySQL plutôt que les données locales de démonstration.

## Licence

Le dépôt contient un fichier `LICENSE`. Consultez-le pour connaître les conditions de réutilisation et de distribution du projet.
