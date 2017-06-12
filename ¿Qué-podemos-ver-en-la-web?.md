## ¿Qué podemos ver en la web?

La web esta dividida en dos partes diferenciadas, una pública y otro privada. La privada además ofrece dos tipos de accesos, como administrador o como profesor. 

Dentro de la parte privada de administración tenemos:
* Gestión datos de Profesores y Alumnos
* Gestión de Castillos Hinchables

En las mismas, si entramos como administrador podremos hacer un CRUD completo alumnos, profesores y Castillos Hinchables. 

La tabla de alumnos posee dos columnas que son FK de las tablas actividad y colegio. De esta forma, en las consultas, para poder accecer a los nombres de la actividades y colegios es necesario unir las tablas. 

La BBDD empleada esta en formato Mysql. 

En la parte pública se muestra información de la empresa y para hacerla mas dinámica he empleado:

* Carrusel en movimiento que esta mostrando imágenes de la empresa continuamente. 
* Carrusel en 3D que se mueve hacia izquierda o derecha según la opción que elijamos (pestaña Castillos Hinchables). 

Al ser web responsive estos dos elementos se pierden por imágenes fijas en el formato de pantalla inferior a 760px.

