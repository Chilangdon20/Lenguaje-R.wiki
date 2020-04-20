# Medidas de dispersión


El objetivo del estudio de los parámetros estadísticos es obtener información resumida del conjunto de datos en los que estamos interesados. Ya hemos resumido nuestros datos en un número, por ejemplo la media. Pero ¿es representativo ese valor?

Comencemos con un ejemplo.

*"Supongamos que dos alumnos han realizado cinco exámenes cada uno. Para evaluarlos elegimos hacer la media de las cinco notas que han obtenido.*

Las notas han sido:

ALUMNO 1: 4, 5, 5, 5, 6. Media = 5

ALUMNO 2: 1, 2, 5, 8, 9. Media = 5

Si vemos los dos tendrían la misma nota, lo que nos haría pensar que los dos alumnos son similares, pero si observamos sus notas hay una gran diferencia entre ambos. El alumno 1 tiene unas notas muy homogéneas, muy próximas a la media mientras que el segundo tiene unos resultados muy dispares." 

Para poder analizar bien sus resultados necesitaríamos otro parámetro que nos mida esa variabilidad. Estamos hablando de las medidas de dispersión.

Las medidas de dispersión son parámetros estadísticos que nos informan sobre la variabilidad de los datos, es decir, si la distribución de los datos es más o menos homogénea y por tanto nos dan una medida sobre la representatividad de los parámetros de centralización (moda, mediana o media)

Como en los parámetros de centralización y de posición existen varios para medir la dispersión. Los principales son:

# RANGO O RECORRIDO

Es la diferencia entre el mayor valor de los datos y el menor.

Re = Max {xi} - Min {xi}

La principal ventaja del rango es su fácil cálculo aunque su valor es poco significativo, ya que sólo tiene en cuenta los dos valores extremos.

# RANGO O RECORRIDO INTERCUATÍLICO

Es la diferencia entre el tercer cuartil y el primero, el rango donde se encuentra el 50% central de los datos.

RI = Q3 - Q1

En ocasiones también se suele usar como valor la mitad del rango intercuartílico, hablando en esta caso de recorrido semi-intercuartil.

Estas dos primeras medidas de dispersión se suelen utilizar cuando el cálculo de la media no es posible o ésta no es significativa (ver medidas de centralización)
Las siguientes medidas que vamos a analizar se basan en medir la diferencia de los datos con la media.

# DESVIACIÓN MEDIA

La desviación media es la media de la distancia de los valores de los datos (en valor absoluto) a la media.
El uso del valor absoluto es para evitar que se anulen distancias negativas con distancias positivas, lo que daría como resultado que la desviación media sea cero para cualquier distribución de datos.




# VARIANZA

Como hemos referido antes para evitar que se anulen diferencias positivas y negativas, en al desviación media se toma valor absoluto. Dado que la función valor absoluto no tiene unas buenas propiedades matemáticas (por ejemplo, no es derivable) otra manera de transformar los valores negativos en positivos es elevando al cuadrado.
Por tanto, la varianza va a ser la media del cuadrado de la distancia de los valores de los datos a la media.



Para el cálculo se suele aplicar la expresión:



# DESVIACIÓN TÍPICA

Definimos la desviación típica como la raíz cuadrada de la varianza. 



o, usando la otra expresión:



El hecho de realizar la raíz cuadrada tiene por objetivo que la medida de dispersión esté expresada en la misma unidad que la variable.

# COEFICIENTE DE VARIACIÓN (DE PEARSON)

Dado que la desviación típica es una medida que está expresada en las mismas unidades que la variable, si queremos comparar dispersiones a escalas distintas necesitamos un parámetro adimensional. En estas situaciones usaremos el coeficiente de variación que se expresa tanto de forma decimal como en tanto por ciento, y nos expresaría la desviación típica como porcentaje con respecto a la media.