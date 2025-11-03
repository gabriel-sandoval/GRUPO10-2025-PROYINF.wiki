# Hito 4 - Iteración de HUs Basada en Pruebas

## 📊 Resultados de Pruebas y Análisis

### HU 1: Filtro por Curso en Ensayos 

**Tests Ejecutados:**
- `test_crear_ensayo_curso_inexistente` → **PASS** 
- `test_listar_ensayos_por_curso` → **PASS**

**Resultado:** 
Ambos tests pasaron exitosamente, demostrando que:
-  El sistema rechaza correctamente ensayos para cursos inexistentes (retorna error 400)
-  El sistema filtra adecuadamente los ensayos por `curso_id`
-  Los alumnos solo visualizan ensayos asignados a su curso

**Decisión de Iteración:**
 **NO SE REQUIEREN MODIFICACIONES** - La HU está completamente implementada y validada según los criterios de aceptación.

---

###  HU 2: Estudio Libre por Etiquetas 

**Tests Ejecutados:**
- `test_banco_por_asignatura_valida` → **PASS**
- `test_banco_asignatura_inexistente` → **PASS**

**Resultado:**
Todos los tests pasaron correctamente, confirmando que:
-  El banco filtra preguntas correctamente por asignatura
- Retorna únicamente preguntas de la asignatura solicitada
-  Maneja elegantemente asignaturas sin preguntas disponibles (retorna array vacío)

**Decisión de Iteración:**
 **NO SE REQUIEREN MODIFICACIONES** - La funcionalidad base de etiquetas por asignatura está completamente validada.

---
