Welcome to the GIDAPPF wiki!
***
Teniendo un linux con las siguientes dependencias:
* ruby
* docker
* docker-compose
* git
Se clona el proyecto con
***

$ gem install orats

***
Se reinicia, por las dudas. Después se exporta el path de gem y se crea la variable de entorno GEM_HOME

***
$ export PATH="$PATH:$(ruby -e 'print Gem.user_dir')/bin"
$ export GEM_HOME=$HOME/.gem

***
Para crear el proyecto nuevo con orats:

***
$ orats new gidappf

***
Se edita con cualquier editor de texto:
$ atom gidappf/

***
Después de editar la instalación se entra al directorio del proyecto para quemar las imágenes docker:

***
$ cd gidappf/

$ docker-compose up --build

***
Luego en una segunda terminal, se accede al directorio del proyecto y se comprueba el docker compose:
***


$ docker-compose ps

***
Name                  Command            State            Ports          
--------------------------------------------------------------------------------
gidappf_cable_1      puma -p 28080              Up      0.0.0.0:28080->28080/tcp
                     cable/config.ru                                            
gidappf_postgres_1   docker-entrypoint.sh       Up      5432/tcp                
                     postgres                                                   
gidappf_redis_1      docker-entrypoint.sh       Up      6379/tcp                
                     redis ...                                                  
gidappf_sidekiq_1    sidekiq -C                 Up                              
                     config/sidekiq. ...                                        
gidappf_website_1    /bin/sh -c puma -C         Up      0.0.0.0:3000->3000/tcp  
                     config/ ... 

***
$ docker-compose exec --user "$(id -u):$(id -g)" website rails db:reset

$ docker-compose exec --user "$(id -u):$(id -g)" website rails db:migrate

***
Despues de esto si se puede hacer la prueba de acceso web: http://localhost:30000/
