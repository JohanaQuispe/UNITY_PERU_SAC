# 📊 Big Data · Unity Perú SAC

Solución integral para el procesamiento y análisis de datos del almacén en **Databricks**, basada en **Apache Spark (PySpark)** y tablas **Delta** administradas con **Unity Catalog**. El proyecto incluye generación de datos sintéticos, análisis exploratorio, experimentos de rendimiento, consolidación de resultados y análisis de indicadores mediante Genie.

## 📄 Documentos de análisis

- [Análisis exploratorio (EDA)](https://drive.google.com/file/d/16LR54wGKNMq8K5QhS_6Ienh2fqmFvvu4/view?usp=sharing)
- [Análisis de los cinco experimentos (01_BD_EXP)](https://drive.google.com/file/d/1vbKU0BQuOBMvJ1hP08HkKLV0x2k9HF_F/view?usp=sharing)
- [Análisis completo del almacén (02_BD_ANALISIS)](https://drive.google.com/file/d/1f_lAP4kW906FboVQV0LOFEREcKFSr9lI/view?usp=sharing)

## 🗂️ Contenido

```
analisis/bigdata/
├── README.md
├── notebooks/       Notebooks de Databricks, organizados por orden de ejecución
├── resultados/      Archivos JSON y CSV exportados desde el Volume
│   ├── ORIGINAL/    Fuente de datos originales
│   └── TOTAL/       Fuente de datos originales y sintéticos
├── graficos/        Gráficos generados por el notebook 08
    ├── EXP-BD-01/
    ├── EXP-BD-02/
    ├── EXP-BD-03/
    ├── EXP-BD-04/
    └── EXP-BD-05/
```

Los documentos PDF de análisis están disponibles mediante los enlaces anteriores y no se incluyen en el repositorio.

## ⚙️ Requisitos

- Workspace de Databricks con Unity Catalog.
- Catálogo `workspace` y esquema `bigdata_experiments`.
- Volume `datos_experimentos` con los siguientes archivos originales:
  - `Fact_Movimiento.csv` (separador `;`, 5,348 registros)
  - `Dim_Producto.csv` (separador `;`, 24 registros)
  - `Dim_TipoMovimiento.csv` (separador `;`, 11 registros)
  - `Sensores_Almacen_2026.txt` (separador `,`, 25,824 registros)
- Compute Serverless.
- Apache Spark 4.2.0, según la versión registrada en los archivos JSON.

## 🏗️ Arquitectura

| Capa | Tabla | Estado | Contenido |
|---|---|---|---|
| Silver | `silver_movimientos` | Creada y verificada (5,348 filas) | Movimientos asociados con dimensiones |
| Silver sintética | `silver_movimientos_sinteticos` | Creada y verificada (10,000 filas) | Remuestreo de datos Silver con fechas desplazadas 12 meses |
| Silver total | `silver_movimientos_total` | Creada y verificada (15,348 filas) | Datos originales y sintéticos, con columna `origen` |
| Resultados | `resultados_experimentos` | Creada | Un registro por escenario de cada experimento |

## ▶️ Orden de ejecución

| # | Notebook | Función | Estado |
|---|---|---|---|
| 00 | `00_Verificar_Datos` | Verifica los datos originales y construye `silver_movimientos` | Ejecutado |
| 01 | `01_Generacion_Datos_Sinteticos` | Genera 10,000 registros sintéticos y las tablas `_sinteticos` y `_total` | Ejecutado |
| 02 | `02_Config_Utilidades` | Contiene código compartido y se carga mediante `%run` | Ejecución no independiente |
| 03 | `03_EXP-BD-01_Formatos_Persistencia` | Compara CSV, JSON y Parquet | ORIGINAL: pendiente de corrida final. TOTAL: ejecutado |
| 04 | `04_EXP-BD-02_Transformaciones_Silver` | Compara Python UDF, Spark SQL y API nativa | Ejecutado con ambas fuentes |
| 05 | `05_EXP-BD-03_Particionado_Cache` | Compara sin particionar, pruning y caché | Ejecutado con ambas fuentes |
| 06 | `06_EXP-BD-04_Escalamiento` | Evalúa las escalas x1, x10, x50 y x100 | Ejecutado con ambas fuentes |
| 07 | `07_EXP-BD-05_Shuffle_Joins` | Compara SortMergeJoin y BroadcastHashJoin con distintas particiones | Ejecutado con ambas fuentes |
| 08 | `08_Consolidar_Resultados` | Construye la tabla resumen y genera los gráficos | Ejecutado; repetir al final con cada fuente |

Los notebooks 03 a 08 tienen dos parámetros configurables en su primera celda:

- `FUENTE`: `ORIGINAL`, `TOTAL` o `SINTETICO`.
- `MODO_RAPIDO`: `True` permite una ejecución rápida con pocas repeticiones; `False` ejecuta la corrida final.

Cada corrida guarda un archivo `EXP-BD-0X_<FUENTE>_<modo>.json` en el directorio `resultados/` del Volume. El notebook 08 consolida estos resultados.

## 📈 Resultados

Los valores siguientes corresponden a los archivos JSON de ejecución y están redondeados para facilitar su lectura.

| Experimento | Comparación | ORIGINAL | TOTAL |
|---|---|---|---|
| EXP-BD-01 | Parquet vs CSV (speedup de lectura) | 1.68x | 2.02x |
| EXP-BD-02 | Spark SQL vs Python UDF (speedup) | 2.74x | 4.82x |
| EXP-BD-02 | API nativa vs Python UDF (speedup) | 2.19x | 3.97x |
| EXP-BD-03 | Pruning + caché vs CSV sin partición (speedup) | 1.36x | 1.86x |
| EXP-BD-04 | Throughput en x100 (registros/s) | 2.81 millones | 3.43 millones |
| EXP-BD-05 | BroadcastHashJoin vs SortMergeJoin (speedup) | 1.29x | 1.46x |

<<<<<<< HEAD
El experimento EXP-BD-04 no presenta speedup. El resultado se interpreta a partir del tiempo y el throughput: el tiempo mediano se mantiene aproximadamente entre 1,000 y 1,450 ms al pasar de x1 a x100.
=======
EXP-BD-04 no tiene speedup. Su resultado se lee en tiempo y throughput: el tiempo mediano se mantiene entre 1,000 y 1,450 ms al pasar de x1 a x100.
>>>>>>> 0a15a4fef9c2b365495fb4290ec3743f340e0158
