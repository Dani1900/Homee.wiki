# Procesamiento de Imágenes.

Como ya se menciono en la introducción, se irán presentando diferentes prácticas en este espacio y la primera sobre la que nos enfocaremos es en el procesamiento de imágenes, lo cual hace referencia a un conjunto de técnicas aplicadas a una imagen original con el fin de obtener como resultado otra imagen cuyo resultado sea más adecuado para alguna función en especifico, en este caso lo que se hará es convertir una imagen _BGR_ a _Escala de Grises_. 

Para esto, se harán dos pruebas, la primera de ellas sin paralelizar y la segunda con el código paralelizado utilizando **OpenMP**. Antes de comenzar con la explicación de cada uno de los códigos aclarar que ambos programas están escritos en lenguaje C.

## Conversión a Escala de Grises.

![Librerias](https://github.com/Dani1900/Homee/blob/main/1.PNG?raw=true)

Lo primero que hay que hacer es colocar las librerías estándar del lenguaje C, esto podría parecer algo irrelevante pero es importante para el funcionamiento como tal del programa.

![2](https://github.com/Dani1900/Homee/blob/main/ImageGrises2.PNG?raw=true)

En la imagen previa se puede apreciar las líneas de código con las que "abriremos" el archivo de la imagen con la que se estará trabajando así como el nombre que recibirá el archivo con la imagen ya en escala de grises. De igual forma se puede apreciar que declaramos las variables _**r,g,b**_ las cuales se estarán utilizando durante el código para hacer la conversión a escala de grises.

Una vez listo esto, lo siguiente es establecer o copiar lo que es la cabecera a lo que va a ser la nueva imagen, importante esta parte en el código ya que es el principio por así decirlo de la imagen y dado que tenemos que leer cada uno de los pixeles y ya que en el caso de las imágenes BMP tiene 54 líneas.

![2](https://github.com/Dani1900/Homee/blob/main/ImageGrises3.PNG?raw=true)

Como ya se mencionó al principio, lo que se esta trabajando con este programa es la conversión de una imagen BGR a escala de grises, por lo que es necesario explicar como tal lo que es una imagen BGR ya que el siguiente paso a realizar en el código va relacionado con las variables _**r,g,b**_ que se declararon previamente.

Cuando hablamos de una imagen RGB o modelo RGB decimos que esta basado en lo que se conoce como síntesis aditiva de color, en donde al emplear la luminosidad tanto del rojo, como del verde y el azul, en diferentes proporciones, se produce el resto de los colores. Por lo tanto, al estar variando dichos valores es como podemos obtener las diferentes tonalidades o como será en este caso transformar la imagen a escala de grises. Una vez explicado esto, continuamos con la explicación del proceso.

![2](https://github.com/Dani1900/Homee/blob/main/ImageGrises4.PNG?raw=true)

El siguiente paso es asignar a las variables r,g,b lo que es la imagen y esto se puede apreciar en la imagen anterior en donde podemos ver que en el ciclo while las variables obtienen el valor de lo que es la imagen para que después estos puedan ser modificados.

El siguiente detalle, es modificar como tal los valores de las variables para poder generar la imagen en escala de grises, para esto cada una de las variables debe multiplicarse por un valor en especifico para así obtener la escala correcta. Una vez hecho esto se sumaran cada uno de estos valores y se asignara a una nueva variable. A continuación se mostrara como es que queda la línea de código donde se realiza lo antes mencionado.

``` C
    unsigned char pixel = 0.21*r+0.72*g+0.07*b;
```

Como ultimo paso a este proceso de conversión de imágenes es asignar la variable de _pixel_ a lo que va ser el archivo final, comentar que esta línea de código esta "repetida" tres veces debido a que previamente la imagen la habíamos fragmentado se podría decir en los valores de rojo, verde y azul.

![2](https://github.com/Dani1900/Homee/blob/main/ImageGrises5.PNG?raw=true)

Finalmente, recordar cerrar los archivas que previamente habíamos abierto para realizar el proceso de la conversión de imágenes.

![2](https://github.com/Dani1900/Homee/blob/main/ImageGrises6.PNG?raw=true)

A continuación podemos ver la comparación de imágenes entre la original y el resultado del proceso de conversión a escala de grises.

![Original](https://raw.githubusercontent.com/Dani1900/Homee/main/sample.bmp)

![EscalaDeGrises](https://raw.githubusercontent.com/Dani1900/Homee/main/img2_dd.bmp)

## Conversión a Escala de Grises implementando Malloc.

Ahora bien, si es cierto que la conversión de imagen a escala de grises resultó satisfactoria también es cierto que este proceso puede mejorarse todavía más por medio de  otras "herramientas" si así se le pueden denominar y todo esto se hará con el fin de ver una comparación entre un proceso y otro.

Como primer paso, al igual que el caso anterior se necesitara de las librerías estándar de C y el abrir los archivos sobre los que se estarán trabajando.

![Librerias](https://github.com/Dani1900/Homee/blob/main/1.PNG?raw=true)

![2](https://github.com/Dani1900/Homee/blob/main/Malloc2.PNG?raw=true)

Una vez hecho esto, se debe declarar las variables con las que se estará trabajando en todo el proceso, la diferencia esta vez es que se estará trabajando ya en especifico con lo que es el alto y el ancho de la imagen a procesar.

![2](https://github.com/Dani1900/Homee/blob/main/Malloc3.PNG?raw=true)

Después, al igual que en el caso anterior, lo que sigue es trabajar con lo que es la cabecera de la nueva imagen a desarrollar pero con la diferencia de que esta vez la forma en como la asigna es diferente ya que la forma en la que se esta haciendo es por medio de un arreglo que en este caso nuevamente va a ser del tamaño de las 54 líneas de la cabecera.

![2](https://github.com/Dani1900/Homee/blob/main/Malloc4.PNG?raw=true)

Una vez que este lista la cabecera lo siguiente es obtener lo que son los valores tanto del ancho como del alto de la imagen, como se puede ver en la siguiente imagen podemos observar que la forma en la que se obtienen dichos valores es por medio de ciertas líneas en especifico del encabezado, en el caso del ancho serán las líneas 18,19,20 y 21; mientras que en el caso de la altura serán las líneas 22,23,24 y 25.

![2](https://github.com/Dani1900/Homee/blob/main/Malloc5.PNG?raw=true)

En el siguiente paso es donde aplicaremos el uso de la función Malloc, que como bien se han dado cuenta en los títulos es a través de esta función que llegaremos a comparar ambos programas y ver las diferencias que llega haber al implementar o no dicha función. Por lo tanto, es necesario dejar bien en claro todo lo relacionado a esta función.

Como es bien sabido, al trabajar en lenguaje _**C**_ es posible cambiar el tamaño de una matriz pero hay ocasiones o situaciones en las que no llega a ser necesario utilizar todos los elementos de una matriz por lo que aquellos índices restantes solo están desperdiciando memoria en la matriz. O caso contrario, va haber ocasiones en los que todos los espacios de la matriz ya estén ocupados pero todavía sea necesario agregar algunos índices más. A toda esta situación se le conoce como **asignación de memoria dinámica en C** y se puede definir como un procedimiento en el que el tamaño de una matriz va cambiando durante el tiempo de ejecución.

Una de las funciones que son de ayuda en la asignación de memoria dinámica es la función de Malloc(). Este método se utiliza para asignar dinámicamente un único bloque grande de memoria con el tamaño especificado. Lo que hace es que devuelve un puntero de tipo void que se puede convertir en un puntero de cualquier forma y la sintaxis es la siguiente.

``` C
    ptr = (tipo de conversión *) malloc (tamaño de byte)
```

Antes de presentar como seria esta línea de código ya respecto al programa en el que se esta trabajando, pondremos un ejemplo para que quede más claro como es que funciona este método de Malloc().

Ejemplo:

**ptr = (int *) malloc (100 * tamaño de (int));**

Para este ejemplo vamos a asumir que el tamaño de int es 4 bytes, por lo tanto, esta declaración asignará 400 bytes de memoria. Y el puntero ptr contiene la dirección del primer byte en la memoria asignada.

Ahora bien, una vez mostrado este ejemplo vamos a como seria implementar dicho método para el programa en el que se ha estado trabajando.

``` C
    ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));
```
Como recordaran, en esta ocasión calculamos previamente las medidas de **alto y ancho** de la imagen por lo que será de ese tamaño con el que se estará trabajando además de que se multiplica X3 ya que esta "dividido" en _b,g,r_.

Después de esto al igual que en el caso sin la función de Malloc(), lo que sigue es asignar las variables _**r,g,b**_ lo que es la imagen para que después dicho valores puedan ser modificados.

![6](https://github.com/Dani1900/Homee/blob/main/Malloc6.PNG?raw=true)

Modificamos nuevamente los valores de las variables para poder generar la imagen en escala de grises

``` C
    unsigned char pixel = 0.21*r+0.72*g+0.07*b;
```

Una vez hecho esto, es realizar como tal ya las conversión de la imagen a escala de grises, esto por medio de la variable **pixel** donde ya estan almacenado los valores modificados y por medio del puntero donde se realizo el Malloc.

![7](https://github.com/Dani1900/Homee/blob/main/Malloc7.PNG?raw=true)

Ahora bien, a pesar de que ya se realizo el procesamiento de imagen todavía no lo hemos asignado al documento de salida, por lo que, como ultimo paso es precisamente eso, asignar la imagen de escala de grises al archivo de salida además de que también se la un "orden" por así decirlo al archivo para que resulte como esperamos.

![8](https://github.com/Dani1900/Homee/blob/main/Malloc8.PNG?raw=true)

Y finalmente, únicamente cerramos los archivos con los que hemos estado trabajando.

![9](https://github.com/Dani1900/Homee/blob/main/Malloc9.PNG?raw=true)

Una vez explicado cada parte del programa, continuamos a mostrar la imagen resultante ya con la implementación de la función de Malloc() así como la obtenciones de los valores exactos del ancho y alto de la imagen original.

![EscalaDeGrises2](https://raw.githubusercontent.com/Dani1900/Homee/main/img3_dd.bmp)

Como podemos observar, el resultado final es el esperado ya que se logro hacer correctamente el procesamiento de imágenes en escala de grises y las diferencias entre un resultado y otro son mínimos la diferencia radica en el tiempo de procesamiento que le tomo a un proceso y a otro siendo este ultimo, con la implementación del Malloc siendo más favorable.




   

