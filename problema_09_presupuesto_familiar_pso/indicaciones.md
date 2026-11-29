# Actividad 2.4. Presupuesto familiar (PSO)

## 1. Planteamiento del problema

Una familia dispone de un presupuesto mensual de **$45,000 MXN**, que debe distribuir entre 20 categorías de gasto.

Cada categoría cuenta con los siguientes datos:

* `categoria`: nombre de la categoría.
* `gasto_min_mxn`: gasto mínimo permitido.
* `gasto_max_mxn`: cantidad máxima permitida.
* `gasto_deseado_mxn`: cantidad que la familia preferiría destinar.
* `prioridad`: importancia relativa de la categoría.

El objetivo es encontrar una distribución del presupuesto que se aproxime lo más posible a los gastos deseados, respetando los límites individuales y sin superar el presupuesto total.

**Archivo de datos:** `PSO_04_Presupuesto/categorias.csv`

## 2. Representación de la solución

Se utilizará PSO (*Particle Swarm Optimization*).

Cada partícula representa una distribución presupuestaria mediante un vector de 20 valores continuos:

$$
X_i=(x_{i,1},x_{i,2},\ldots,x_{i,20})
$$

Cada posición representa el monto asignado a una categoría.

Por ejemplo:

| Categoría    | Presupuesto asignado |
| ------------ | -------------------: |
| Alimentación |               $8,000 |
| Transporte   |               $3,000 |
| Vivienda     |              $12,000 |
| Servicios    |               $4,000 |
| Salud        |               $2,000 |
| ...          |                  ... |
| **Total**    |          **$45,000** |

Los valores anteriores son ilustrativos.

## 3. Restricciones del problema

### 3.1. Límites individuales

Cada categoría debe respetar su gasto mínimo y máximo.

$$
gasto\_min\_mxn[i]\leq gasto[i]\leq gasto\_max\_mxn[i]
$$

### 3.2. Presupuesto total

La suma de las 20 categorías no debe superar los $45,000 MXN.

$$
\sum_{i=1}^{20}gasto[i]\leq45000
$$

## 4. Función de costo

El objetivo es minimizar la desviación respecto a los gastos deseados, considerando la prioridad de cada categoría.

### 4.1. Función general

$$
\boxed{
C=desviacion\_ponderada+
(10\times exceso\_presupuesto\_mxn)
}
$$

### 4.2. Desviación individual

$$
desviacion\_mxn[i]=
|gasto[i]-gasto\_deseado\_mxn[i]|
$$

### 4.3. Desviación ponderada

$$
desviacion\_ponderada=
\sum_{i=1}^{20}
(prioridad[i]\times desviacion\_mxn[i]
$$

