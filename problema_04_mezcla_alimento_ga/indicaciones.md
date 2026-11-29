##1.4 Mezcla de alimento
Un rancho necesita producir 1 kg de alimento combinando 30 ingredientes. Cada ingrediente tiene un precio por kilogramo, un porcentaje de proteína y una proporción máxima permitida.

La mezcla debe contener al menos 20% de proteína y se desea minimizar su costo por kilogramo.

#1.4.2. Representación de la solución
Cada individuo contiene 30 proporciones continuas:
proporcion=[0.20,0.10,0.05,…]
Cada gen representa la fracción de un ingrediente dentro del kilogramo de alimento.

#1.4.3 Restricciones
Se recorren los 30 ingredientes para comprobar que la suma de sus proporciones sea uno.
-Para cada ingrediente, su proporción debe encontrarse entre cero y el máximo permitido.
-Se recorren los 30 ingredientes y se suman sus contribuciones al porcentaje de proteína de la mezcla, Se utilizará reparación para las proporciones y penalización para el déficit de proteína.

#1.4.4. Función de costo
Función final:
C(proporcion)=costo_por_kg_mxn+(100×deficit_proteina_pct)

-Costo de la mezcla
-Porcentaje de proteina
-Deficit de proteina

#1.4.5. Trabajo con el algoritmo
Se estudiarán dos operadores para cromosomas continuos: cruce aritmético y mutación gaussiana.
1.4.5.1. Cruce aritmético
Para cada gen i, se combinan los valores de los dos progenitores mediante una ponderación α.
Implementa el cruce aritmético y registra el costo y el porcentaje de proteína de la mejor solución.

1.4.5.2. Mutación gaussiana
Para un gen i seleccionado, se modifica su proporción sumando una perturbación aleatoria de distribución normal.
Implementa la mutación gaussiana y analiza el efecto de modificar σ.

1.4.5.3. Reparación de las proporciones
Después del cruce y la mutación, las proporciones deben sumar uno y respetar los límites individuales.
No basta con normalizar una sola vez, porque la normalización puede provocar que algún ingrediente supere max_fraccion.
Implementa una reparación que respete simultáneamente la suma de proporciones y los límites máximos. Antes de ejecutar el algoritmo, verifica que los máximos permitan construir una mezcla cuya suma sea uno.

1.4.5.4. Comparación de los operadores
Evalúa el cruce aritmético y la mutación gaussiana, tanto por separado como conjuntamente.
Compara el costo por kilogramo, el porcentaje de proteína y la convergencia. Presenta la composición final y verifica que la mezcla cumpla el mínimo de proteína.

