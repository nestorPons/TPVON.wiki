Base de datos para la aplicación tpvOn.

Utilizamos MYSQL 8.0 y PhpMyAdmin 4.9.0.1 parra el manejo de las tablas.
Se ha creado un servidor local dentro de un contenedor docker, que posibilita la opción de desplegar nuestro backend de forma fácil y rápida independientemente del entorno donde se ejecute la aplicación. 
Para la utilización de la aplicación no es necesario acceder a la base de datos de forma manual ya que todos los procesos son internos y no es necesaria su manipulación ni creación manual. Su configuración se realiza en el inicio de la aplicación aunque si se desea modificar posteriormente algún parámetro de la bd si que hay que editar el archivo:
```
 apptpv/config/conn.ini
```
Este se crea al iniciar la aplicación por primera vez. 

Hemos aplicado todos los pasos académicos para desarrollar la base de datos.

## Diseño Conceptual
* [Diagrama entidad relación.](https://cacoo.com/diagrams/ELUweNbx78BIScco/EDB4C)
## Diseño Lógico
* [Relaciones.](https://github.com/nestorPons/tpv/blob/master/doc/db/relaciones.png)
* [Diccionario de datos.](https://github.com/nestorPons/tpv/blob/master/doc/db/tablas.pdf)
* [Diseño.](https://github.com/nestorPons/tpv/blob/master/doc/db/app_tpv.pdf)
## Diseño físico
* [Arhivo sql.](https://github.com/nestorPons/tpv/blob/master/apptpv/db/app_tpv.sql)
