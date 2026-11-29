1.2. Carga de camioneta
1.2.1. Planteamiento del problema

Una camioneta tiene una capacidad máxima de 1,000 kg. Se dispone de distintos productos, cada uno con un peso, un beneficio económico por unidad y una cantidad máxima disponible en inventario.

El objetivo es seleccionar las cantidades que proporcionen el mayor beneficio posible, respetando el stock y la capacidad de carga.

#1.2.2 Representacion de la solucion
Cada individuo es un vector de cantidades enteras, cada gen representa cuantas unidades se cargaran de un producto.

#1.2.3.1 Restricciones
Respeta el stock y las cantidades enteras y no negativas

1.2.3.3. Capacidad de carga
Se recorren todos los productos i=1,…,N y se suman sus contribuciones al peso total.
El exceso de peso se tratará mediante una penalización.

#1.2.4 Funcion de costo
Busca reducir la funcion de costo utilizando una escala de MXN

1.2.4.1. Beneficio total
Se recorren los N productos y se multiplica la cantidad seleccionada por el beneficio unitario.
busca que el beneficio se maximice usando una funcion de minimizacion.
-Calcula el peso total
-calcula el exceso de peso

#1.2.5. Trabajo con el algoritmo
Se compararán dos operadores de cruce. En las ilustraciones, el Padre A será naranja, la Madre B será azul y los genes de los hijos conservarán el color de su progenitor de origen.

1.2.5.1. Cruce de un punto
Se selecciona una posición de corte y se intercambian los segmentos posteriores de los dos progenitores.
Implementa el cruce de un punto y registra el beneficio, el peso y el costo de la mejor solución.
 
1.2.5.2. Cruce de dos puntos
Se seleccionan dos posiciones de corte y se intercambia el segmento comprendido entre ellas.
Implementa el cruce de dos puntos utilizando los mismos parámetros.

1.2.5.3. Reparación por inventario
Después de cada cruce o mutación, corrige las cantidades negativas o superiores al stock.

1.2.5.4. Comparación de los operadores

Compara el cruce de uno y dos puntos mediante el beneficio total, el peso transportado, el costo final y las curvas de convergencia.

Presenta la mejor solución factible de cada configuración, verificando que no exceda ni el stock ni la capacidad de 1,000 kg.



