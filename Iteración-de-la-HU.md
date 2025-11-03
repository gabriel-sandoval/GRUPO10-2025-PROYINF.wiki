## **HU 1 – Estudiante practica con preguntas específicas**
Pruebas realizadas:

GET /api/preguntas/banco/:asignatura devolvió correctamente preguntas con alternativas cuando la asignatura existía.

Para asignaturas inexistentes devolvió lista vacía (200): cumple con usabilidad, aunque se discutió si sería más claro devolver 404.

Evaluación arquitectónica:

Usabilidad: mensajes claros en la mayoría de los casos.

Disponibilidad: el sistema responde siempre, incluso con parámetros inválidos.

Escalabilidad: el filtrado por asignatura permite crecer sin afectar rendimiento.

## **HU 2 – Profesor restringe ensayos a su curso**
Pruebas realizadas:

POST /api/ensayos con curso válido y preguntas válidas: en algunos casos funcionó, en otros devolvió 500 por inconsistencias de datos.

POST /api/ensayos con curso inexistente devolvió 400 : validación correcta.

GET /api/ensayos/disponibles?curso_id=1 devolvió ensayos filtrados por curso → cumple con el criterio de aceptación.

Evaluación arquitectónica:

Usabilidad: mensajes de error claros cuando el curso no existe.

Disponibilidad: falla intermitente (500) muestra necesidad de robustecer validaciones.

Escalabilidad: el filtrado por curso es eficiente y soporta crecimiento.