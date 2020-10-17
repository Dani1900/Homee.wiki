Como ya se ha mencionado con anterioridad, el paralelizar algún programa por medio de la API de OpenMP nos trae grandes ventajas sobre todo en el tiempo que le toma al programa en realizar todo el procesamiento del programa y como se ha visto antes, el aplicar la paralelización básicamente sirve para cualquier tipo de programa, tales como el procesamiento de imágenes o simplemente para la solución de alguna ecuación diferencial. En esta ocasión vamos a utilizar la API de OpenMP para la operación de matrices utilizando diferentes algoritmos.

# Unrolled

Antes de adentrarnos al programa en el que se trabajó esta ocasión, recordar que que los datos de computo son almacenados en la memoria cache y de ahí se almacenan en alguna memoria, si así es requerido. Por lo tanto, se debe hacer un uso eficiente del acceso a la memoria. En el caso de este algoritmo, la idea es reutilizar los datos presentes en la memoria cache, consiste en replicar el bucle más interno en un número determinado de veces.

Una vez dada esta breve introducción respecto a lo que implica el algoritmo de Unrolled, procedemos a dar explicación al programa en el que se trabajó implementando dicho algoritmo.

Mencionar nuevamente que lo que estamos haciendo en este programa es hacer una multiplicación de matrices por medio de hilos y se medirá al final el tiempo de ejecución del programa; por lo tanto como primer paso hay que incluir las librerías estándar de C así como definir el número de threads con los que se trabajara.

![Unrolled1](https://github.com/Dani1900/Homee/blob/main/Unrolled1.PNG?raw=true)

Después se tendrá que declarar las matrices y variables con las que se trabajara en el programa así como el archivo final donde se guardaran los resultados de la multiplicación. Dado que la multiplicación de matrices son de las mismas dimensiones únicamente fue necesario declarar una para realizar la operación y otra (Matriz C) es donde se van a ir almacenando los valores.

![Unrolled2](https://github.com/Dani1900/Homee/blob/main/Unrolled2.PNG?raw=true)

Una vez que tengamos listo cada una de las variables así como las matrices lo siguiente es trabajar ya como tal con todo el procesamiento y lo primero que hay que hacer es llenar la matriz que utilizaremos para multiplicar entre si, se llenara con valores que van del 0 al 99.

![Unrolled3](https://github.com/Dani1900/Homee/blob/main/Unrolled3.PNG?raw=true)

Después de que la matriz este llena lo siguiente es realizar como tal la multiplicación de dicha matriz por ella misma y almacenar los valores en la matriz C que previamente se declaro. Entrando en detalle, tal como podemos ver en la siguiente imagen, esta multiplicación se da por medio de 3 diferentes ciclos for que están anidados que es donde van ir almacenando los valores de las filas*columnas de la multiplicación.

![Unrolled4](https://github.com/Dani1900/Homee/blob/main/Unrolled4.PNG?raw=true)

Como siguiente paso, es establecer el **#pragma omp parallel** que tiene como objetivo ejecutar en cada hilo de forma paralela todo lo que este dentro de el y al mismo tiempo, dentro del **#pragma omo parallel** tenemos un **omp for** que lo que hará es que por medio de los ciclos for declarados almacenara los valores de la matriz C en el archivo txt que se declaro en un principio.

![Unrolled5](https://github.com/Dani1900/Homee/blob/main/Unrolled5.PNG?raw=true)

Por ultimo, se tomara el segundo tiempo y se realizara la operación correspondiente para obtener el tiempo que le tomó al procesador realizar la multiplicación de dos matrices para después cerrar el documento y verificar los resultados que se obtuvieron.

![Unrolled6](https://github.com/Dani1900/Homee/blob/main/Unrolled6.PNG?raw=true)

Matriz Resultante:

![Unrolled7](https://github.com/Dani1900/Homee/blob/main/Unrolled7.PNG?raw=true)

Como podemos observar en la imagen anterior, los valores que se generaron por la multiplicación de matrices es el mismo y esto tiene sentido ya que la matriz va del 0 al 99, de igual forma podemos ver que le tomo 0.0280 segundos al procesador hacer dicha multiplicación utilizando el algoritmo de **Unrolled**.

# Unrolled and Jammed

En el caso de este algo algoritmo puede decirse que el concepto base es el mismo salvo la diferencia de que en esta ocasión lo que se hace es una fusión de bucles, provocando una pequeña diferencia en el programa y a pesar de que la diferencia en todo el programa es solo en una en cuanto al orden de ciertos ciclos for, se presentara nuevamente paso a paso el procedimiento del programa.

Como primer paso hay que incluir las librerías estándar de C así como definir el número de threads con los que se trabajara.

![Unrolled1](https://github.com/Dani1900/Homee/blob/main/Unrolled1.PNG?raw=true)

Después se tendrá que declarar las matrices y variables con las que se trabajara en el programa así como el archivo final donde se guardaran los resultados de la multiplicación. 

![Jam1](https://github.com/Dani1900/Homee/blob/main/Jam1.PNG?raw=true)

Una vez que tengamos listo cada una de las variables así como las matrices lo siguiente es trabajar ya como tal con todo el procesamiento y al igual que con el algoritmo anterior lo siguiente es llenar la matriz que se multiplicara con valores de l0 al 99.

![Unrolled3](https://github.com/Dani1900/Homee/blob/main/Unrolled3.PNG?raw=true)

Ahora bien, el siguiente paso es donde esta esa diferencia entre un algoritmo y otro ya que como podremos ver en la siguiente imagen, el orden que llegan a tener los for anidados provoca que haga un proceso totalmente diferente al momento de hacer la multiplicación de la matriz y asignar los valores la matriz C y esto lo comprobaremos en los resultados obtenidos.

![Jam2](https://github.com/Dani1900/Homee/blob/main/Jam2.PNG?raw=true)

Nuevamente al igual que en el caso anterior estableceremos el **#pragma omp parallel** que tiene como objetivo ejecutar en cada hilo de forma paralela todo lo que este dentro de el y al mismo tiempo, dentro del **#pragma omo parallel** tenemos un **omp for** que lo que hará es que por medio de los ciclos for declarados almacenara los valores de la matriz C en el archivo txt que se declaro en un principio.

![Unrolled5](https://github.com/Dani1900/Homee/blob/main/Unrolled5.PNG?raw=true)

Finalmente, se tomara el segundo tiempo y se realizara la operación correspondiente para obtener el tiempo que le tomó al procesador realizar la multiplicación de dos matrices para después cerrar el documento y verificar los resultados que se obtuvieron. Dado que el procesamiento al momento de realizar la multiplicación llega a ser diferente en teoría se obtendrían valores diferentes.

![Unrolled6](https://github.com/Dani1900/Homee/blob/main/Unrolled6.PNG?raw=true)

Matriz Resultante:

![Jam3](https://github.com/Dani1900/Homee/blob/main/Jam3.PNG?raw=true)

Como podemos observar en la imagen anterior, los valores que se generaron por la multiplicación de matrices es el mismo nuevamente y a pesar de que obtenemos un valor diferente en comparación al algoritmo anterior sentido al cambio que realizamos, de igual forma podemos ver que le tomo 0.013 segundos al procesador hacer dicha multiplicación utilizando el algoritmo de **Unrolled and Jam** siendo este ultimo más efecto para el procesamiento de la multiplicación de matrices.






