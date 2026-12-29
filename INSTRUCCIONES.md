# Instructivo de ejecución y consulta

Este documento explica cómo reproducir el trabajo integrador de análisis de horas de fabricación desde una cuenta diferente a la del autor.

## 1. Descargar los archivos desde GitHub

1. Iniciar sesión en GitHub con la cuenta a la que se concedió acceso al repositorio privado.
2. Abrir el repositorio y seleccionar **Code → Download ZIP**.
3. Descomprimir el archivo ZIP en una carpeta de la computadora.

También es posible descargar cada archivo por separado. Se recomienda conservar los nombres originales.

## 2. Ejecutar el análisis en Google Colab

1. Ingresar a [Google Colab](https://colab.research.google.com/) con una cuenta de Google.
2. Seleccionar **Archivo → Subir notebook** (o la pestaña **Subir** de la pantalla de apertura).
3. Seleccionar el archivo [Analisis_Horas_Fabricacion.ipynb](notebooks/Analisis_Horas_Fabricacion.ipynb), ubicado en la carpeta `notebooks` descargada.
4. En el índice lateral izquierdo del notebook, seleccionar **2.2. Carga del dataset**. En la primera celda de código de ese apartado, verificar que la modalidad de carga esté configurada de la siguiente manera:

   ```python
   modo_carga = "manual"
   ```

5. Seleccionar **Entorno de ejecución → Ejecutar todo**.
6. Cuando se ejecute el apartado **2.2. Carga del dataset**, aparecerá el botón para seleccionar archivos (si el Excel aún no está cargado en la sesión). Cargar el Excel original [1-11-25 a 14-12-26.xlsx](data/raw/1-11-25%20a%2014-12-26.xlsx), ubicado en `data/raw`. El nombre debe coincidir exactamente con el indicado en el código.
7. Esperar a que finalice la ejecución. No es necesario conectar Google Drive ni modificar el código de análisis.

## 3. Verificar los resultados

En la sección de exportación del dataset (2.6.6) deben aparecer los siguientes resultados:

```text
Dataset exportado correctamente.
Ubicación: /content/registro_horas_limpio.csv
Registros: 42789
Columnas: 20
```

En el apartado **4.3. Interpretación de los indicadores**, y en la tabla de resultados inmediatamente anterior, verificar los siguientes valores:

| Indicador | Valor |
| --- | ---: |
| Total de horas imputadas | 282.168,53 HH |
| Porcentaje de retrabajo | 10,10 % |
| Porcentaje de pérdidas | 9,67 % |

El notebook genera cinco gráficos de análisis exploratorio en el apartado **3**. Las conclusiones se encuentran en **3.6. Conclusiones generales**.

Para descargar el CSV generado, abrir el panel **Archivos** (icono de carpeta) de Colab, buscar `registro_horas_limpio.csv` y seleccionar **Descargar** desde su menú. Este archivo se encuentra en el almacenamiento temporal de Colab; conviene descargarlo antes de desconectar la sesión.

En el repositorio también se incluye una copia del [CSV procesado](data/processed/registro_horas_limpio.csv), por lo que no es necesario volver a generarlo para consultar el dashboard.

## 4. Abrir el dashboard en Power BI

1. Abrir [Power BI Desktop](https://www.microsoft.com/es-es/power-platform/products/power-bi/desktop) en Windows.
2. Abrir el archivo [Trabajo Final Integrador_ Herramientas básicas para el Análisis de Datos.pbix](dashboard/Trabajo%20Final%20Integrador_%20Herramientas%20b%C3%A1sicas%20para%20el%20An%C3%A1lisis%20de%20Datos.pbix), ubicado en la carpeta `dashboard`.
3. Consultar los gráficos e indicadores mediante los filtros de fecha, centro operativo, operación, tipo de hora y turno.

Los datos ya están importados dentro del archivo PBIX. Para consultar el dashboard no es necesario actualizar los datos ni volver a ejecutar el notebook.

### Actualización opcional de los datos

Si se desea actualizar el dashboard con el CSV:

1. En Power BI Desktop, ingresar en **Inicio → Transformar datos → Configuración de origen de datos**.
2. Seleccionar el origen CSV y utilizar **Cambiar origen** (si fuera necesario, editar el paso Origen en Power Query).
3. Indicar la ubicación local de `registro_horas_limpio.csv`, dentro de la carpeta `data/processed`, o la ubicación del CSV recién generado.
4. Aplicar los cambios y actualizar los datos. El archivo utiliza punto y coma como separador de columnas y coma como separador decimal.

Sin filtros, los indicadores deben coincidir con los valores del apartado 3 (el total de horas puede visualizarse redondeado a 282.169 HH).

## 5. Acceso a la información

El repositorio es privado y contiene información interna de la empresa. Su acceso se limita a las personas autorizadas para la evaluación académica.
