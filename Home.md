# Bienvenidos

![OpenMP](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRRPQaD_xJODsnXaMY8_eYtlQzN-L637Sjy4w&usqp=CAU)

En este espacio podrán encontrar información relacionada a todo lo que tiene que ver con **OpenMP**, desde todo el proceso necesario para su instalación y todo lo que esto conlleva, hasta diferentes prácticas en los que se mostrara como es que por medio de la API se estará programando diferentes procesos en paralelo por medio de threads físicos así como de threads virtuales de nuestro procesador. Esto con el fin de generar un mejor rendimiento al momento de dividir las diferentes tareas de una forma eficaz y eficiente para que se completen en el menor tiempo posible.

## Uso e Instalación.

Antes de empezar a hablar acerca del funcionamiento y el uso que se le da a OpenMP es necesario dejar claro lo que es Open MP.

OpenMP es una API, (Application Programming Interface), para la programación multiproceso de memoria compartida en múltiples plataformas. Además de eso, permite añadir concurrencia a los programas escritos en **C** y **C++** y es importante esto ultimo ya en nuestro caso trabajaremos en C y será de gran ayuda el que haya concurrencia. Ahora bien, existen diferentes procesadores capaces de soportar esta herramienta, entre los que más destacan se encuentran todos aquellos que pertenecen a Intel y dado que ese es mi caso, es sobre el que se estará hablando para la instalación de OpenMP.

Ahora bien para poder realizar la instalación de OpenMP es necesario realizar los siguientes pasos de manera correcta:

1. Descargar MinGW con cada uno de pluggings para obtener el compilador gcc y todo el Package g++.

2.Ejecutar en consola el comando g++ -v para verificar el estado en el que se encuentra y después utilizarlo como tal.

3.Ejecutar en consola el comando gcc para verificar que este funcionando el compilador.

4.Añadir al código en el que se este trabajando la libreria de OpenMP por medio de la instrucción _<omp.h>_

5. Una vez listo el compilador únicamente se necesita compilar el programa por medio del comando _gcc -fopenmp nombreDelCódigo.c_ 

6. Consultar la documentación de OpenMP para ver las diferentes funciones con las que cuenta.