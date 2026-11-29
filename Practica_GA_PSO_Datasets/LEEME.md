# Datasets de la práctica GA y PSO

Conjunto de 13 archivos CSV sintéticos generados con semilla 20261108.
Codificación: UTF-8 con BOM, delimitador coma, decimal punto.
Los archivos incluyen encabezados y no requieren descargas externas.

## Estructura y dimensiones

- `GA_01_Rutas/clientes.csv` — 100 registros, columnas: cliente_id, x_km, y_km.
- `GA_02_Carga/productos.csv` — 120 registros, columnas: producto_id, peso_kg, beneficio_mxn, stock_max.
- `GA_03_Turnos/demanda_turnos.csv` — 84 registros, columnas: dia, turno, personal_requerido.
- `GA_03_Turnos/empleados.csv` — 50 registros, columnas: empleado_id, max_turnos_mes, costo_turno_mxn, puede_manana, puede_tarde, puede_noche.
- `GA_04_Alimento/ingredientes.csv` — 30 registros, columnas: ingrediente_id, precio_kg, proteina_pct, max_fraccion.
- `GA_05_Elitismo/clientes.csv` — 150 registros, columnas: cliente_id, x_km, y_km.
- `PSO_01_Supermercado/productos.csv` — 180 registros, columnas: producto_id, precio_mxn, min_unidades, max_unidades, stock.
- `PSO_02_Cafe/granos.csv` — 20 registros, columnas: grano_id, precio_kg, intensidad_0_10, acidez_0_10, aroma_0_10, max_fraccion.
- `PSO_03_Cafeterias/zonas.csv` — 350 registros, columnas: zona_id, x_km, y_km, clientes_estimados.
- `PSO_03_Cafeterias/zonas_prohibidas.csv` — 5 registros, columnas: centro_x_km, centro_y_km, radio_km.
- `PSO_04_Presupuesto/categorias.csv` — 20 registros, columnas: categoria, gasto_min_mxn, gasto_max_mxn, gasto_deseado_mxn, prioridad.
- `PSO_05_Entregas/pedidos.csv` — 160 registros, columnas: pedido_id, x_km, y_km, peso_kg.
- `PSO_05_Entregas/vehiculos.csv` — 12 registros, columnas: vehiculo_id, capacidad_kg, costo_km_mxn.

## Parámetros de los ejercicios
- GA 1.1: depósito (0,0), 100 clientes.
- GA 1.2: capacidad 1000 kg, stock máximo por producto.
- GA 1.3: 50 empleados, 28 días, 3 turnos. Turnos: `mañana`, `tarde`, `noche`.
  La demanda es exógena (84 registros) y existe al menos un calendario factible
  que cumple disponibilidad, máximo de un turno diario y máximo mensual.
- GA 1.4: 30 ingredientes, proteína mínima 20%, proporciones que suman 1.
- GA 1.5: depósito (0,0), 150 clientes.
- PSO 2.1: 180 productos, límites mínimos, máximos y stock.
- PSO 2.2: 20 granos, intensidad objetivo 7, acidez objetivo 4.
- PSO 2.3: 350 zonas, 10 cafeterías a ubicar; área sugerida 0–50 km en ambos ejes;
  5 zonas circulares prohibidas.
- PSO 2.4: presupuesto 45000 MXN, 20 categorías.
- PSO 2.5: 160 pedidos, 12 vehículos; depósito (0,0).

## Consideraciones
Los registros son sintéticos, no observaciones reales. Los valores ilustrativos
del documento (primeras filas de sus tablas) pueden diferir de estos CSV.
Se verificó la factibilidad de los turnos mediante programación entera.
El cumplimiento de restricciones depende de la solución que encuentre cada algoritmo.
En GA 1.2 y PSO 2.5 una penalización finita no garantiza factibilidad: reportar
explícitamente la mejor solución factible.
