#2.2.1. Planteamiento del problema
Una cafetería necesita producir 1 kg de café mezclando 20 tipos de granos.
Se busca una intensidad de 7 y una acidez de 4, procurando minimizar el costo por kilogramo.

#2.2.2. Representación de la solución
Cada partícula contiene las proporciones de los 20 granos:
proporcion=[0.08,0.06,0.04,…]

#2.2.3. Restricciones
-Se recorren los 20 granos para comprobar que la suma de sus proporciones sea uno.
-Se utilizará reparación para las proporciones y penalización de las desviaciones de intensidad y acidez.

2.2.4. Función de costo
Función final:
C(proporcion)=precio_mezcla_mxn_kg+(30×error_intensidad)+(30×error_acidez)
-Precio de la mezcla
-intensidad de la mezcla
-Acidez de la mezcla
-Errores respecto a los objetivos

#2.2.5. Trabajo con el algoritmo
Se compararán dos configuraciones que modifican la importancia relativa de los componentes cognitivo y social de PSO.
2.2.5.1. Configuración con componente cognitivo dominante
Utiliza un coeficiente c1 alto y un coeficiente c2 bajo.

El componente cognitivo atrae a cada partícula hacia su mejor posición personal:
componente_cognitivo=c1​ × r1 × (pBest−x)
Implementa esta configuración y registra el costo, la intensidad y la acidez de la mejor mezcla.

2.2.5.2. Configuración con componente social dominante
Utiliza un coeficiente c1 bajo y un coeficiente c2 alto.
El componente social atrae a cada partícula hacia la mejor posición compartida:
componente_social=c2×r2​×(gBest−x)

2.2.5.3. Comparación cognitiva frente a social
Compara la convergencia, el costo final, la intensidad y la acidez de las mezclas obtenidas.
Explica si alguna configuración conserva más diversidad entre partículas o converge más rápidamente hacia una solución compartida.

