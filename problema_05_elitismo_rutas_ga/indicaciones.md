#1.5. Elitismo en rutas

#1.5.1. Planteamiento del problema
Una empresa necesita encontrar la ruta de menor distancia para visitar 150 clientes, partiendo de un depósito ubicado en (0,0) y regresando al mismo lugar.
Se desea investigar si conservar directamente a los mejores individuos de cada generación mejora el comportamiento del algoritmo genético.

#1.5.2. Representación de la solución
Cada individuo contiene una permutación de los 150 clientes:
orden=[7,2,1,5,…]

#1.5.3 Restricciones
-Visita unica
-Salida y regreso al deposito, salen de 0,0 y regresan a 0,0

1.5.4. Función de costo
Función final:
C(orden)=distancia_total_km
-Distancia entre clientes
-Distancia entre clientes consecutivos
-Distancias de salida y regreso

#1.5.5. Trabajo con el algoritmo
Se compararán dos versiones del mismo algoritmo genético: sin elitismo y con elitismo de dos individuos.

1.5.5.1. Algoritmo genético sin elitismo
La nueva generación se construye mediante selección, cruce y mutación, sin reservar posiciones para copiar directamente a los mejores individuos.
Implementa esta versión y registra el mejor costo de cada generación.

1.5.5.2. Algoritmo genético con elitismo
Los dos mejores individuos pasan directamente a la siguiente generación sin modificaciones.
plementa elitismo de dos individuos manteniendo iguales los demás parámetros.

1.5.5.3. Comparación con y sin elitismo
Compara la mejor distancia obtenida, el costo promedio de la población y las curvas de convergencia.
Analiza si el elitismo evita la pérdida de buenas soluciones y si modifica la diversidad de la población.

