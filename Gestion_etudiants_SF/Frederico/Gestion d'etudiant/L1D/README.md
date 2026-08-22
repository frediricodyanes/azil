# Sujet 1 : Gestion des Étudiants — Application Symfony

Projet : **Frederico_437 / LA / 25-26_L1D**

Application web Symfony 6.4 permettant à un administrateur de gérer les étudiants (ajouter, modifier, supprimer, rechercher, afficher la liste), avec authentification obligatoire.

## Fonctionnalités implémentées

- ✅ Authentification administrateur (formulaire de connexion, session sécurisée, déconnexion)
- ✅ Ajouter un étudiant
- ✅ Modifier un étudiant
- ✅ Supprimer un étudiant (avec confirmation + protection CSRF)
- ✅ Rechercher un étudiant (par nom, prénom, email ou filière)
- ✅ Afficher la liste des étudiants
- ✅ Toutes les pages de gestion sont protégées : impossible d'y accéder sans être connecté

## Stack technique

- PHP 8.1+, Symfony 6.4 (LTS)
- Doctrine ORM avec base de données **SQLite** (aucun serveur MySQL à installer, fichier `var/data.db`)
- Twig + Bootstrap 5 (CDN, aucune configuration webpack nécessaire)
- Routing par attributs PHP, formulaires Symfony avec validation

## ⚠️ Important

Ce projet a été écrit intégralement à la main en suivant précisément les conventions Symfony 6.4, mais **n'a pas pu être exécuté ni testé** dans l'environnement où il a été généré (pas de PHP/Composer disponibles, et accès à Packagist bloqué). Suis les étapes ci-dessous sur ta machine (avec PHP installé) pour l'installer et le lancer. Si une erreur apparaît, montre-la-moi et je corrigerai le fichier concerné.

## Installation

### Prérequis
- PHP 8.1 ou supérieur, avec les extensions `pdo_sqlite`, `ctype`, `iconv` activées (activées par défaut avec XAMPP / Laragon / WampServer / la plupart des distributions PHP récentes)
- [Composer](https://getcomposer.org/)
- (Optionnel) [Symfony CLI](https://symfony.com/download) pour un serveur de dev plus pratique

### Étapes

```bash
# 1. Se placer dans le dossier du projet
cd Frederico_437/LA/25-26_L1D

# 2. Installer les dépendances
composer install

# 3. Créer la base de données SQLite et les tables
php bin/console doctrine:database:create
php bin/console doctrine:schema:update --force

# 4. Créer un compte administrateur (email + mot de passe au choix)
php bin/console app:create-admin admin@example.com motdepasse123

# 5. Lancer le serveur
symfony server:start
# --- ou, sans Symfony CLI ---
php -S localhost:8000 -t public
```

Puis ouvrir **http://localhost:8000** dans le navigateur, se connecter avec l'email/mot de passe créés à l'étape 4, et utiliser l'application.

## Structure du projet

```
Frederico_437/LA/25-26_L1D/
├── composer.json          # Dépendances du projet
├── .env                   # Configuration (base de données, secret app)
├── bin/console             # Console Symfony
├── public/index.php        # Point d'entrée web
├── config/
│   ├── bundles.php
│   ├── packages/           # framework, doctrine, security, twig, validator
│   └── routes/             # routage par attributs
├── src/
│   ├── Kernel.php
│   ├── Command/
│   │   └── CreateAdminCommand.php   # commande app:create-admin
│   ├── Controller/
│   │   ├── HomeController.php
│   │   ├── SecurityController.php   # /login /logout
│   │   └── EtudiantController.php   # CRUD + recherche
│   ├── Entity/
│   │   ├── Admin.php                # compte administrateur
│   │   └── Etudiant.php             # nom, prénom, email, date de naissance, filière, téléphone, adresse
│   ├── Form/
│   │   └── EtudiantType.php
│   └── Repository/
│       ├── AdminRepository.php
│       └── EtudiantRepository.php   # méthode search()
└── templates/
    ├── base.html.twig
    ├── security/login.html.twig
    └── etudiant/                    # index, new, edit, show, _form
```

## Résoudre les problèmes courants

- **"could not find driver" ou erreur pdo_sqlite** : active l'extension `pdo_sqlite` dans ton `php.ini` (décommenter `extension=pdo_sqlite`), puis redémarre le serveur.
- **Page blanche / erreur 500** : lance `php bin/console cache:clear` puis relance le serveur. Vérifie aussi les logs dans `var/log/dev.log`.
- **"Class ... not found"** : relance `composer install`, vérifie que `vendor/` a bien été généré.
- Pour repartir de zéro sur la base de données : supprime `var/data.db` puis refais les étapes 3 et 4.

## Pour aller plus loin

Le style visuel utilise Bootstrap via CDN — une connexion internet est donc nécessaire pour que la mise en page s'affiche correctement (sinon l'application reste fonctionnelle mais sans style).
