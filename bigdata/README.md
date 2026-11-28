# Big Data · Unity Perú SAC

Solución de procesamiento y análisis de datos del almacén en **Databricks** con **Apache Spark (PySpark)**, con tablas Delta en **Unity Catalog**. Incluye generación de datos sintéticos, análisis exploratorio, cinco experimentos de rendimiento, consolidación de resultados y análisis de indicadores con Genie.

## Documentos de análisis
- [Análisis exploratorio (EDA)](https://drive.google.com/file/d/16LR54wGKNMq8K5QhS_6Ienh2fqmFvvu4/view?usp=sharing)
- [01_BD_EXP: análisis de los cinco experimentos](https://drive.google.com/file/d/1vbKU0BQuOBMvJ1hP08HkKLV0x2k9HF_F/view?usp=sharing)
- [02_BD_ANALISIS: análisis completo del almacén](https://drive.google.com/file/d/1f_lAP4kW906FboVQV0LOFEREcKFSr9lI/view?usp=sharing)

## Contenido

```
analisis/bigdata/
├── README.md
├── notebooks/       notebooks de Databricks, en orden de ejecución
├── resultados/      JSON y CSV exportados desde el Volume
│   ├── ORIGINAL/    fuente de datos reales
│   └── TOTAL/       fuente de datos reales + sintéticos
├── graficos/        gráficos generados por el notebook 08
    ├── EXP-BD-01/
    ├── EXP-BD-02/
    ├── EXP-BD-03/
    ├── EXP-BD-04/
    └── EXP-BD-05/
```

Los PDF de análisis se enlazan arriba y no se incluyen en el repo.

## Requisitos

- Workspace de Databricks con Unity Catalog.
- Catálogo `workspace` y schema `bigdata_experiments`.
- Volume `datos_experimentos` con los archivos originales:
  - `Fact_Movimiento.csv` (separador `;`, 5,348 registros)
  - `Dim_Producto.csv` (separador `;`, 24 registros)
  - `Dim_TipoMovimiento.csv` (separador `;`, 11 registros)
  - `Sensores_Almacen_2026.txt` (separador `,`, 25,824 registros)
- Compute: Serverless. Versión de Spark registrada en los JSON: Apache Spark 4.2.0.

## Arquitectura

| Capa | Tabla | Estado | Contenido |
|---|---|---|---|
| Silver | `silver_movimientos` | Creada y verificada (5,348 filas) | Movimientos unidos con dimensiones |
| Silver sintética | `silver_movimientos_sinteticos` | Creada y verificada (10,000 filas) | Remuestreo de Silver con fechas desplazadas 12 meses |
| Silver total | `silver_movimientos_total` | Creada y verificada (15,348 filas) | Originales + sintéticos, con columna `origen` |
| Resultados | `resultados_experimentos` | Creada | Un registro por escenario de cada experimento |

## Orden de ejecución

| # | Notebook | Qué hace | Estado |
|---|---|---|---|
| 00 | `00_Verificar_Datos` | Verifica datos originales y construye `silver_movimientos` | Ejecutado |
| 01 | `01_Generacion_Datos_Sinteticos` | Genera 10,000 sintéticos y las tablas `_sinteticos` y `_total` | Ejecutado |
| 02 | `02_Config_Utilidades` | Código compartido, se carga con `%run` | No se ejecuta solo |
| 03 | `03_EXP-BD-01_Formatos_Persistencia` | CSV vs JSON vs Parquet | ORIGINAL: pendiente de corrida final. TOTAL: ejecutado |
| 04 | `04_EXP-BD-02_Transformaciones_Silver` | Python UDF vs Spark SQL vs API nativa | Ejecutado con ambas fuentes |
| 05 | `05_EXP-BD-03_Particionado_Cache` | Sin particionar vs pruning vs caché | Ejecutado con ambas fuentes |
| 06 | `06_EXP-BD-04_Escalamiento` | Escalas x1, x10, x50, x100 | Ejecutado con ambas fuentes  |
| 07 | `07_EXP-BD-05_Shuffle_Joins` | SortMergeJoin vs BroadcastHashJoin y particiones | Ejecutado con ambas fuentes |
| 08 | `08_Consolidar_Resultados` | Tabla resumen y gráficos | Ejecutado; repetir al final con cada fuente |

Los notebooks 03 a 08 tienen dos parámetros en su primera celda:

- `FUENTE`: `ORIGINAL`, `TOTAL` o `SINTETICO`.
- `MODO_RAPIDO`: `True` verifica que el notebook corre (pocas repeticiones). `False` es la corrida final.

Cada corrida guarda `EXP-BD-0X_<FUENTE>_<modo>.json` en `resultados/` del Volume. El notebook 08 los consolida.

## Resultados

Cifras tomadas de los JSON de ejecución, redondeadas.

| Experimento | Comparación | ORIGINAL | TOTAL |
|---|---|---|---|
| EXP-BD-01 | Parquet vs CSV (speedup de lectura) | 1.68x | 2.02x |
| EXP-BD-02 | Spark SQL vs Python UDF (speedup) | 2.74x | 4.82x |
| EXP-BD-02 | API nativa vs Python UDF (speedup) | 2.19x | 3.97x |
| EXP-BD-03 | Pruning + caché vs CSV sin partición (speedup) | 1.36x | 1.86x |
| EXP-BD-04 | Throughput en x100 (registros/s) | 2.81 millones | 3.43 millones |
| EXP-BD-05 | BroadcastHashJoin vs SortMergeJoin (speedup) | 1.29x | 1.46x |

EXP-BD-04 no tiene speedup. Su resultado se lee en tiempo y throughput: el tiempo mediano se mantiene entre 1,000 y 1,450 ms al pasar de x1 a x100.
