Durante este proyecto, desarrollamos una plataforma web que le permite a los docentes crear y gestionar ensayos, y a los estudiantes realizarlos y revisar sus resultados.

## Funcionalidades
### 1) Infraestructura base
Nuestro sistema implementado cuenta con una interfaz de bienvenida, que solicita identificar su rol como profesor o alumno. Una vez indicado, se puede ingresar a la plataforma a través de un login, especificando su nombre de usuario y contraseña.

### 2) Gestión de ensayos
El docente que ingresa a la plataforma, cuenta con las herramientas necesarias para generar preguntas de manera independiente a la creación de ensayos. Con nuestra implementación, puede crear un ensayo para las diversas asignaturas existentes en el sistema, seleccionando las preguntas que desea incluir y el tiempo máximo para rendirlo. Las preguntas mencionadas deben ser creadas antes de generar los ensayos, y solicitan especificar la asignatura correspondiente, las alternativas dispuestas y su nivel de dificultad.

### 3) Realización de ensayos
El alumno que ingresa a la plataforma, puede visualizar todos los ensayos dispuestos por los docentes. Durante su realización, cuentan con navegación libre entre las preguntas, es decir, sin necesidad de seguir el orden dado o haber contestado preguntas previas. Además, cuentan con un sistema visual de colores que indica en azul la pregunta actual, en verde las preguntas que ya hayan sido contestadas y en gris/blanco las preguntas pendientes.

### 4) Análisis y Reportes
Ambos usuarios de la plataforma, profesor o alumno, pueden acceder a una pestaña de visualización de resultados.

En el caso de los docentes, tienen acceso a todos los ensayos que hayan sido completados por al menos un estudiante, junto a la cantidad de intentos totales realizados y el puntaje promedio obtenido. Además, cuando seleccionan un ensayo en específico, se muestra el mejor puntaje, el peor puntaje y el tiempo promedio dedicado a la realización del ensayo.

En el caso del estudiantado, tienen acceso a todos los ensayos que hayan completado al menos una vez. Por cada ensayo pueden ver sus resultados en cada intento realizado, y en cada intento pueden acceder a las respuestas seleccionadas, la respuesta correcta y el tiempo que se demoraron en completarlo.

## Matriz de trazabilidad
Estas funcionalidades implementadas se relacionan con las historias de usuario desarrolladas según se detalla en la siguiente matriz de trazabilidad.

| | HU001: Agregar Preguntas | HU002: Ver Resultados | HU003: Analizar Resultados | HU004: Panel de Preguntas con color | HU005: Ensayos Cronometrados | HU006: Acceso del Profesor |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Infraestructura base** | | | | | | X |
| **Gestión de ensayos** | X | | | | X | |
| **Realización de ensayos** | | | | X | | |
| **Análisis y reportes** | | X | X | | | |

## ¿Fue un éxito el proyecto?
Como equipo logramos desarrollar una plataforma amigable y completamente accesible desde distintos navegadores web, cumpliendo con uno de los objetivos principales establecidos al inicio del proyecto.

Nuestra solución representa un avance significativo en el acceso del estudiantado a ensayos PAES, especialmente considerando que contarán con los dispositivos tecnológicos que el cliente proporcionará. La plataforma implementada facilita el seguimiento continuo y detallado de los docentes, en relación al progreso académico de sus alumnos. Además, incorporamos herramientas que simplifican y agilizan la creación de exámenes personalizados, otorgándoles la flexibilidad de generar evaluaciones que se adapten a las necesidades de sus estudiantes.

Como resultado de estas implementaciones, técnicamente hemos logrado optimizar significativamente el manejo de pruebas por parte del cuerpo docente, y a medida que los estudiantes utilicen la plataforma, se verán mejor preparados para rendir las evaluaciones oficiales de alta exigencia. Este proyecto fue un éxito, ya que la combinación de estas mejoras representa un avance sustancial tanto en la eficiencia educativa como en la calidad de la preparación académica ofrecida a los estudiantes.