En esta sección se ve el proceso para la realización del primer hito junto a sus dificultades.
## Proceso
### Objetivos y criterios de éxito
Tras la presentación del cliente, se realizo un análisis centrado en las necesidades reales de los usuarios, en este caso estudiantes que se preparan para la PAES y docentes. De lo cual identificamos que no todos los estudiantes cuentan con acceso a ensayos PAES actualizados, variados y de calidad. A la vez, para los docentes suele ser un desafío la creación de ensayos y el seguimiento del progreso de sus alumnos.

En base a esta problemática, se definió los objetivos del proyecto, enfocados en facilitar y mejorar el acceso a material para la preparación de la PAES, así como optimizar el trabajo docente en torno a estas evaluaciones.

Para determinar si el proyecto cumple con lo propuesto, se establecieron criterios de éxito claros y medibles. Estos consideran tanto el uso de la plataforma por parte del estudiantado como su nivel de satisfacción, además de una comparación del tiempo que los docentes dedican a la creación de ensayos antes y después de usar la herramienta. Estos indicadores nos permitirá evaluar el verdadero impacto de la plataforma en el contexto educativo.

### Actores relevantes y diagrama de contexto
Analizamos quiénes interactuarán con el programa y cómo lo harán. El programa está principalmente diseñado para estudiantes y docentes, por lo que estos son los actores principales que hemos identificado. Los estudiantes interactuarán con el sistema realizando ensayos, y el programa les devolverá los resultados obtenidos. Por su parte, los docentes podrán gestionar las preguntas y los ensayos, mientras que el programa les proporcionará los resultados de sus estudiantes.

El cliente mencionó las herramientas que se integrarán en el sistema. Una de ellas es Google Workspace, que se utilizará para la autenticación de usuarios, permitiendo el inicio de sesión a través de sus cuentas de Google. Además, se integrará Google Cloud, que se encargará de la gestión y análisis de datos relacionados con el rendimiento de los estudiantes. El programa extraerá estos datos para su posterior procesamiento y análisis. Finalmente, se incluirá un visualizador de reportes, que recibirá las estadísticas generadas por el programa y las presentará de manera clara y comprensible para los usuarios.

### Modelo de dominio
Dejamos de lado los elementos de software para enfocarnos en la creación de clases basadas en elementos del "mundo real". Dentro de los roles identificados se encuentran los estudiantes, el docente y el visualizador de reportes. En cuanto a objetos tangibles, observamos que tanto estudiantes como docentes utilizan un dispositivo electrónico para la realización o gestión de ensayos, por lo que concluimos que el ensayo también puede considerarse un objeto dentro de este contexto. Finalmente, como organización, se identifica el colegio al que pertenecen los roles antes mencionados.

En cuanto a sus asociaciones un colegio tiene uno o muchos de los roles ya mencionados. Cada alumnos y profesores tienen un dispositivo electrónico desde el cual acceden a muchos ensayos. Finalmente el visualizador revisa los ensayos.

## Dificultades
### Mala inicialización de repositorio
Al momento de crear el repositorio, seleccionamos ciertas opciones de configuración que, sin darnos cuenta, impedían la habilitación de la wiki, una funcionalidad fundamental para el desarrollo del hito. Debido a esto, fue necesario investigar entre las configuraciones del repositorio para identificar cuál era la opción que bloqueaba el uso de la wiki y corregirla a tiempo.

### Asignación del tag
A través de la web de GitHub no se nos ofrecía la opción para asignar la etiqueta correspondiente al hito, por lo que investigamos cómo hacerlo y descubrimos que es posible realizar esta acción desde la terminal de Ubuntu, utilizando una serie de comandos relacionados con la conexión al repositorio, permisos especiales, asignación de la etiqueta (tag), entre otros. 