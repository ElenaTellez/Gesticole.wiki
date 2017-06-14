### Despliegue de Aplicaciones Web

Para esta parte del proyecto, he utilizado Hostinguer junto con Filezilla. La web ha quedado alojada en el siguiente dominio:

http://gesticole.hol.es

Cumpliendo con el requerimiento de dar acceso restringido a una parte del proyecto en la siguiente url:

http://gesticole.hol.es/DOCUMENTACION/

se solicita clave y contraseña:
 
usuario:profesor

password: profesor

En cuanto al servidor Debian, éste cuenta con los servicios de Bind, Apache,
MySql, ProFTP y PhpMyAdmin. Allí se ha montado una zona (.mets), y dos servidores 
apache (documentaciongesticole.mets y gesticole.mets). Mediante el dominio
documentaciongesticole.mets se accede a un index de directorios donde está la
copia de seguridad de la aplicación y de la base de datos. El dominio gesticole.mets
recoge la aplicación final.
 

