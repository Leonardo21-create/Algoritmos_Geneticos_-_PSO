# Actividad 2.5. Entregas de tienda en línea (PSO)

## 1. Planteamiento del problema

Una tienda en línea debe entregar **160 pedidos** utilizando una flotilla de **12 vehículos**. Cada pedido tiene una ubicación geográfica y un peso, mientras que cada vehículo cuenta con una capacidad máxima de carga y un costo diferente por kilómetro recorrido.

El objetivo es encontrar una distribución de pedidos entre los vehículos que minimice el costo total de transporte, considerando las distancias recorridas y las posibles sobrecargas.

Se busca que cada pedido sea entregado exactamente una vez y que la carga asignada a cada vehículo respete su capacidad.

**Archivos de datos:**

* `PSO_05_Entregas/pedidos.csv`
* `PSO_05_Entregas/vehiculos.csv`

El primer archivo contiene las siguientes columnas:

| Columna     | Descripción                                     |
| ----------- | ----------------------------------------------- |
| `pedido_id` | Identificador único del pedido.                 |
| `x_km`      | Coordenada horizontal del pedido en kilómetros. |
| `y_km`      | Coordenada vertical del pedido en kilómetros.   |
| `peso_kg`   | Peso del pedido en kilogramos.                  |

El segundo archivo contiene:

| Columna        | Descripción                                 |
| -------------- | ------------------------------------------- |
| `vehiculo_id`  | Identificador del vehículo.                 |
| `capacidad_kg` | Capacidad máxima de carga en kilogramos.    |
| `costo_km_mxn` | Costo de operación por kilómetro recorrido. |

## 2. Representación de la solución

Se utilizará PSO (*Particle Swarm Optimization*).

Cada partícula contiene un vector de **160 valores continuos**, uno por cada pedido. Estos valores representan prioridades que posteriormente se utilizan para determinar el orden de atención de los pedidos.

Por ejemplo:

$$
X_i=(x_{i,1},x_{i,2},\ldots,x_{i,160})
$$

Los valores continuos no representan directamente los identificadores de los vehículos. Para obtener una solución interpretable, se utiliza un procedimiento de decodificación.

### 2.1. Decodificación de la partícula

1. Ordenar las 160 prioridades de menor a mayor.
2. Obtener una permutación de los pedidos mediante `argsort`.
3. Recorrer los pedidos en ese orden.
4. Asignar cada pedido a uno de los 12 vehículos mediante una regla determinista de asignación.
5. Calcular la carga acumulada de cada vehículo.
6. Obtener las rutas correspondientes, considerando el depósi

