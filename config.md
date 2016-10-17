paramters.yml
=============
```yml
# This file is auto-generated during the composer install
parameters:
    ldap_host: <ldap server>
    ldap_port: <ldap port>
    ldap_bind_rdn: <ldap dn for admin user>
    ldap_bind_pw: <ldap password for admin user>
    ldap_base_dn: <ldap base dn>
    ldap_ssl: <true|false>
    domain: <domain> # will be used for the mail address and other services

    #@see symfony doc
    mailer_transport: smtp
    mailer_host: 127.0.0.1
    mailer_user: null
    mailer_password: null
    locale: en
    secret: <change to a random string, for csrf and other static random>

    #@see symfony doc
    database_driver: pdo_sqlite
    database_path: '%kernel.root_dir%/db.sqlite'
    database_host: null
    database_port: null
    database_name: null
    database_user: null
    database_password: null
    trusted_proxies: <null|array> #used this if you have a load balancing in front of this script
```

cloud_service.yml
===================

```yml
cloud_ldap:
  main:
    object_class: <main user object>
    object_forms:
      - <form for user object>
      - <will be show in the profile>
  services:
    <service name>:
      enable: <true|false>
      default: <true|false> #default status of the service, enabled/disabled
      object_class: <service object>
      object_forms:
        - <form for service object>
        - <will be show in services>
```
example: [https://github.com/LenticularCloud/Cloud-Ldap-Admin/blob/master/app/config/cloud_services.yml](https://github.com/LenticularCloud/Cloud-Ldap-Admin/blob/master/app/config/cloud_services.yml)