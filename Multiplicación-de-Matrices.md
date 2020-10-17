Como ya se ha mencionado con anterioridad, el paralelizar algún programa por medio de la API de OpenMP nos trae grandes ventajas sobre todo en el tiempo que le toma al programa en realizar todo el procesamiento del programa y como se ha visto antes, el aplicar la paralelización básicamente sirve para cualquier tipo de programa, tales como el procesamiento de imágenes o simplemente para la solución de alguna ecuación diferencial. En esta ocasión vamos a utilizar la API de OpenMP para la operación de matrices utilizando diferentes algoritmos.

# Unrolled

Una vez dada esta breve introducción respecto a lo que implica el algoritmo de Unrolled, procedemos a dar explicación al programa en el que se trabajao implementando dicho algoritmo.

Mencionar nuevamente que lo que estamos haciendo en este programa es hacer una multiplicación de matrices por medio de hilos y se medirá al final el tiempo de ejecución del programa; por lo tanto como primer paso hay que incluir las librerías estándar de C así como definir el número de threads con los que se trabajara.




# Unrolled and Jammed