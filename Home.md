Welcome to the GIDAPPF wiki!
***
Teniendo un linux con las siguientes dependencias:
* docker
* docker-compose
* git
***
Se clona el proyecto con
***
$ git clone https://github.com/unajpps2018asc/GIDAPPF.git
***
Siendo un usuario perteneciente al grupo docker, se inicia el proceso docker con:
***
$ sudo systemctl start docker
***
Luego se entra al directorio de la composición docker del proyecto
***
$ cd GIDAPPF/gidappf
***
GENERAR UN ARCHIVO .env en ésta carpeta. Debe ser compatiblle con Rails 5, postgres, redis, cable y sideqick.
Luego arrancar el proyecto con:
***
``` [bash]
  $ docker-compose up --build -d && docker-compose exec --user "$(id -u):$(id -g)" website rails db:setup && docker-compose exec --user "$(id -u):$(id -g)" website rake documents_collector:schedule_init && docker-compose exec website cp /usr/share/zoneinfo/America/Argentina/Buenos_Aires /etc/localtime && sudo rm -r storage/!
```
***
Luego en una segunda terminal, se reinicia la base de datos:
***
$ docker-compose exec --user "$(id -u):$(id -g)" website rails db:setup
***
Despues de esto si se puede hacer la prueba de acceso web, en la web configurada en .env
