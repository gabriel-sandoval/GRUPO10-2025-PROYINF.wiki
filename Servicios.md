# SERVICIOS DE LA API
Sistema de Gestión Académica

## Integración con APIs Empresariales

### Sistema Actual

Hemos desarrollado un sistema académico local en Express.js con las siguientes funcionalidades:
- Gestión de profesores, cursos y alumnos.
- Sistema de login básico.
- Creación de preguntas de alternativa múltiple.
- Ensayos con temporizador.
- Base de datos local.

### Integración de las APIs Solicitadas

### Google Cloud
Nos permitiría migrar el sistema local a la nube para soportar miles de usuarios simultáneos, sin limitaciones de infraestructura.
- Cambiar mi base de datos local por **Cloud SQL**.
- Usar **Cloud Storage** para archivos de cursos.
- Implementar **OAuth 2.0** para login más seguro.

### Google Workspace
Nos permitiría integrar herramientas familiares de Google, para que los usuarios trabajen en un entorno conocido.
- **Gmail API**: Enviar notificaciones automáticas cuando se crean ensayos o vencen plazos
- **Google Calendar API**: Crear eventos automáticos para fechas de ensayos
- **Google Drive API**: Permitir que profesores compartan materiales y alumnos entreguen tareas

### ChromeOS Management
Nos permitiría controlar dispositivos durante evaluaciones, bloqueando aplicaciones y/o sitios no autorizados para evitar trampas.
- Cuando un alumno inicia un ensayo, bloquear sitios web no académicos
- Prevenir capturas de pantalla durante exámenes
- Detectar si el estudiante cambia de ventana

### Cisco Meraki
Nos permitiría gestionar el acceso a internet durante ensayos, creando un entorno de evaluación totalmente controlado.
- Bloquear redes sociales y sitios de mensajería durante exámenes
- Limitar ancho de banda solo a recursos educativos
- Generar reportes de uso de red

## Resultado Final
Nuestro sistema se convertiría en una plataforma educativa empresarial, que:
- Escala automáticamente según la demanda.
- Ofrece evaluaciones completamente seguras.
- Se integra con herramientas que profesores y alumnos ya conocen.
- Controla tanto dispositivos como acceso a internet durante exámenes.

Con ests APIs empresariales, buscaríamos potenciar la funcionalidad ya desarrollada, para crear algo mucho más robusto y profesional.


***

Este documento describe los servicios disponibles en la API desarrollada con Express.js. Cada servicio se detalla con su método HTTP, ruta, datos de entrada y respuesta esperada. Además, se indica el contexto o escenario de uso dentro del prototipo.

## 1. PROFESORES


### 1.1 Crear Profesor
- Método: POST
- Ruta: /profesores
- Descripción: Registra un nuevo profesor en el sistema.
- Cuerpo esperado:
  {
    "nombre": "Juan Pérez",
    "email": "juan@ejemplo.com",
    "password": "1234"
  }
- Respuesta esperada:
  {
    "id": 1,
    "nombre": "Juan Pérez",
    "email": "juan@ejemplo.com"
  }
- Escenario de uso: El administrador ingresa un nuevo profesor desde la interfaz del sistema.

### 1.2 Listar Profesores
- Método: GET
- Ruta: /profesores
- Descripción: Obtiene la lista de todos los profesores registrados.
- Respuesta esperada:
  [
    {
      "id": 1,
      "nombre": "Juan Pérez",
      "email": "juan@ejemplo.com"
    },
    ...
  ]
- Escenario de uso: Carga dinámica para seleccionar un profesor al crear cursos.

## 2. CURSOS

### 2.1 Crear Curso
- Método: POST
- Ruta: /cursos
- Descripción: Registra un nuevo curso y lo asocia a un profesor.
- Cuerpo esperado:
  {
    "nombre": "Matemáticas",
    "profesor_id": 1
  }
- Respuesta esperada:
  {
    "id": 1,
    "nombre": "Matemáticas",
    "profesor_id": 1
  }
- Escenario de uso: Un administrador crea cursos desde el panel de gestión.

### 2.2 Listar Cursos
- Método: GET
- Ruta: /cursos
- Descripción: Lista todos los cursos con el nombre del profesor asignado.
- Respuesta esperada:
  [
    {
      "id": 1,
      "nombre": "Matemáticas",
      "profesor": "Juan Pérez"
    },
    ...
  ]
- Escenario de uso: Muestra el listado de cursos en la vista de administración o alumno.

## 3. ALUMNOS

### 3.1 Matricular Alumno
- Método: POST
- Ruta: /alumnos
- Descripción: Registra un nuevo alumno y lo asocia a un curso.
- Cuerpo esperado:
  {
    "nombre": "Ana Gómez",
    "email": "ana@ejemplo.com",
    "password": "1234",
    "curso_id": 1
  }
