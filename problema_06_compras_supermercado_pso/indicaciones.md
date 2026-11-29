2. Optimización por Enjambre de Partículas (PSO)
2.1. Compras de supermercado
2.1.1. Planteamiento del problema

Una familia necesita comprar 180 productos. Cada producto tiene un precio, una cantidad mínima requerida, una cantidad máxima permitida y un stock disponible.

El objetivo es satisfacer las necesidades de compra con el menor costo posible.

#2.1.2. Representación de la solución
Cada partícula contiene 180 posiciones continuas:
posicion_particula=[2.4,0.8,5.2,…]

#2.1.3. Restricciones
-Cantidades enteras y no negativas
-Para cada producto, la cantidad comprada no puede superar ni su máximo permitido ni el stock disponible.
-Cantidades minimas requeridas, Se utilizará reparación para redondeo, máximos y stock, y penalización para cantidades faltantes.

#2.1.4. Función de costo
Función final:
C(cantidad)=importe_total_mxn+(500×unidades_faltantes)
-Redondear la posicion, para cada producto, se redondea su coordenada continua a un número entero.
-Reparar  las cantidades,para cada producto, se limita su cantidad redondeada al intervalo permitido.
-Calcular importe total
-Calcular unidades faltantes

#2.1.5. Trabajo con el algoritmo
Se compararán dos valores del coeficiente de inercia w.

2.1.5.1. PSO con inercia w=0.4
Una inercia menor reduce la influencia de la velocidad anterior y puede favorecer desplazamientos menos persistentes.
Implementa PSO con w=0.4 y registra el mejor costo por iteración.

2.1.5.2. PSO con inercia w=0.9
Una inercia mayor conserva una proporción más alta de la velocidad anterior y puede favorecer desplazamientos más amplios.
Implementa PSO con w=0.9 manteniendo iguales los demás parámetros.

Compara los costos finales, las unidades faltantes, la velocidad de convergencia y las cantidades seleccionadas.
Utiliza varias semillas aleatorias y presenta las curvas de convergencia de ambas configuraciones.