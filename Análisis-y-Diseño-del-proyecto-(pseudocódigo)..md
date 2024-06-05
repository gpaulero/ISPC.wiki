## Análisis y Diseño del Proyecto
## El Gestor de Tareas Personales es una aplicación diseñada para ayudar a los usuarios a organizar y gestionar sus tareas diarias de manera eficiente. Los usuarios podrán crear, editar y eliminar tareas, así como asignarles prioridades y fechas de vencimiento. La aplicación también permitirá la categorización de tareas y ofrecerá recordatorios para garantizar que los usuarios no olviden sus compromisos.


Pseudocódigo del Menú Principal:


// Menú principal de la aplicación
FUNCION MenuPrincipal()
    MIENTRAS VERDADERO
        IMPRIMIR "=== Gestor de Tareas Personales ==="
        IMPRIMIR "1. Crear Tarea"
        IMPRIMIR "2. Editar Tarea"
        IMPRIMIR "3. Eliminar Tarea"
        IMPRIMIR "4. Ver Tareas por Prioridad"
        IMPRIMIR "5. Ver Tareas por Categoría"
        IMPRIMIR "6. Salir"
        IMPRIMIR "Seleccione una opción: "
        LEER opcion

        SI opcion == 1 ENTONCES
            Llamar Funcion CrearTareaMenu()
        SI NO opcion == 2 ENTONCES
            Llamar Funcion EditarTareaMenu()
        SI NO opcion == 3 ENTONCES
            Llamar Funcion EliminarTareaMenu()
        SI NO opcion == 4 ENTONCES
            Llamar Funcion VerTareasPorPrioridad()
        SI NO opcion == 5 ENTONCES
            Llamar Funcion VerTareasPorCategoria()
        SI NO opcion == 6 ENTONCES
            SALIR
        SI NO
            IMPRIMIR "Opción inválida. Por favor, intente de nuevo."
        FIN SI
    FIN MIENTRAS
FIN FUNCION

// Función para crear una tarea desde el menú
FUNCION CrearTareaMenu()
    IMPRIMIR "Ingrese el título de la tarea: "
    LEER titulo
    IMPRIMIR "Ingrese la descripción de la tarea: "
    LEER descripcion
    IMPRIMIR "Ingrese la prioridad de la tarea (baja, media, alta): "
    LEER prioridad
    IMPRIMIR "Ingrese la fecha de vencimiento (AAAA-MM-DD): "
    LEER fechaVencimiento
    IMPRIMIR "Ingrese la categoría de la tarea: "
    LEER categoria

    Llamar Funcion CrearTarea(titulo, descripcion, prioridad, fechaVencimiento, categoria)
    IMPRIMIR "Tarea creada con éxito."
FIN FUNCION

// Función para editar una tarea desde el menú
FUNCION EditarTareaMenu()
    IMPRIMIR "Ingrese el ID de la tarea a editar: "
    LEER id
    IMPRIMIR "Ingrese el nuevo título de la tarea: "
    LEER nuevoTitulo
    IMPRIMIR "Ingrese la nueva descripción de la tarea: "
    LEER nuevaDescripcion
    IMPRIMIR "Ingrese la nueva prioridad de la tarea (baja, media, alta): "
    LEER nuevaPrioridad
    IMPRIMIR "Ingrese la nueva fecha de vencimiento (AAAA-MM-DD): "
    LEER nuevaFechaVencimiento
    IMPRIMIR "Ingrese la nueva categoría de la tarea: "
    LEER nuevaCategoria

    Llamar Funcion EditarTarea(id, nuevoTitulo, nuevaDescripcion, nuevaPrioridad, nuevaFechaVencimiento, nuevaCategoria)
    IMPRIMIR "Tarea editada con éxito."
FIN FUNCION

// Función para eliminar una tarea desde el menú
FUNCION EliminarTareaMenu()
    IMPRIMIR "Ingrese el ID de la tarea a eliminar: "
    LEER id

    Llamar Funcion EliminarTarea(id)
    IMPRIMIR "Tarea eliminada con éxito."
FIN FUNCION

// Función para ver tareas por prioridad
FUNCION VerTareasPorPrioridad()
    IMPRIMIR "Ingrese la prioridad de las tareas a ver (baja, media, alta): "
    LEER prioridad
    IMPRIMIR "=== Tareas con prioridad " + prioridad + " ==="

    PARA CADA tarea EN listaDeTareas
        SI tarea.prioridad == prioridad ENTONCES
            IMPRIMIR "ID: " + tarea.id + ", Título: " + tarea.titulo + ", Fecha de vencimiento: " + tarea.fechaVencimiento + ", Categoría: " + tarea.categoria
        FIN SI
    FIN PARA
FIN FUNCION

// Función para ver tareas por categoría
FUNCION VerTareasPorCategoria()
    IMPRIMIR "Ingrese la categoría de las tareas a ver: "
    LEER categoria
    IMPRIMIR "=== Tareas en la categoría " + categoria + " ==="

    PARA CADA tarea EN listaDeTareas
        SI tarea.categoria == categoria ENTONCES
            IMPRIMIR "ID: " + tarea.id + ", Título: " + tarea.titulo + ", Fecha de vencimiento: " + tarea.fechaVencimiento + ", Prioridad: " + tarea.prioridad
        FIN SI
    FIN PARA
FIN FUNCION