- Respuesta esperada:
  {
    "id": 1,
    "nombre": "Ana Gómez",
    "email": "ana@ejemplo.com",
    "curso_id": 1
  }
- Escenario de uso: Registro de alumnos durante el proceso de matrícula.

### 3.2 Listar Alumnos
- Método: GET
- Ruta: /alumnos
- Descripción: Obtiene una lista de todos los alumnos junto con el nombre del curso en el que están matriculados.
- Respuesta esperada:
  [
    {
      "id": 1,
      "nombre": "Ana Gómez",
      "email": "ana@ejemplo.com",
      "curso": "Matemáticas"
    },
    ...
  ]
- Escenario de uso: Visualización general para control académico.

## 4. AUTENTICACIÓN

### 4.1 Iniciar Sesión
- Método: POST
- Ruta: /api/login
- Descripción: Permite iniciar sesión a un profesor o alumno según credenciales.
- Cuerpo esperado:
  {
    "email": "ana@ejemplo.com",
    "password": "1234"
  }
- Respuesta esperada si es profesor:
  {
    "role": "profesor",
    "user": {
      "id": 1,
      "nombre": "Juan Pérez",
      "email": "juan@ejemplo.com"
    }
  }
- Respuesta esperada si es alumno:
  {
    "role": "alumno",
    "user": {
      "id": 1,
      "nombre": "Ana Gómez",
      "email": "ana@ejemplo.com",
      "curso": "Matemáticas"
    }
  }
- Escenario de uso: Acceso al sistema para utilizar funcionalidades según el tipo de usuario.

## 5. PREGUNTAS

### 5.1 Crear pregunta con opciones
- Método: POST
- Ruta: /preguntas
- Descripción: Permite que un profesor cree una nueva pregunta de alternativa con 4 opciones, especificando dificultad y materia.
- Cuerpo esperado:
  {
    "texto": "¿Cuál es la capital de Francia?",
    "profesor_id": 1,
    "dificultad": "media",
    "materia": "Geografía",
    "opciones": [
      { "texto": "París", "es_correcta": true },
      { "texto": "Roma", "es_correcta": false },
      { "texto": "Madrid", "es_correcta": false },
      { "texto": "Berlín", "es_correcta": false }
    ]
  }
- Requisitos:
  - Deben enviarse exactamente 4 opciones.
  - Una y solo una debe tener "es_correcta": true.

- Respuesta esperada:
  {
    "mensaje": "Pregunta creada correctamente",
    "pregunta_id": 12
  }

- Escenario de uso: El profesor crea una pregunta para que los alumnos la respondan en futuros ensayos o pruebas.

- Notas:
  - El sistema asocia las opciones automáticamente a la pregunta creada.
  - El campo profesor_id debe corresponder a un profesor existente.
  - Este servicio utiliza una transacción para asegurar consistencia de datos.

## 6. ENSAYOS CON TEMPORIZADOR
### 6.1 Crear ensayo con tiempo
- Método: POST/PUT
- Ruta: /ensayos/:id/tiempo
- Descripción: Permite que el profesor defina un tiempo máximo para el ensayo.

- Cuerpo esperado:
  {
    "ensayo_id": 1,
    "tiempo_limite": 60,
    "unidad": "minutos"
  }

- Respuesta esperada:
  {
    "mensaje":"Tiempo asignado correctamente",
    "ensayo_id": 1,
    "tiempo_limite": 60
  }

- Escenario de uso: El profesor configura la duración del ensayo desde el panel de gestión.

### 6.2 Iniciar ensayo con temporizador
- Método: POST
- Ruta: /ensayos/:id/iniciar
- Descripción: Activa el temporizador cuando el estudiante inicia el ensayo.

- Cuerpo esperado:
  {
    "alumno_id": 1,
    "ensayo_id": 1
  }

- Respuesta esperada:
  {
    "sesion_id": "abc123",
    "tiempo_restante": 60,
    "fecha_inicio": "2025-06-13T10:00:00Z",
    "fecha_limite": "2025-06-13T11:00:00Z"
  }

- Escenario de uso: Se activa el control de tiempo apenas el estudiante inicia el ensayo.

### 6.3 Consultar Tiempo Restante
- Método: GET
- Ruta: /ensayos/:id/tiempo-restante/:alumno_id
- Descripción: Dado un ensayo específico, el alumno consulta el tiempo restante.

- Respuesta esperada:
  {
    "tiempo_restante": 30,
    "estado": "activo"
  }

- Escenario de uso: Actualización del temporizador en tiempo real en el frontend.