## Modificaciones Codigo

En base al concern 1 ( Unificación y Usabilidad del Login) se realizaron los siguientes cambios:

* Se modificó el login para darle mayor sencillez y usabilidad, unificando el login para profesor y alumnos.
* Se modificó los archivos `app.js` y `login.js`.

Como resultado de esto, la plataforma ahora tiene un único punto de acceso más claro para todos los usuarios.


Por otro lado para el concern 2 (Persistencia y Reanudación de Ensayos) hicimos los siguientes cambios

* Se implementó un sistema de **auto-guardado (autosave)** en el frontend que envía el progreso al servidor cada 15 segundos.
* Se crearon nuevas rutas en el backend (`PUT` y `GET /api/resultados/parcial`) para guardar y recuperar dicho progreso parcial.
* Se ajustó la lógica de "iniciar ensayo" para que verifique si existe un progreso guardado antes de empezar de cero.
* Se limpian los datos parciales automáticamente solo cuando el alumno finaliza y entrega el ensayo correctamente.

Los cuales provocaron que el sistema ahora garantiza la **persistencia total de las respuestas**. Los alumnos pueden reanudar un ensayo interrumpido (por cierre de navegador o desconexión) exactamente donde lo dejaron, sin perder datos ni tiempo.


Para finalizar tenemos el concern 3 (Escalabilidad de resultados) donde logramos que el sistema procese y entregue resultados de manera eficiente, soportando gran cantidad de usuarios y datos sin afectar la velocidad:

* **Se trasladó toda la lógica** de cálculo de estadísticas y procesamiento de resultados del frontend al backend.
* Se creó un módulo y endpoints dedicados en el servidor (ej. `/api/resultados/estadisticas`) para que calcule las métricas de forma centralizada.
* Se optimizó la base de datos para manejar estas consultas masivas de forma eficiente.
* El frontend ahora solo pide y muestra los resultados ya calculados por el servidor, en lugar de calcularlos.
-----
## Modificaciones HU

para ambas HU se actualizaron las 7 y 8 a la version B donde se agrega criterios de aceptación ya que los casos de prueba cumplieron con exito