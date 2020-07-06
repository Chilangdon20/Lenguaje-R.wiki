![Prob](https://upload.wikimedia.org/wikipedia/commons/thumb/1/16/Poisson_pmf.svg/360px-Poisson_pmf.svg.png)

# Distribución de Poisson.

## Introducción:

En teoría de probabilidad y estadística, la **distribución de Poisson** es una distribución de probabilidad discreta que expresa, **a partir de una frecuencia de ocurrencia media**, la **probabilidad de que ocurra un determinado número de eventos durante cierto período de tiempo**. Concretamente, se especializa en la probabilidad de ocurrencia de sucesos con probabilidades muy pequeñas, o sucesos «raros».

## Observaciones:

* Se observa la realización de hechos de cierto tipo durante un cierto periodo de tiempo o a lo largo de un espacio de observación

* Los hechos a observar tienen naturaleza aleatoria ; pueden producirse o no de una manera no determinística.

* La probabilidad de que se produzcan un número x de éxitos en un intervalo de amplitud t no depende del origen del intervalo (Aunque, sí de su amplitud)

* La probabilidad de que ocurra un hecho en un intervalo infinitésimo es prácticamente proporcional a la amplitud del intervalo.

* La probabilidad de que se produzcan 2 o más hechos en un intervalo infinitésimo es un infinitésimo de orden superior a dos.

En consecuencia, en un intervalo infinitésimo podrán producirse O ó 1 hecho pero nunca más de uno

* Si en estas circunstancias aleatorizamos de forma que la variable aleatoria X signifique o designe el "número de hechos que se producen en un intervalo de tiempo o de espacio", la variable X se distribuye con una distribución de parámetro l .

# Propiedades.

La función de densidad de probabilidad de la distribución de Poisson es:

![func](https://wikimedia.org/api/rest_v1/media/math/render/svg/ba1568c42ef5417b00f20a4ec76b4410106a8bad)

donde

* **k**:

Es el número de ocurrencias del evento o fenómeno (la función nos da la probabilidad de que el evento suceda precisamente k veces).

* **λ**: 

Es un parámetro positivo que representa el número de veces que se espera que ocurra el fenómeno durante un intervalo dado. Por ejemplo, si el suceso estudiado tiene lugar en promedio 4 veces por minuto y estamos interesados en la probabilidad de que ocurra k veces dentro de un intervalo de 10 minutos, usaremos un modelo de distribución de Poisson con λ = 10×4 = 40.

* **e:**
 
Es la base de los logaritmos naturales (e = 2,71828…)