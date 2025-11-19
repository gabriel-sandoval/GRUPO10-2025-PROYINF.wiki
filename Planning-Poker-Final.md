
## Introducción

En este planning poker utilizamos una escala del 1 al 32 solo utilizando potencias de 2 para estimar la complejidad de las historias de usuario. Es fundamental entender que la dificultad técnica NO determina la prioridad. La priorización se basa en el valor para el usuario y el impacto en el producto, no en la complejidad de implementación.

## Matriz de Story Points Utilizada

| Story Point | Esfuerzo Requerido  | Tiempo Estimado | Complejidad         | Riesgo        |
|-------------|---------------------|-----------------|---------------------|---------------|
| 1           | Esfuerzo mínimo     | Horas           | muy simple          | Ninguno       |
| 2           | Esfuerzo leve       | 1 día           | simple              | Muy Bajo      |
| 4           | Esfuerzo moderado   | 2-3 días        | moderada            | Bajo          |
| 8           | Esfuerzo alto       | 4-6 días        | media               | Moderado      |
| 16          | Esfuerzo severo     | 1-2 semana      | alta                | Alto          |
| 32          | Esfuerzo máximo     | 3-4 semana      | muy alta            | Muy alto      |

## Tabla de Priorización Final

| HU   | Descripción                       | Prioridad | Story Points | Valor Usuario | Justificación Técnica |
|------|-----------------------------------|-----------|--------------|---------------|----------------------|
| 008  | Práctica con preguntas libres     | 1         | 8           | Muy Alto       | **Alto Esfuerzo**: Dado que es un nuevo modulo que agrega **Media complejidad**: Lógica de selección pero tenemos conocimiento del tema ya que fue trabajado en la resolución de ensayos **Riesgo Moderado**: Diseño de experiencia y que cumpla con su función |
| 007  | Ensayos por clase específica     | 2         | 2            | Muy Alto       | **Esfuerzo Leve**, **complejidad simple **: CRUD de asignaciones. **Riesgo muy bajo**: Dado que tiene un patrón conocido y el mal uso de esta no afectara a ningún otra área del proyecto |
| 009  | Historial de resultados          | 3         | 32           | Alto          | **Esfuerzo Maximo**: Se debe a la necesidad de conectar con una API externa que no tenemos dominio respecto a eso y la necesidad de conectar todos los datos para armar estadisticas y resultados  **Complejidad muy alta**: Visualización de datos temporales y creación de graficos  **Riesgo muy ALto** el dominio,la implementación de una api externa y el calculo estadistico podría causar errores de arrastre |
| 010  | % acierto por pregunta           | 4         | 8            | Alto          | **Esfuerzo Alto**: Análisis estadístico. **Complejidad Media**: Procesamiento y visualización de datos **Riesgo Moderado**: es necesario crear una nueva vista para mostrar estos resultados|
| 011B | Sync Google Classroom            | 5         | 16           | Alto            | **esfuerzo Severo**: API externa. **Alta complejidad**: Autentificación, sincronización. **Alto Riesgo**: Dependencia de externos |



## Explicación de la Priorización
**¿Por qué HU_008 es la más prioritaria?**

VALOR: Es la funcionalidad más valiosa para los estudiantes, permitiendo práctica flexible sin tiempo completo.

DIFERENCIACIÓN: Característica única que distingue la plataforma de competidores

IMPACTO DIRECTO: Resuelve necesidad inmediata de estudio eficiente

**¿Por qué HU_007 es segunda prioridad?**

ES CRÍTICA PARA PROFESORES: Sin esta funcionalidad, los profesores no pueden gestionar clases efectivamente

POCO TRABAJO, MUCHO BENEFICIO: Máximo valor por mínimo esfuerzo (solo 3 puntos)

FUNDAMENTAL: Base necesaria para otras funcionalidades de gestión

**Relación Prioridad vs. Dificultad:**
Observamos claramente que no hay correlación entre prioridad y dificultad:

HU_008: Prioridad 1 - Dificultad 13 (máxima)

HU_007: Prioridad 2 - Dificultad 3 (mínima)

HU_011B: Prioridad 5 - Dificultad 13 (máxima)


## Conclusión
En la priorización, nos guiamos por la estrategia de producto, más allá de los aspectos técnicos. Se priorizan funcionalidades que entreguen valor inmediato a usuarios clave (estudiantes y profesores), aunque impliquen mayor complejidad de desarrollo. Este MVP (Minimum Viable Product) debe incluir HU_008 y HU_007 para esta entrega, dejando HU_011B para iteraciones futuras por su alta complejidad y menor valor relativo.


