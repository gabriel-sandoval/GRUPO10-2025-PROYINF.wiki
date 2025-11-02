Se identificaron 3 concerns importantes del cliente que impactan atributos de calidad y desiciones de arquitectura de nuestra solucion:
1. ## Usabilidad para los estudiantes y profesores

Los usuarios deben interactuar facialmente con la plataforma.
Deben poder rendir ensayos, revisar resultados, crear ensayos, etc. Sin necesitar de conocimiento técnicos.

### Impacto
* Arquitectura orientada a experiencia del usuario (énfasis frontend).
* Validación y feedback visual inmediato para no tener confusiones.

### Diseño actual
La arquitectura separa el frontend y backend, permitiendo una interfaz dinamica que responde rapidamente a las acciones del usuario. Ademas de formularios y flujos con mensajes de error y confirmacion.

### Trade-offs y riesgos
* Mas complejidad en el frontend, por lo que se requiere mas mantenimiento.
* Aumento del tiempo de desarrollo.
* El priorizar usabilidad puede dejar de lado rendimiento del backend.