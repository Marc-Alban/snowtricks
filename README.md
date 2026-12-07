# SnowTricks

Site communautaire dédié au snowboard : les utilisateurs peuvent consulter les figures (tricks), en créer, les modifier, les supprimer, publier des photos et vidéos, et échanger en commentaires.

Projet 6 de la formation « Développeur d'application PHP/Symfony » d'OpenClassrooms.

## 🛠 Technologies utilisées

* **Framework :** Symfony 5.2
* **Front :** Webpack Encore, Bootstrap 4, jQuery
* **Base de données :** MySQL (Doctrine)
* **PHP :** >= 7.4

## ⚙️ Installation

Prérequis : PHP >= 7.4, Composer, Node.js/npm et MySQL.

```bash
git clone https://github.com/Marc-Alban/snowtricks.git
cd snowtricks
composer install
cp .env.example .env
```

Dans `.env`, renseignez `DATABASE_URL` avec vos accès MySQL, puis créez la base et le schéma :

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

Chargez les données de démonstration :

```bash
php bin/console doctrine:fixtures:load
```

Compilez les assets front :

```bash
npm install
npm run build
```

## ▶️ Lancement

```bash
symfony serve -d
```

ou, sans le client Symfony :

```bash
php -S localhost:8000 -t public/
```

Le site est disponible sur `http://localhost:8000`.

## 👤 Compte de démonstration

Les fixtures créent un compte administrateur : **toto@live.fr** (mot de passe hashé défini dans `src/DataFixtures/ORM/UserFixtures.php`).

## ✅ Qualité

* Analyse statique : `vendor/bin/phpstan analyse`
* Style de code : `.php_cs.dist` (php-cs-fixer)
