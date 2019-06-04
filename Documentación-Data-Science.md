# Data Science

## Análisis de Datos

### Calidad de los datos (QA).
Un  análisis o plan QA (Quality Assurance) es un plan con el que se persigue el "aseguramiento de la calidad".
Este término puede ser aplicado tanto al ciclo de desarrollo de una aplicación o software como a los pasos necesarios para tratar un DataSet y que los datos tengan la calidad suficiente. En el caso de nuestro proyecto realizamos estos pasos de QA para poder crear modelos de predicción.

Un Data Quality Manager por norma general suele exigir los siguientes atributos de un conjunto de datos:
- Completitud.
- Validez.
- Unacidad.
- Integridad.
- Precisión.
- Coherencia.
- Confiabilidad

En el proyecto los datasets se tratan según la necesidad del mismo. En el fichero de documentación sobre Análisi de Datos se tratan los siguientes aspectos del dataset:
- **Duplicados**.  
En este paso se verifica que no haya datos que esten repetidos y deban ser unicos (como Primary Keys en BD relacionales). Además se revisará si hay columnas que tengan un alto numero de duplicados, ya que esto nunca nos aportará mucha información y solo hará que el conjunto de datos sea más dificil de manejar.  
- **Valores Inexistentes**.  
- **Valores Extremos (Outliers)**.  
Son aquellos valores que tienen un score 'Z' mayor de tres, es decir, que se alejan 3 veces o más de la desviación standard de la media  
### Distribución de Variables.
Es importante comprobar que las variables siguen una distribución normal, ya que muchos algoritmos de regresión asumen que la distribución de las mismas lo es.

En estadística y probabilidad se llama distribución normal o distribución de Gauss a una de las distribuciones de probabilidad de variable continua que con más frecuencia aparece.
Esta distribución también es importante por su relación con la estimación por mínimos cuadrados. Algunos ejemplos de variables asociadas a fenómenos naturales que siguen el modelo normal son:
- Estatura de personas.
- El efecto de un fármaco.
- El cociente intelectual en un grupo de personas.

![distribucion_gauss](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Normal_distribution_pdf.png/325px-Normal_distribution_pdf.png)  
En esta gráfica, la linea verde representaría la distribución normal estándar.

Para implementar los modelos de regresión, en el proyecto se comprueban las variables lineales y categóricas.  

### Comparaciones.
Para finalizar el análisis compararemos los distintos registros por variables. Esto nos ayudará a ver las diferencias entre unos resultados y otros. Para ello en el proyecto se han agrupado variables y se han comparado por su media y se han comparado las tendencias temporales

#### Enlace a Documentos:
- [Análisis Exploratorio de Datos](https://github.com/AC-SweetShop/Repo-TFG/blob/master/DATA%20SCIENCE/DS-004:%20Analisis%20Exploratorio%20de%20Datos/DS-004%20Analisis%20Exploratorio%20de%20Datos.ipynb)  
## Visualización de Datos

### Librerías de Visualización.
Las librerías utilizadas para la visualización de datos en el proyecto son:
- Matplotlib.
- BokehJS.
- Cartopy.
- Seaborn.  

#### Enlace a Documentos:
- [Visualización Básica de Datos](https://github.com/AC-SweetShop/Repo-TFG/blob/master/DATA%20SCIENCE/DS-003:Visualizaci%C3%B3n%20de%20datos%20en%20Python/DS-003.1.ipynb)  
- [Visualización Avanzada de Datos](https://github.com/AC-SweetShop/Repo-TFG/blob/master/DATA%20SCIENCE/DS-003:Visualizaci%C3%B3n%20de%20datos%20en%20Python/DS-003.2.ipynb)

