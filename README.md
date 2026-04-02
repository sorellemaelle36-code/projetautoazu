# AutoAzu — Application Web de Gestion d'Assurance Automobile
Développée par OrelexTech | PHP/MySQL/Bootstrap 5

## Installation en 4 étapes

### 1. Copier les fichiers
Copiez le dossier `autoazu/` dans :
- **WAMP** : `C:/wamp64/www/autoazu/`
- **XAMPP** : `C:/xampp/htdocs/autoazu/`

### 2. Créer la base de données
- Ouvrez **phpMyAdmin** : http://localhost/phpmyadmin
- Cliquez sur **Importer**
- Sélectionnez le fichier `install.sql`
- Cliquez sur **Exécuter**

### 3. Configurer la connexion
Ouvrez `config/database.php` et modifiez si nécessaire :
```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'autoazu');
define('DB_USER', 'root');
define('DB_PASS', '');          // votre mot de passe MySQL
define('BASE_URL', 'http://localhost/autoazu');
```

### 4. Lancer l'application
Ouvrez : http://localhost/autoazu

## Comptes de connexion (test)
| Email | Mot de passe | Rôle |
|-------|-------------|------|
| admin@autoazu.cm | Admin123! | Administrateur |
| agent@autoazu.cm | Agent123! | Agent |

## Structure du projet
```
autoazu/
├── config/         → Configuration BDD
├── includes/       → Header, footer, fonctions
├── assets/         → CSS, JS
├── dashboard/      → Tableau de bord
├── modules/
│   ├── clients/    → CRUD clients
│   ├── contrats/   → CRUD contrats
│   ├── sinistres/  → CRUD sinistres
│   ├── paiements/  → CRUD paiements
│   ├── vehicules/  → CRUD véhicules
│   └── utilisateurs/ → Gestion comptes
├── login.php
├── logout.php
├── index.php
└── install.sql
```

## Technologies
- PHP 8+ (PDO, sessions, password_hash)
- MySQL 8 avec clés étrangères InnoDB
- Bootstrap 5.3 + Bootstrap Icons
- HTML5 / CSS3 / JavaScript vanilla
