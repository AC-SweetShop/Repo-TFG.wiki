# Machine Learning.
## Regresión Lineal.

Más conocido como  Ordinary Least Squares Regression (en español regresión de mínimos cuadrados ordinarios)es un algoritmo de inteligencia artificial supervisada que nos permite pronosticar valores numéricos a partir de una o más causas (variables independientes), las cuales pueden ser por ejemplo el tiempo, precios, economía etc…
La primera forma de regresión lineal documentada fue el método de los mínimos cuadrados que fue publicada por Legendre en 1805, Gauss publicó un trabajo en donde desarrollaba de manera más profunda el método de los mínimos cuadrados,​ y en dónde se incluía una versión del teorema de Gauss-Márkov.  
El término regresión se utilizó por primera vez en el estudio de variables antropométricas: al comparar la estatura de padres e hijos, donde resultó que los hijos cuyos padres tenían una estatura muy superior al valor medio, tendían a igualarse a éste, mientras que aquellos cuyos padres eran muy bajos tendían a reducir su diferencia respecto a la estatura media; es decir, "regresaban" al promedio.​ La constatación empírica de esta propiedad se vio reforzada más tarde con la justificación teórica de ese fenómeno.  
El término lineal se emplea para distinguirlo del resto de técnicas de regresión, que emplean modelos basados en cualquier clase de función matemática. Los modelos lineales son una explicación simplificada de la realidad, mucho más ágiles y con un soporte teórico mucho más extenso por parte de la matemática y la estadística.  
Teóricamente, el modelo lineal se puede definir como:  

![ecuacion_lineal_simple](https://wikimedia.org/api/rest_v1/media/math/render/svg/604ec4765565e5860d9642d5a1c83c21b2975fbe)  

Según la cantidad de variables independientes que se desean contrastar estaremos ante un modelo de regresión lineal simple o múltiple.  
La ecuación mostrada anteriormente pertenecería a la regresión lineal simple. La regresión lineal múltiple viene definida por la siguiente ecuación:  

![ecuacion_lineal_multiple](https://wikimedia.org/api/rest_v1/media/math/render/svg/d63692303754bc119b2143a6226f2a8b09171bc9)  

#### Enlace a Documentos:
- [Regresión Lineal] (https://github.com/AC-SweetShop/Repo-TFG/blob/master/MACHINE%20LEARNING/ML-002:%20Teoria%20e%20Implementacion%20Regresion%20Lineal./ML-002%20Regresi%C3%B3n%20Lineal.ipynb)

## Regresión Logística.

Si la regresión lineal se encarga de predecir variables cuantitativas, la regresión logística tiene como salida una variable cualitativa, (aquellas variables que pueden adoptar únicamente dos opciones, 0-1,true-false…).
A grandes rasgos podríamos decir que un modelo de regresión logística se encarga de transformar estas variables cualitativas en un número, el cual representa la probabilidad de que esta variable tenga un valor u otro. 
Según Wikipedia, la regresión logística es  un tipo de análisis de regresión utilizado para predecir el resultado de una variable categórica (una variable que puede adoptar un número limitado de categorías) en función de las variables independientes o predictoras.  
Al tener posibles valores binomiales, la regresión logística acepta variables de la siguiente forma:  

![ecuacion_logistica_variables](https://wikimedia.org/api/rest_v1/media/math/render/svg/ad7cc93a4c9b57616659754915a2f266b5809ad1)

donde los números de ensayos Bernoulli ni son conocidos y las probabilidades de éxito pi son desconocidas. Un ejemplo de esta distribución es el porcentaje de semillas (pi) que germinan después de que ni son plantadas.

El modelo es entonces obtenido a base de lo que cada ensayo (valor de i) y el conjunto de variables explicativas/independientes puedan informar acerca de la probabilidad final. Estas variables explicativas pueden pensarse como un vector Xi k-dimensional y el modelo toma entonces la forma:  

![ecuacion_logistica_modelo](https://wikimedia.org/api/rest_v1/media/math/render/svg/e10e32e9637672aebefe01dfb16c23af00d86f76)  

#### Enlace a documentos:
- [Regresión Logística](https://github.com/AC-SweetShop/Repo-TFG/blob/master/MACHINE%20LEARNING/ML-006%20Regresi%C3%B3n%20log%C3%ADstica/ML-006%20Regresi%C3%B3n%20log%C3%ADstica.ipynb)

## Futuros añadidos.
### K vecinos más próximos.
### Clasificador Naive Bayes.
### Árboles de Decisión
