# Tarea 4: Algoritmos Genéticos (GA) y Optimización por Enjambre de Partículas (PSO)

## ¿De qué va esta entrega?
Esta práctica comprende diez problemas de optimización: cinco resueltos mediante **Algoritmos Genéticos (GA)** y cinco mediante **Optimización por Enjambre de Partículas (PSO)**.

Cada problema contiene el planteamiento, los datos disponibles, la representación de la solución, las restricciones, la función de costo desarrollada y la experimentación con el algoritmo junto con sus gráficas de convergencia y visualización de resultados.

**Convenciones matemáticas:** se utiliza `×` para representar multiplicaciones explícitas, paréntesis para agrupar los términos multiplicados y nombres de variables con guiones bajos. Los índices normales `i, j, e, d, t` se conservan cuando su significado es claro, reservando el asterisco para distinguir expresamente un índice fijo de otro que se recorre.

---

## Resumen de cada práctica

### Parte 1: Algoritmos Genéticos (GA)

1. **`problema_01_ruta_entregas_ga` — Ruta de entregas (Mutación Swap vs Inversión)**
   - **Problema:** encontrar el orden de visita que minimice la distancia total en kilómetros para entregar productos a 100 clientes saliendo y regresando al depósito en `(0, 0)`.
   - **Enfoque:** cromosomas como permutaciones válidas de los 100 clientes con cruce ordenado (`OX`), comparando el desempeño de la **mutación Swap** contra la **mutación por Inversión**.

2. **`problema_02_carga_camioneta_ga` — Carga de camioneta (Cruce de 1 punto vs 2 puntos)**
   - **Problema:** seleccionar cuántas unidades cargar de 120 productos para maximizar el beneficio económico en MXN sin exceder el inventario disponible (`stock_max`) ni la capacidad máxima de `1,000 kg`.
   - **Enfoque:** cromosomas de cantidades enteras con reparación por inventario y penalización por exceso de peso, comparando el **cruce de un punto** frente al **cruce de dos puntos**.

3. **`problema_03_turnos_cafeteria_ga` — Turnos de cafetería (Selección por Torneo vs Ruleta)**
   - **Problema:** organizar el calendario mensual (28 días y 3 turnos diarios: mañana, tarde y noche) de 50 empleados minimizando el costo salarial y cubriendo la demanda requerida.
   - **Enfoque:** representación binaria tridimensional `(50, 28, 3)` penalizando puestos sin cubrir e infracciones laborales (disponibilidad, máximo 1 turno diario y tope mensual), comparando **selección por torneo** contra **selección por ruleta**.

4. **`problema_04_mezcla_alimento_ga` — Mezcla de alimento (Cruce Aritmético y Mutación Gaussiana)**
   - **Problema:** producir 1 kg de alimento combinando 30 ingredientes al menor costo por kilogramo, cumpliendo un mínimo de `20%` de proteína y límites máximos por ingrediente.
   - **Enfoque:** cromosomas continuos con reparación simultánea de suma unitaria y cotas máximas, analizando el efecto de `sigma` y comparando **cruce aritmético**, **mutación gaussiana** y **ambos operadores en conjunto**.

5. **`problema_05_elitismo_rutas_ga` — Elitismo en rutas (Con Elitismo vs Sin Elitismo)**
   - **Problema:** optimizar la ruta de visita para 150 clientes partiendo y regresando al depósito `(0, 0)`.
   - **Enfoque:** comparación directa de un mismo algoritmo genético **sin elitismo (`elitismo = 0`)** frente a **elitismo de 2 individuos (`elitismo = 2`)**, analizando la pérdida de buenas soluciones (retrocesos) y la diversidad de la población.

---

### Parte 2: Optimización por Enjambre de Partículas (PSO)

6. **`problema_06_compras_supermercado_pso` — Compras de supermercado (Inercia `w = 0.4` vs `w = 0.9`)**
   - **Problema:** definir la compra de 180 productos al menor importe posible cubriendo las unidades mínimas requeridas sin superar el máximo permitido ni el stock.
   - **Enfoque:** posiciones continuas reparadas mediante redondeo entero y recorte de inventario, penalizando unidades faltantes y comparando un coeficiente de **inercia bajo (`w = 0.4`)** contra uno **alto (`w = 0.9`)**.

