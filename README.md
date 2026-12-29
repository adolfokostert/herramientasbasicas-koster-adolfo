# Análisis de horas de fabricación

**Autor:** Adolfo Köster  
**Curso:** Herramientas básicas para el Análisis de Datos  
**Cohorte:** 2026

## Objetivo

Analizar la distribución de las horas imputadas en una empresa dedicada a la fabricación de transformadores, identificando los centros operativos y las operaciones que concentran mayores recursos, la evolución mensual de las horas y la participación de las pérdidas y los retrabajos.

## Dataset

Se utilizó un registro interno de horas de fabricación correspondiente al período comprendido entre el 1 de noviembre de 2025 y el 30 de noviembre de 2026. El archivo original contiene 44.218 registros. Después de la limpieza y el filtrado temporal, quedaron 42.789 registros y 20 columnas.

- [Dataset original (Excel)](data/raw/1-11-25%20a%2014-12-26.xlsx)
- [Dataset procesado (CSV)](data/processed/registro_horas_limpio.csv)

## Metodología

En Google Colab se utilizaron Python y pandas para importar los datos, evaluar tipos de variables, valores nulos, duplicados y valores atípicos, estandarizar fechas y horas, clasificar los tipos de hora y asignar las operaciones a centros operativos.

Mediante Matplotlib y Seaborn se elaboraron visualizaciones de distribución de horas, Pareto de operaciones, evolución mensual y tiempos transcurridos observados. Los datos procesados se exportaron a CSV y se importaron en Power BI.

## Resultados principales

- Total de horas imputadas: 282.168,53 HH.
- Porcentaje de retrabajo: 10,10 %.
- Porcentaje de pérdidas: 9,67 %.
- CO1 y CO5 se encuentran entre los centros operativos con mayor cantidad de horas.

El dashboard incorpora cinco gráficos, tres indicadores y filtros interactivos por fecha, centro operativo, operación, tipo de hora y turno.

Las pérdidas y el aprendizaje no tienen un centro operativo asignado. Los lead times observados pueden corresponder a procesos incompletos debido al período seleccionado. Los indicadores no representan una comparación contra metas de referencia.

## Archivos y reproducción

- [Notebook de Python](notebooks/Analisis_Horas_Fabricacion.ipynb): abrir en Google Colab, ejecutar todas las celdas en modalidad manual y cargar el Excel original.
- [Dashboard de Power BI](dashboard/Trabajo%20Final%20Integrador_%20Herramientas%20b%C3%A1sicas%20para%20el%20An%C3%A1lisis%20de%20Datos.pbix): abrir en Power BI Desktop. Para actualizar los datos, configurar la ruta local del CSV procesado (separador punto y coma y decimal coma).

El repositorio es privado debido a la naturaleza interna de la información.

## Referencias técnicas

- [pandas](https://pandas.pydata.org/docs/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [Power BI](https://learn.microsoft.com/es-es/power-bi/)
