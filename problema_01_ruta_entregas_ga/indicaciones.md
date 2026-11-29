#1.1.1. Planteamiento del problema

Una camioneta debe entregar productos a 100 clientes, partiendo de un depósito ubicado en las coordenadas (0,0) y regresando al mismo lugar después de completar las entregas.

Se desea encontrar el orden de visita que minimice la distancia total recorrida.

Cada individuo del algoritmo genético contiene una permutación de los identificadores de los 100 clientes.
La posición de cada cliente en el cromosoma determina el orden en el que será visitado.
El cromosoma debe contener los 100 identificadores, sin repeticiones ni omisiones.
La camioneta debe comenzar y terminar en el depósito (0,0).

Los operadores genéticos utilizados deberán conservar permutaciones válidas.

Busca minimisar la funcion de costo osea los kilometros recorridos

1.1.5. Trabajo con el algoritmo

Se compararán dos operadores de mutación, manteniendo iguales los demás parámetros del algoritmo genético.

1.1.5.1. Mutación swap

Selecciona aleatoriamente dos posiciones del cromosoma e intercambia los clientes que ocupan esas posicionesm, implementa esta mutación y registra la distancia de la mejor ruta en cada generación.

1.1.5.2. Mutación por inversión

Selecciona dos posiciones e invierte el orden de los clientes comprendidos entre ellas, Implementa esta mutación y registra la distancia de la mejor ruta en cada generación.
Compara swap e inversión utilizando el mismo tamaño de población, número de generaciones, método de selección y probabilidad de mutación.

Presenta la distancia final, la mejor ruta y las curvas de convergencia. Realiza varias ejecuciones con distintas semillas aleatorias