7. **`problema_07_mezcla_cafe_pso` — Mezcla de café (Componente Cognitivo vs Social)**
   - **Problema:** formular 1 kg de café con 20 tipos de grano buscando una intensidad de `7.0` y una acidez de `4.0` al menor precio por kilogramo.
   - **Enfoque:** partículas de proporciones continuas con reparación simultánea, comparando una configuración con **componente cognitivo dominante (`c1 = 2.5, c2 = 0.5`)** frente a una con **componente social dominante (`c1 = 0.5, c2 = 2.5`)**.

8. **`problema_08_ubicacion_cafeterias_pso` — Ubicación de 10 cafeterías (Topología `gBest` vs `lBest` de anillo)**
   - **Problema:** ubicar 10 cafeterías en un plano de `50 × 50 km` para atender 350 zonas residenciales minimizando la distancia promedio ponderada por clientes y evitando 5 zonas circulares prohibidas.
   - **Enfoque:** partículas de 20 coordenadas continuas con reparación geométrica fuera de los círculos prohibidos, comparando la comunicación global (**`gBest`**) contra la vecindad local en anillo (**`lBest`**).

9. **`problema_09_presupuesto_familiar_pso` — Presupuesto familiar (`$45,000 MXN` en 20 categorías)**
   - **Problema:** distribuir un presupuesto mensual de `$45,000 MXN` entre 20 categorías acercándose lo más posible al gasto deseado según la prioridad de cada categoría y respetando sus límites mínimo y máximo.
   - **Enfoque:** reparación por recorte en los intervalos individuales `[gasto_min, gasto_max]` y penalización por exceso sobre el presupuesto total, comparando el efecto de acotar la velocidad máxima de las partículas.

10. **`problema_10_entregas_tienda_pso` — Entregas de tienda en línea (160 pedidos con 12 vehículos)**
    - **Problema:** asignar y rutear 160 pedidos en una flotilla de 12 vehículos con distintas capacidades de carga y costos por kilómetro, saliendo y regresando al depósito `(0, 0)`.
    - **Enfoque:** codificación mediante 160 prioridades continuas decodificadas con `argsort` y asignación determinista al vehículo de menor costo marginal, comparando **inercia constante** frente a **inercia decreciente**.

---

## Conclusión general de la práctica

Realizar estos diez problemas me ayudó mucho a entender que las metaheurísticas como los Algoritmos Genéticos y PSO no son "fórmulas mágicas" que se aplican igual a todo, sino que el verdadero reto está en cómo representamos la solución y cómo manejamos las restricciones de cada problema.

Por un lado, con los **Algoritmos Genéticos** quedó muy claro cómo la estructura del cromosoma dicta qué operadores tienen sentido: en problemas de rutas (como los problemas 1 y 5) no podemos usar un cruce común porque repetiríamos clientes, así que operadores como el cruce ordenado (`OX`) y la mutación por inversión hacen toda la diferencia para deshacer cruces en el mapa; además, comprobar el efecto del elitismo me permitió ver en las gráficas cómo, si no protegemos a los mejores individuos, el algoritmo puede destruir buenas soluciones que ya había encontrado. En cambio, en problemas de inventario, horarios o mezclas (problemas 2, 3 y 4), combinar funciones de reparación con penalizaciones bien calibradas fue clave para que la población aprendiera primero a cumplir las reglas y después a bajar el costo en pesos.

Por otro lado, trabajar con **PSO** en los problemas 6 al 10 me enseñó lo flexible que es un enjambre de partículas cuando se adapta bien el espacio continuo: desde redondear posiciones para compras enteras o usar `argsort` sobre prioridades para repartir pedidos en una flotilla de vehículos, hasta proyectar coordenadas fuera de zonas prohibidas. También fue muy interesante ver en la práctica el equilibrio entre exploración y explotación al mover parámetros como la inercia `w`, los pesos `c1` y `c2`, o la topología `gBest` frente a `lBest`, donde una convergencia demasiado rápida puede estancar a todas las partículas en el mismo punto antes de tiempo. En conjunto, la práctica me deja una base muy clara y visual de cómo diseñar, auditar y ajustar algoritmos bioinspirados en problemas cercanos a casos reales.
