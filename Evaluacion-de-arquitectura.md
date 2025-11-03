Se identificaron 3 concerns importantes del cliente que impactan atributos de calidad y decisiones de arquitectura de nuestra solución:
## 1. Usabilidad para los estudiantes y profesores

Los usuarios deben interactuar facialmente con la plataforma.
Deben poder rendir ensayos, revisar resultados, crear ensayos, etc. Sin necesitar de conocimiento técnicos.

### Impacto
* Arquitectura orientada a experiencia del usuario (énfasis frontend).
* Validación y feedback visual inmediato para no tener confusiones.

### Diseño actual
La arquitectura separa el frontend y backend, permitiendo una interfaz dinámica que responde rápidamente a las acciones del usuario. Además de formularios y flujos con mensajes de error y confirmación.

### Trade-offs y riesgos
* Mas complejidad en el frontend, por lo que se requiere mas mantenimiento.
* Aumento del tiempo de desarrollo.
* El priorizar usabilidad puede dejar de lado rendimiento del backend.

## 2. Disponibilidad del sistema durante ensayos

Durante la realización de ensayos el sistema debe estar operativo en todo momento, indiferentemente de la cantidad de usuarios conectados. Una caída del sistema puede afectar los resultados, perder respuestas o interrumpir el proceso de la realización del ensayo, perdiendo confianza en el software.

### Impactos
* Arquitectura robusta y tolerante a fallos.
* Guardado automático de las respuesta para prevenir perdida ante fallos.
* Base de datos replicada y respaldos automáticos.

### Diseño actual
El backend está estructurado de forma modular mediante rutas separadas que agrupan las distintas funcionalidades del sistema, todas ejecutadas dentro de un único servicio Node.js desplegado con Docker Compose. Esta configuración facilita el mantenimiento, pero implica que una caída del contenedor afectaría a todo el sistema. El backend cuenta con un endpoint que guarda el resultado completo de cada ensayo, registrando las respuestas y el puntaje al finalizar la rendición; sin embargo, no dispone de un mecanismo de guardado automático o periódico, lo que podría generar pérdida de progreso en caso de interrupciones. Además, la base de datos SQL centraliza la información sin contar con replicación ni respaldos automatizados, lo que representa un punto de mejora en la disponibilidad y tolerancia a fallos.

### Trade-offs y riesgos
* Aumento de complejidad operativa al mantener replicas y sincronizar datos en la base de datos.
* Priorizar disponibilidad sobre simplicidad, pudiendo producir un aumento en el tiempo de despliegue y de pruebas.

## 3. Escalabilidad de resultados
Se debe poder procesar y mostrar los resultados de los ensayos de manera rápida y confiable.
Si el sistema no escala, puede aumentar el tiempo en la generación de estadísticas o entregar información incompleta a profesores.

### Impacto
* Implementación de consultas optimizadas.
* Proceso asincrónico de calculo de puntajes.
* Diseño escalable.
* Modulo dedicado a procesamiento de resultados.

### Diseño actual
Actualmente, el sistema almacena los resultados mediante una única ruta en el backend (POST /resultados), que guarda en la base de datos SQL el puntaje calculado en el frontend junto con las respuestas y la fecha. Todo el proceso de cálculo de puntajes y generación de estadísticas, como promedio o mejor resultado, se realiza del lado del cliente, a partir de los datos locales, sin consultas optimizadas ni procesos en el servidor. Este enfoque simplifica la implementación, pero limita la escalabilidad al depender del procesamiento en el navegador y carecer de un módulo dedicado o mecanismos de análisis eficientes en el backend.

### Trade-offs y riesgos
* Complejidad de integración entre servicios.
* Posible retardo entre fin del ensayo y disponibilidad de los resultados.