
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
| 007  | Ensayos por clase específica     | 2         | 1            | Muy Alto       | **Esfuerzo Minimo**, **complejidad muy simple **: CRUD de asignaciones. **Riesgo Ninguno**: Dado que tiene un patrón conocido y el mal uso de esta no afectara a ningún otra área del proyecto |
| 009  | Historial de resultados          | 3         | 32           | Alto          | **Esfuerzo Maximo**: Se debe a la necesidad de conectar con una API externa que no tenemos dominio respecto a eso y la necesidad de conectar todos los datos para armar estadisticas y resultados  **Complejidad muy alta**: Visualización de datos temporales y creación de graficos  **Riesgo muy ALto** el dominio,la implementación de una api externa y el calculo estadistico podría causar errores de arrastre |
| 010  | % acierto por pregunta           | 4         | 8            | Alto          | **Esfuerzo Alto**: Análisis estadístico. **Complejidad Media**: Procesamiento y visualización de datos **Riesgo Moderado**: es necesario crear una nueva vista para mostrar estos resultados|
| 011B | Sync Google Classroom            | 5         | 16           | Alto            | **esfuerzo Severo**: API externa. **Alta complejidad**: Autentificación, sincronización. **Alto Riesgo**: Dependencia de externos |

**Justificación del cambio**:
**HU 007: Cambio: 3 SP → 1 SP**

Experiencia ganada: En Hito 2 sobreestimamos la complejidad del CRUD de asignaciones

Patrones establecidos: El desarrollo de Hitos posteriores demostró que este tipo de funcionalidad sigue patrones repetitivos ya dominados

Riesgo reevaluado: De "baja incertidumbre" a "ningún riesgo" confirmado por implementaciones similares exitosas

Esfuerzo real: Comprobamos que requiere horas en lugar de días completos

**HU 008: Cambio: 13 SP → 8 SP **

Componentes reutilizables: Descubrimos que podemos reutilizar lógica de selección de preguntas de los ensayos existentes

Menor incertidumbre: La experiencia en UI/UX nos permite reducir la incertidumbre de "alta" a "moderada"

Esfuerzo recalibrado: De "máximo esfuerzo" a "alto esfuerzo" basado en módulos similares implementados

Arquitectura consolidada: El conocimiento ganado del sistema permite desarrollo más eficiente

**HU 009: Cambio: 5 SP → 32 SP**

Nuevos requerimientos: Se identificó la necesidad de integración con API externa no considerada inicialmente

Complejidad subestimada: En Hito 2 no contemplamos la creación de gráficos ni procesamiento estadístico complejo

Riesgo reevaluado: De "complejidad media" a "complejidad muy alta" al considerar las tres capas técnicas (API externa + historial interno + visualización)

Esfuerzo realineado: De "moderado" a "máximo" esfuerzo basado en el alcance expandido

**HU 010:Cambio: 8 SP → 8 SP**

Precisión inicial: La estimación original de "esfuerzo severo" se mantiene válida

Complejidad confirmada: El análisis estadístico sigue siendo de complejidad media-alta

Riesgo recalibrado: Cambio de "incertidumbre" a "riesgo moderado" manteniendo el mismo nivel

Esfuerzo consistente: Ambas escalas coinciden en la magnitud del trabajo requerido

**HU 011B:Cambio: 13 SP → 16 SP**

Justificación del cambio:

Experiencia con APIs: Implementaciones posteriores demostraron que las integraciones externas son más complejas de lo inicialmente estimado

Riesgo mejor evaluado: La dependencia de externos presenta mayor riesgo que la "incertidumbre alta" original

Esfuerzo ajustado: De "máximo esfuerzo" en Fibonacci a "esfuerzo severo" en potencias de 2, reflejando mejor la carga real

Lecciones aprendidas: Problemas de autenticación OAuth en otros módulos justifican el aumento


