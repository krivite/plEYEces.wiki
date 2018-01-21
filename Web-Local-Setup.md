To set up the web server locally you will need:
* PHP 7+
* MySQL
* Composer
* Git

## Installation
1. Clone the project from GitHub and position yourself in the "<Project Root>/Web" folder.  
2. Run `composer install` to install all 3rd party dependencies.  
3. Run `php bin/console assets:install --symlink` to publish all static files provided by dependencies.  
4. Run `php bin/console server:run` and keep open to serve a server locally. The local URL will be shown in the console.

If you want to use database seeder that sets inital values run `php bin/console doctrine:fixtures:load`

## Login and Registration testing

1. Register on https://mailtrap.io/
2. Open demo inbox on Mailtrap and choose Symfony integration
3. Open config.yml in Web project (Web/app/config.yml)
4. Copy configuration from Mailtrap to config.yml instead of swiftmailer

## Adding admin user for testing

1. Open terminal
2. Create user with: php bin/console fos:user:create test test@test.com test
3. Promote user with: php bin/console fos:user:promote test ROLE_ADMIN
4. Admin username: test, admin password: test