# 📊 Resultados de Pruebas y Análisis

Para realizar esta parte se crearon 4 nuevos test que sean acorde a las HU trabajadas en el semestre.

---

## HU 7: Filtro por Curso en Ensayos

**Tests Ejecutados:**
- `test_crear_ensayo_curso_inexistente` → ✅ PASS  
- `test_listar_ensayos_por_curso` → ✅ PASS  

**Resultado:**  
Ambos tests pasaron exitosamente, demostrando que:
- El sistema rechaza correctamente ensayos para cursos inexistentes (retorna error 400)  
- El sistema filtra adecuadamente los ensayos por `curso_id`  
- Los alumnos solo visualizan ensayos asignados a su curso  

**Conclusión:**  
+No se requieren modificaciones de código.  
La HU está bien implementada.  

📌 Se mejorarán los criterios de aceptación.

---

## HU 8: Estudio Libre por Etiquetas

**Tests Ejecutados:**
- `test_banco_por_asignatura_valida` → ✅ PASS  
- `test_banco_asignatura_inexistente` → ✅ PASS  

**Resultado:**  
Todos los tests pasaron correctamente, confirmando que:
- El banco filtra preguntas correctamente por asignatura  
- Retorna únicamente preguntas de la asignatura solicitada  
- Maneja asignaturas sin preguntas disponibles (retorna array vacío)  

**Conclusión:**  
+No se requieren modificaciones de código.  
La HU está bien implementada.  

📌 Se mejorarán los criterios de aceptación.
