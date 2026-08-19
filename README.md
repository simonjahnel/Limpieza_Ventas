# Limpieza_Ventas
"Pipeline de Data Wrangling en Python (Pandas) para la detección de anomalías, purga de duplicados operacionales e imputación estadística de nulos en un historial de facturación web."




##  Objetivo: Actúa como un proceso automatizado de curación de datos (*Data Cleansing*) para remover el ruido informático (duplicados, texto roto, formatos de fecha mezclados y nulos) de un sistema de facturación defectuoso.

## 📊 Dataset: Archivo plano local (`ventas_sucias.csv`) generado automáticamente con NumPy para emular anomalías crudas de sistemas.

##  Tecnologías
`Python` | `Pandas` | `Jupyter Notebook`

## Auditoría Integrada (Antes vs Después)
* **Duplicados:** Remueve IDs repetidos (`drop_duplicates`) para no inflar la facturación.
* **Texto Sucio:** Elimina espacios en blanco locos y unifica mayúsculas mediante `.str.strip()`.
* **Dinero Corrupto:** Vuela símbolos de pesos (`$`), palabras (`ars`) y limpia puntos de miles.
* **Nulos Financieros:** Rellena celdas vacías imputando estadísticamente la **Mediana de Precios**.
* **Fechas Mixtas:** Estandariza formatos con barras y guiones al estándar universal `YYYY-MM-DD`.

##  Estructura
* `data/` (Directorio de almacenamiento de origen y resultado pulido)
* `analisis.ipynb` (Cuaderno interactivo con las fases de auditoría impresas en pantalla)
