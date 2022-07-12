

figma : https://www.figma.com/file/9TL5C4SeE6GNE6yef0cZZx/dashboard_dachats-team-library?node-id=0%3A1

Fonctionne avec Docker (ou sans).

L'emplacement du projet symfony : "project/www/acsassoc".

$ symfony console doctrine:database:create

$ symfony console doctrine:migrations:migrate

$ symfony server:ca:install

$ php bin/console assets:install public

$ symfony serve -d 

Sans docker : 

Page web : http://localhost:8000

Avec docker : 

$ ./install.sh

Page web : http://localhost:8002

PhpMyAdmin : http://localhost:8080/

MailHog(email) : http://localhost:8030/




