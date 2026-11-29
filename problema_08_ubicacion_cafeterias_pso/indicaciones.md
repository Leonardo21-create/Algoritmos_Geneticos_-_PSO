
#2.3.1. Planteamiento del problema

Una cadena desea abrir 10 cafeterías para atender 350 zonas residenciales.

Cada zona tiene coordenadas y un número estimado de clientes. El objetivo es encontrar las ubicaciones que minimicen la distancia promedio ponderada desde las zonas residenciales hasta su cafetería más cercana.

Se utilizan dos archivos.
PSO_03_Cafeterias/zonas_prohibidas.csv

Este archivo define las áreas circulares donde no se permite instalar cafeterías, mediante las columnas centro_x_km, centro_y_km y radio_km.

#2.3.2. Representación de la solución

Cada partícula contiene las coordenadas de las diez cafeterías:

cafeteria=[(x1,y1),(x2,y2),…,(x10,y10)]
El vector contiene 20 variables continuas.

2.3.3. Restricciones
-Todas las cafeterías deben ubicarse dentro de los límites del área de estudio.
-Para una cafetería j y una zona prohibida z, se comprueba que la distancia desde la cafetería hasta el centro de la zona sea al menos igual al radio de esa zona.
La comprobación se repite para cada cafetería y cada zona prohibida.
Tratamiento: reparación de posiciones fuera del área permitida o dentro de zonas prohibidas.

#2.3.4. Función de costo
Función final:
C(cafeteria)=
distancia_ponderada_km/clientes_totales

-Distancia entre una zona residencial y una cafeteria
-Cafeteria mas cercana
-Distancia ponderada
-Total de clientes

#2.3.5. Trabajo con el algoritmo

Se compararán dos topologías de comunicación entre partículas.

2.3.5.1. PSO con topología gBest

Todas las partículas utilizan la mejor posición global del enjambre para calcular el componente social.

Implementa gBest y registra el costo y las coordenadas de las diez cafeterías obtenidas.

2.3.5.2. PSO con topología lBest de anillo

Cada partícula consulta la mejor posición de su vecindario, formado por sus vecinos inmediatos en un anillo y por ella misma.
Implementa lBest manteniendo iguales los demás parámetros de PSO.

2.3.5.3. Comparación entre gBest y lBest

Compara la distancia promedio ponderada obtenida, la velocidad de convergencia y la diversidad de posiciones.

Presenta dos mapas finales: uno con las diez cafeterías obtenidas por gBest y otro con las obtenidas por lBest, incluyendo las zonas residenciales y las zonas prohibidas.
