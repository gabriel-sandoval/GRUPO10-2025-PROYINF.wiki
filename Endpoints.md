## Endpoint 1:  POST /api/profesores

### Caso 1: Crear un profesor válido

|       Elemento        | Descripción |
|-----------------------|-------------|
| Input | `{"nombre": "Martina Alvarez", "email": "martina@profesor.com", "password": "5678", "asignatura": "Matemáticas"}` |
| Output Esperado       | Estado 201, JSON con datos del profesor creado: id, nombre, email, password, asignatura. |
| Contexto de Ejecución | Email no registrado previamente en la Base de Datos. |

### Caso 2: Crear un profesor sin los campos obligatorios

|       Elemento        | Descripción |
|-----------------------|-------------|
| Input | `{"nombre": "Joaquín Quezada", "asignatura": "Lenguaje"}` |
| Output Esperado       | Estado 400, mensaje "Faltan campos obligatorios". |
| Contexto de Ejecución | Cualquier estado. |

## Endpoint 2:  GET /api/cursos

### Caso 1: Obtener cursos ordenados por nombre y campos esperados

|       Elemento        | Descripción |
|-----------------------|-------------|
| Input | `GET /api/cursos` |
| Output Esperado       | Estado 200, JSON con los cursos ordenados por nombre. |
| Contexto de Ejecución | Hay cursos ingresados en la BD |

### Caso 2: Verificar respuesta cuando el id no existe

|       Elemento        | Descripción |
|-----------------------|-------------|
| Input | `GET /api/cursos/9999` |
| Output Esperado       | Estado 404, JSON con '{error: "Curso no encontrado}'. |
| Contexto de Ejecución | No existe curso con id: 9999 |