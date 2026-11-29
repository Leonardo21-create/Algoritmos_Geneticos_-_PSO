##1.3. Turnos de cafetería
#1.3.1. Planteamiento del problema

Una cafetería necesita organizar los horarios de 50 empleados durante 28 días, considerando tres turnos diarios: mañana, tarde y noche.

Cada empleado tiene un costo por turno, un máximo de turnos mensuales y una disponibilidad determinada. Además, la cafetería conoce cuántos empleados necesita para cada día y turno.

El objetivo es construir un calendario que cubra las necesidades de personal con el menor costo posible, respetando las restricciones laborales y operativas.

La columna personal_requerido es un dato de entrada, no una cantidad que deba calcularse a partir de la disponibilidad de los empleados.

Por ejemplo, si el primer día se requieren cinco empleados por la mañana, siete por la tarde y tres por la noche, una solución que asigne solamente tres, siete y dos empleados, respectivamente, tendrá tres puestos sin cubrir.

#1.3.2. Representación de la solución
Cada individuo del algoritmo genético representa un calendario completo de asignaciones.
La solución se almacena como un arreglo tridimensional de variables binarias

#1.3.3 Restricciones
'Un empleado no puede tener mas de un turno al dia
-Cada empleado tiene un numero maximo de turnos mensuales
-Los empleados solo pueden trabajar en los turnos en los que tienen disponibilidad
-Cada combinacion de dia y turno debe contar con una cantidad minima de empleados

#1.3.4 Funcion de costo
La funcion de costo busca minimizar el gasto semanal y penalizar los calendarios que no cubren la demanda
Minimiza C usando una escala en MXN
-calcula costo salarial
-peronal asignado por dia y turno
-faltantes por dia y turno, (personal requerido vs personal asignado)
-Total de faltantes (puestos si cubrir)
-Infracciones de disponibilidad
-Infracciones por exceso diario
-Infracciones por exceso mensual
-Total de asignaciones no permitidas

#1.3.5. Trabajo con el algoritmo
Se compararán dos métodos de selección de padres dentro del algoritmo genético: selección por torneo y selección por ruleta.
En ambos casos se utilizará la misma representación binaria tridimensional, la misma función de costo y los mismos parámetros generales del algoritmo.

1.3.5.1. Selección por torneo
La selección por torneo consiste en elegir aleatoriamente un grupo de individuos de la población y seleccionar como padre al que tenga el menor costo.
Implementa esta selección y registra el costo de la mejor solución en cada generación, junto con el costo salarial, los faltantes y las infracciones.

1.3.5.2. Selección por ruleta
La selección por ruleta asigna a cada individuo una probabilidad de ser seleccionado.
Los individuos con mejor aptitud tienen mayor probabilidad de convertirse en padres, pero los demás también pueden ser seleccionados.
Como el problema consiste en minimizar una función de costo, primero se transforma el costo en una aptitud positiva.

1.3.5.3. Comparación de los métodos de selección
Compara torneo y ruleta utilizando el mismo tamaño de población, número de generaciones, operadores de cruce y mutación.
Para cada método reporta el costo final, el costo salarial, los puestos sin cubrir y las asignaciones no permitidas.
Calcula también el porcentaje de cobertura de la demanda

Presenta las curvas de convergencia del mejor costo y del costo promedio de la población.

Finalmente, muestra el calendario de la mejor solución utilizando las tres matrices binarias de 50 empleados por 28 días, para verificar visualmente las asignaciones de mañana, tarde y noche.