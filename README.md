# 🇧🇷 Análisis de Siniestralidad Vial: Brasil

Este proyecto realiza un estudio interactivo y visual sobre los accidentes de tránsito en Brasil, cruzando datos de siniestralidad con variables demográficas y geográficas por estado y ciudad.

## 🎯 Objetivos del Proyecto
* **Mapeo Interactivo**: Visualización geográfica de accidentes por ciudad con filtros dinámicos.
* **Análisis Estadístico**: Relación entre el volumen de población y la tasa de mortalidad (escala logarítmica).
* **Patrones Temporales**: Identificación de horas críticas de accidentalidad en las principales ciudades.
* **Causalidad**: Clasificación de los siniestros según el tipo de accidente y causas principales.

## 🛠️ Tecnologías y Librerías
El análisis está desarrollado íntegramente en **R** utilizando el ecosistema de RMarkdown. Las librerías necesarias son:

* `ggplot2`: Visualización de datos estática.
* `dplyr`: Manipulación y limpieza de datos.
* `plotly`: Gráficos interactivos.
* `crosstalk`: Filtros cruzados entre widgets y mapas.
* `lubridate`: Manejo de formatos de fecha y hora.
* `bs4Dash`: Componentes de interfaz avanzada.

## 📂 Estructura del Repositorio
* `alex_r.Rmd`: Script principal con el análisis y visualizaciones.
* `combinacionene.csv`: Dataset con los registros de accidentes.
* `.gitignore`: Archivos excluidos del control de versiones.

## 🚀 Cómo ejecutarlo
1. Clona este repositorio o descarga los archivos.
2. Asegúrate de tener el archivo `combinacionene.csv` en la misma carpeta que el `.Rmd`.
3. Abre `alex_r.Rmd` en RStudio e instala las librerías faltantes:
   ```r
   install.packages(c("ggplot2", "dplyr", "plotly", "crosstalk", "lubridate", "bs4Dash"))