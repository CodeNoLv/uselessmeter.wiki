# Generate migration
`php app/console doctrine:migrations:diff --env=local`

# Entity listeners
[Resource](http://docs.doctrine-project.org/en/latest/reference/events.html#entity-listeners)

# Setup
* Open /app/config/parameters.yml
* Update and save:

`parameters:
    database_driver: pdo_mysql
    database_host: 127.0.0.1
    database_port: null
    database_name: gnb_uselessmeter
    database_user: root
    database_password: null`
[Reference](http://symfony.com/doc/current/book/doctrine.html#configuring-the-database)

# Generate database from Entities
* Open CMD in project root
* Execute > `php app/console doctrine:schema:update --force`