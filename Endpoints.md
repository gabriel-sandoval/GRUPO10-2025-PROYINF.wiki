## Endpoint 1:  POST /api/profesores

### Caso 1: Crear un profesor válido

|       Elemento        | Descripción |
|-----------------------|-------------|
| Input | '{"nombre": "Martina Alvarez", "email": "martina@profesor.com", "clave": "5678", "asignatura": "Matemáticas"}' |
| Output Esperado       | Estado 201, JSON con datos del profesor creado: id, nombre, email, clave, asignatura. |
| Contexto de Ejecución | Email no registrado previamente en la Base de Datos |