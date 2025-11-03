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
El sistema cuenta con un endpoint para registrar el resultado completo de un ensayo (POST /resultados), el cual almacena en la base de datos las respuestas enviadas por el alumno junto con el puntaje y la fecha. Actualmente este guardado se realiza cuando el alumno termina o envía el ensayo, por lo que no existe un mecanismo de guardado automático periódico durante la ejecución del ensayo. En consecuencia, ante una caída del cliente o del servidor durante la rendición, podría perderse el progreso no enviado. Esta situación representa una brecha respecto al objetivo de disponibilidad y continuidad durante los ensayos.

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
Se consta de una base de datos optimizada para consultas de gran volumen. Además de servicio de resultados y calculo de puntaje se realizan de manera independiente. (REVISAR BIEN QUE SEA ASI)

### Trade-offs y riesgos
* Complejidad de integración entre servicios.
* Posible retardo entre fin del ensayo y disponibilidad de los resultados.