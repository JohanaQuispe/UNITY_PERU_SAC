<div align="center">

# 📦 Unity Perú SAC
### Solución de Inteligencia de Negocios y Big Data para el almacén de componentes tecnológicos

![SQL Server](https://img.shields.io/badge/SQL%20Server-Datamart%20en%20estrella-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Python](https://img.shields.io/badge/Python-ETL%20v2.0-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Big Data](https://img.shields.io/badge/Big%20Data-Volumen%20%C2%B7%20Variedad%20%C2%B7%20Escalamiento-6f42c1?style=for-the-badge)
![Versión](https://img.shields.io/badge/versi%C3%B3n-v1.0-2ea44f?style=for-the-badge)

**Base de Datos Avanzadas y Big Data · 2026-2 · UPN**

[🧩 Arquitectura](#-arquitectura) · [🌊 Big Data](#-big-data-en-el-proyecto) · [📊 Resultados](#-resultados-del-proyecto) · [🚀 Cómo ejecutarlo](#-cómo-ejecutarlo) · [📁 Estructura](#-estructura-del-repositorio) · [👥 Equipo](#-equipo)

</div>

---

## 🎯 Sobre el proyecto

Solución de **BI y Big Data** para el almacén de componentes tecnológicos de **Unity Perú SAC**. Integra un **datamart en estrella** (metodología Kimball) en SQL Server, un **ETL en Python con control de calidad** y un **dashboard en Power BI**, además de un análisis de cómo escala la solución cuando crece el volumen y la variedad de los datos.

> 🔒 Los datos son simulados y anonimizados por confidencialidad, inspirados en el proceso real del almacén.

| 🗄️ Datamart | 🐍 ETL | 📈 Dashboard | 🌊 Big Data |
| :---: | :---: | :---: | :---: |
| Modelo en estrella en **SQL Server** | **Python** con validación de calidad de datos | **Power BI** con medidas DAX | Volumen, variedad y **escalamiento** |

## 🧩 Arquitectura

```mermaid
flowchart LR
    A[(Base operacional<br/>SQL Server)] --> D
    B[📄 Plan de demanda<br/>Excel] --> D
    C[📡 Sensores y conteos<br/>TXT] --> D
    D{{🐍 ETL Python<br/>control de calidad}} --> E[(⭐ Datamart<br/>en estrella)]
    E --> F[📊 Dashboard<br/>Power BI]
    E -.->|escalamiento| G[⚡ Spark / Databricks<br/>siguiente etapa]
```

## 🌊 Big Data en el proyecto

¿Por qué esta solución necesita un enfoque Big Data?

| Dimensión | En este proyecto |
| :-- | :-- |
| 📈 **Volumen** | **5,348** movimientos de almacén y **25,824** lecturas de sensores ambientales; los scripts de [`analisis/`](analisis) prueban el escalamiento a volúmenes mayores |
| 🔀 **Variedad** | Datos estructurados (SQL Server, Excel) y semiestructurados (archivos TXT de sensores y conteos cíclicos) |
| ✅ **Veracidad** | ETL con control de calidad: **0** registros rechazados, **100 %** de completitud |
| 💡 **Valor** | KPIs de inventario para decidir sobre stock, rotación e inversión retenida |

⚡ **Siguiente etapa:** procesar el volumen escalado con **Apache Spark en Databricks**.

## 📊 Resultados del proyecto

| Indicador | Valor | Meta | Estado |
| :-- | :-: | :-: | :-: |
| Movimientos cargados | **5,348** | — | ✅ |
| Registros rechazados | **0** | 0 | ✅ |
| Completitud | **100 %** | ≥ 98 % | ✅ |
| Tiempo de permanencia (TPP) | **3.87 días** | ≤ 45 días | ✅ |
| Rotación de existencias | **0.98** | 0.95 – 1.05 | ✅ |
| Cumplimiento del plan | **+0.77 % / −0.75 %** | ±10 % | ✅ |
| Componentes sobre stock mínimo | **24 de 24** | 100 % | ✅ |
| Exactitud de conteos | **96.55 %** | ≥ 95 % | ✅ |
| Anomalías ambientales | **297 de 25,824 (1.15 %)** | ≤ 2 % | ✅ |
| Inversión retenida | **S/ 812,060** | — | 💰 |

## 🚀 Cómo ejecutarlo

> 📖 La guía completa está en [`REPLICACION.md`](REPLICACION.md).

1. 🗃️ Ejecutar `scripts/01`, `scripts/02` y `scripts/03` en **SQL Server**, en ese orden.
2. 🔑 Definir las variables de entorno `OLTP_URL` y `DM_URL`.
3. ⚙️ Ejecutar el ETL:
   ```bash
   pip install -r etl/requirements.txt
   python etl/etl_almacen_unity.py
   ```
4. 📊 Abrir `powerbi/Dashboard_Almacen_BI.pbix` en **Power BI**.

## 📁 Estructura del repositorio

| Carpeta | Qué contiene |
| :-- | :-- |
| 🗃️ [`scripts/`](scripts) | Scripts SQL: 01 base operacional, 02 datos, 03 datamart |
| ⚙️ [`etl/`](etl) | `etl_almacen_unity.py` (ETL v2.0) y `requirements.txt` |
| 📂 [`datos/`](datos) | Plan de demanda (Excel), sensores (TXT) y conteos cíclicos (TXT) |
| 🧾 [`logs/`](logs) | Log de la corrida verificada (evidencia de calidad) |
| 📊 [`powerbi/`](powerbi) | Medidas DAX, guía del tablero y respaldo del datamart en CSV |
| 🖼️ [`evidencias/`](evidencias) | Figuras del informe y capturas del dashboard |
| 🔍 [`analisis/`](analisis) | Scripts de verificación de KPI y de escalamiento |
| 📚 [`docs/`](docs) | Informe, presentación y guion de defensa |

## 📦 Entregables

| Entregable | Ubicación |
| :-- | :-- |
| 📝 Informe del proyecto | [`docs/Informe_Proyecto_BI_UnityPeru.docx`](docs/Informe_Proyecto_BI_UnityPeru.docx) |
| 🎤 Presentación (5 min) | [`docs/Presentacion_BI.pptx`](docs/Presentacion_BI.pptx) |
| 🔁 Procedimiento de replicación | [`REPLICACION.md`](REPLICACION.md) |
| 🎬 Guion de la demostración (10 min) | [`REPLICACION.md`](REPLICACION.md), sección 8 |
| 📈 Dashboard construido | [`powerbi/Dashboard_Almacen_BI.pbix`](powerbi/Dashboard_Almacen_BI.pbix) |

## 👥 Equipo

| Integrante | Participación |
| :-- | :-: |
| Quispe Ruiz, Johana Carolina | 100 % |
| Sotelo Espinoza, Leoneld Mathias | 100 % |
| Montalvo Abrego, Camila Nadine | 100 % |
| Arroyo Julca, Mishell Alexandra Belen | 100 % |
| Cordova Paz, Diego Jason | 100 % |

🎓 **Docente:** Víctor Isaac Chávez Bardales · **NRC:** 26055

---

<div align="center">

Hecho con ☕ y datos · Versión evaluada

</div>
