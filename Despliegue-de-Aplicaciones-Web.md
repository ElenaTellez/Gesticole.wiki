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
apache (documentaciongoteam.mets y goteam.mets). Mediante el dominio
documentaciongoteam.mets se accede a un index de directorios donde está la
copia de seguridad de la aplicación, de la base de datos y un archivo que
explica los pasos a seguir para la instalación de la misma. El dominio goteam.mets
recoge la aplicación final.
 

