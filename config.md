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