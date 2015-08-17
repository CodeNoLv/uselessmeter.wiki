# Windows wkhtmltopdf config
* Config yml

`` knp_snappy:
  pdf:
    enabled:    true
    binary:     "\"C:\\Program Files\\wkhtmltopdf\\bin\\wkhtmltopdf.exe\""
    options:    []``
# Swiftmailer with gmail
``swiftmailer:
    transport: gmail
    username: bariss.ivars@gmail.com
    password: xxx
    delivery_address: ivars.bariss@mintos.lv``

# Parameters
``# This file is auto-generated during the composer install
parameters:
    mailer_transport: smtp
    mailer_host: localhost
    mailer_user: null
    mailer_password: null
    secret: ThisIsntSecretChooseAnotherSecretPls
    local_database_driver: pdo_mysql
    local_database_host: 89.111.34.49
    local_database_port: 3306
    local_database_name: mintos_dev
    local_database_user: mintos_dev_adm
    local_database_password: Nl6yapOGJMrOgfI6i8VT
    test_database_driver: pdo_mysql
    test_database_host: 127.0.0.1
    test_database_port: 3306
    test_database_name: mintos_test
    test_database_user: root
    test_database_password: null
    mailer_port: 587
    local_swiftmailer_transport: gmail
    local_swiftmailer_username: bariss.ivars@gmail.com
    local_swiftmailer_password: Project22
    local_swiftmailer_delivery_address: ivars.bariss@mintos.com
    aequasi_cache_default_type: file_system`