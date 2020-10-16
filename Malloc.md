# Procesamiento de Imágenes.

Como ya se menciono en la introducción, se irán presentando diferentes prácticas en este espacio y la primera sobre la que nos enfocaremos es en el procesamiento de imágenes, lo cual hace referencia a un conjunto de técnicas aplicadas a una imagen original con el fin de obtener como resultado otra imagen cuyo resultado sea más adecuado para alguna función en especifico, en este caso lo que se hará es convertir una imagen _BGR_ a _Escala de Grises_. 

Para esto, se harán dos pruebas, la primera de ellas sin paralelizar y la segunda con el código paralelizado utilizando **OpenMP**. Antes de comenzar con la explicación de cada uno de los códigos aclarar que ambos programas están escritos en lenguaje C.

## Conversión a Escala de Grises.

![Librerias](https://github.com/Dani1900/Homee/blob/main/1.PNG?raw=true)

Lo primero que hay que hacer es colocar las librerías estándar del lenguaje C, esto podría parecer algo irrelevante pero es importante para el funcionamiento como tal del programa.

`FILE *image, *outputImage, *lecturas;
    image = fopen("sample.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("img2_dd.bmp","wb");    //Imagen transformada
    unsigned char r, g, b;  `

En la imagen previa se puede apreciar las líneas de código con las que "abriremos" el archivo de la imagen con la que se estará trabajando así como el nombre que recibirá el archivo con la imagen ya en escala de grises. De igual forma se puede apreciar que declaramos las variables _**r,g,b**_ las cuales se estarán utilizando durante el código para hacer la conversión a escala de grises.

Una vez listo esto, lo siguiente es establecer o copiar lo que es la cabecera a lo que va a ser la nueva imagen, importante esta parte en el código ya que con esto...

`for(int i=0; i<54; i++) fputc(fgetc(image), outputImage);`

Como ya se mencionó al principio, lo que se esta trabajando con este programa es la conversión de una imagen BGR a escala de grises, por lo que es necesario explicar como tal lo que es una imagen BGR ya que el siguiente paso a realizar en el código va relacionado con las variables _**r,g,b**_ que se declararon previamente.

Cuando hablamos de una imagen RGB o modelo RGB decimos que esta basado en lo que se conoce como síntesis aditiva de color, en donde al emplear la luminosidad tanto del rojo, como del verde y el azul, en diferentes proporciones, se produce el resto de los colores. Por lo tanto, al estar variando dichos valores es como podemos obtener las diferentes tonalidades o como será en este caso transformar la imagen a escala de grises. Una vez explicado esto, continuamos con la explicación del proceso.

`while(!feof(image)){                                        //Grises
       b = fgetc(image);
       g = fgetc(image);
       r = fgetc(image);`

El siguiente paso es asignar a las variables r,g,b lo que es la imagen y esto se puede apreciar en la imagen anterior en donde podemos ver que en el ciclo while las variables obtienen el valor de lo que es la imagen para que después estos puedan ser modificados.

El siguiente detalle, es modificar como tal los valores de las variables para poder generar la imagen en escala de grises, para esto cada una de las variables debe multiplicarse por un valor en especifico para así obtener la escala correcta. Una vez hecho esto se sumaran cada uno de estos valores y se asignara a una nueva variable. A continuación se mostrara como es que queda la línea de código donde se realiza lo antes mencionado.

`unsigned char pixel = 0.21*r+0.72*g+0.07*b;`

Como ultimo paso a este proceso de conversión de imágenes es asignar la variable de _pixel_ a lo que va ser el archivo final, comentar que esta línea de código esta "repetida" tres veces debido a que previamente la imagen la habíamos fragmentado se podría decir en los valores de rojo, verde y azul.

`fputc(pixel, outputImage);
       fputc(pixel, outputImage);
       fputc(pixel, outputImage);`

Finalmente, recordar cerrar los archivas que previamente habíamos abierto para realizar el proceso de la conversión de imágenes.

`fclose(image);
    fclose(outputImage);
    return 0;`

A continuación podemos ver la comparación de imágenes entre la original y el resultado del proceso de conversión a escala de grises.

![Imagen Original]()

## Conversión a Escala de Grises implementando Malloc.

Ahora bien, si es cierto que la conversión de imagen a escala de grises resultó satisfactoria también es cierto que este proceso puede mejorarse todavía más por medio de  otras "herramientas" si así se le pueden denominar y todo esto se hará con el fin de ver una comparación entre un proceso y otro.

Como primer paso, al igual que el caso anterior se necesitara de las librerías estándar de C y el abrir los archivos sobre los que se estarán trabajando.

`#include <stdio.h>
#include <stdlib.h>` 

` FILE *image, *outputImage, *lecturas;
    image = fopen("sample.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("img2_dd.bmp","wb");    //Imagen transformada`

Una vez hecho esto, se debe declarar las variables con las que se estará trabajando en todo el proceso, la diferencia esta vez es que se estará trabajando ya en especifico con lo que es el alto y el ancho de la imagen a procesar.

`long ancho;
    long alto;
    unsigned char r, g, b;               //Pixel
    unsigned char* ptr;`

Después, al igual que en el caso anterior, lo que sigue es trabajar con lo que es la cabecera de la nueva imagen a desarrollar pero con la diferencia de que esta vez la forma en como la asigna es diferente ya que ....

`unsigned char xx[54];
    int cuenta = 0;
    for(int i=0; i<54; i++) {
      xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }`

Una vez que este lista la cabecera lo siguiente es obtener lo que son los valores tanto del ancho como del alto de la imagen, como se puede ver en la siguiente imagen podemos observar que la forma en la que se obtienen dichos valores es por medio de...

`ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    printf("largo img %li\n",alto);
    printf("ancho img %li\n",ancho);`
