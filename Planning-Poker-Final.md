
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

**Cambio de escala**: Elegimos la escala de potencia de 2 porque consideramos que representa en mayor medida los saltos de esfuerzo y tiempo al crecer lentamente al inicio y luego dar saltos de puntaje de mayor cantidad.
**Justificación del cambio**:
**HU 007: Cambio: 3 SP → 1 SP**

En el Hito 2 sobreestimamos la complejidad del CRUD de asignaciones, además el desarrollo de Hitos posteriores demostró que este tipo de funcionalidad sigue patrones ya dominados, Comprobamos que requiere horas en lugar de 1 día completo

**HU 008: Cambio: 13 SP → 8 SP**
Descubrimos que podemos reutilizar lógica de selección de preguntas de los ensayos existentes reduciendo la dificultad, tiempo necesario y riesgo de implementarlo

**HU 009: Cambio: 5 SP → 32 SP**
Se identificó que la necesidad de integración con API externa agrega gran dificultad al ser algo nuevo para nuestro proyecto, en el hito 2 también consideramos que generar gráficos era algo sencillo y es un proceso que aun no dominamos, el riesgo  fue reevaluado: De "complejidad media" a "complejidad muy alta" al considerar las tres capas técnicas (API externa + historial interno + crear gráficos. 

**HU 010:Cambio: 8 SP → 8 SP**
las escalas aquí coinciden en el tiempo,esfuerzo,complejidad y riesgo

**HU 011B:Cambio: 13 SP → 16 SP**
También se debe el cambio a que la aplicación de api externas es un área que no es dominada por nosotros por tanto aumenta complejidad , riesgo y esfuerzo de hacerlo


