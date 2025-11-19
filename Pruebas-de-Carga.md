# Plan de Pruebas de Carga

Se diseñó un plan de pruebas de carga para evaluar el comportamiento del sistema frente a distintos volúmenes de usuarios rindiendo ensayos de forma concurrente.  

El endpoint evaluado corresponde a: **GET /api/resultados/parcial/1/1**

Los gráficos de cada prueba se encuentran en la carpeta **`loadtests/`**.  
Todas las pruebas se ejecutaron durante 100 segundos y comparten el mismo criterio de aceptación que es un Tiempo de respuesta < 1 segundo

---

# Resultados de las Pruebas

## Prueba 1 — 250 usuarios
**Análisis:**  
Durante el ramp-up inicial se observa un aumento esperado en la latencia. Luego, el sistema mantiene tiempos de respuesta estables por debajo de **210 ms**, cumpliendo holgadamente el criterio de aceptación. El rendimiento es consistente y no se evidencian anomalías.

## Prueba 2 — 500 usuarios
**Análisis:**  
Con una carga mayor, el sistema mantiene tiempos de respuesta entre **350 ms y 450 ms**, con picos aislados cercanos a **540 ms**. Aun así, el promedio se mantiene por debajo del límite de 1 segundo. La aplicación muestra un comportamiento estable y sin degradaciones críticas bajo esta carga intermedia.

## Prueba 3 — 700 usuarios
**Análisis:**  
La variabilidad aumenta respecto a las pruebas anteriores, con rangos más amplios entre **450 ms y 650 ms**, y un máximo cercano a **870 ms**, el valor más alto registrado. A pesar de ello, el promedio sigue dentro del criterio aceptado.  
El sistema comienza a acercarse a su umbral de capacidad, lo cual sugiere que cargas superiores podrían generar saturación o incumplimiento del tiempo objetivo.

---

# Conclusión General

Las pruebas muestran que el sistema mantiene un tiempo de respuesta adecuado frente a cargas de hasta 700 usuarios concurrentes, cumpliendo con el criterio definido. Sin embargo, se observa una tendencia creciente en la latencia conforme aumenta la cantidad de usuarios.

Debido a limitaciones de la herramienta, no fue posible ejecutar pruebas con más usuarios. Sin embargo, proyectando los resultados obtenidos, se estima que cerca de 1.200 usuarios concurrentes el tiempo de respuesta promedio superaría el umbral de 1 segundo, dejando de cumplir el criterio de aceptación.