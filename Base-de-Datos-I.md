# Diagrama Entidad-Relación (Notación de Chen):

## Para el diagrama Entidad-Relación del proyecto, utilizaremos la notación de Chen y las convenciones vistas en la presentación de los contenidos del aula.

## Entidades y Relaciones:

* Usuario: id_usuario, nombre, correo
* Tarea: id_tarea, título, descripción, fecha_vencimiento, prioridad
* Categoría: id_categoria, nombre_categoria

## Relaciones:

* Usuario-Tarea: Un usuario puede tener múltiples tareas (Relación 1 a N)
* Tarea-Categoría: Una tarea puede pertenecer a una categoría (Relación N a 1)

       +------------+      1       N      +------------+
       |   Usuario  |---------------------|    Tarea   |
       +------------+                     +------------+
       | id_usuario |<---1          N---->|  id_tarea  |
       |   nombre   |                     |   título   |
       |   correo   |                     | descripción|
       +------------+                     |   fecha_   |
                                           | vencimiento|
                                           |  prioridad |
                                           +------------+
                                                   |
                                                   |
                                                   |
                                                   |
                                                   |
                                                   |
                                                   |
                                                   |
                                                   |
                                           N       |
       +------------+                     +------------+
       | Categoría  |<-------------------|    Tarea   |
       +------------+       N             +------------+
       |id_categoria|                     |   id_tarea |
       |   nombre   |                     +------------+
       +------------+                   
