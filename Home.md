# INCÓGNITA

![Logotipo Incognita](https://user-images.githubusercontent.com/101046224/170023929-f94fd243-1e33-4205-a05b-69e0108ddc24.png)

### ****¡Bienvenidos a la Wiki del proyecto Incógnita!****
En esta pagina podrás encontrar toda la información necesaria para comenzar a utilizar el programa adecuadamente.

***

## ¿Qué es Incógnita?
Incógnita es un proyecto realizado en lenguaje C basado en el famoso juego del Cluedo, reinterpretándolo a su vez como si de una búsqueda del tesoro se tratase, convirtiendo la experiencia en una divertida búsqueda de un asesino a través de distintas preguntas y respuestas donde se irá descartando los posibles sospechosos hasta dar finalmente con el asesino.

***

## ¿Qué es lo que se puede realizar en Incógnita?
Nada mas compilar el programa, se te mostrará ante ti un menú con 4 opciones diferentes, en donde tendrás que elegir la opción que más le convenga a sus deseos. Las funciones principales de este menú y, por lo tanto, del programa, son:

* ****Comenzar el juego.**** Para ello, deberás escribir la letra 'A'.
> En el caso de comenzar el juego, se le comenzará narrando la historia inicial para recordarla en caso de no haber accionado previamente al tutorial. Se comenzará posteriormente con los distintos interrogatorios a toda la lista de sospechosos. Irán en orden, luego deberá recoger bien la información de todos los interrogatorios puesto que no podrás regresar a ellos una vez acabado cada uno de ellos. Anote incluso los detalles más pequeños, quién sabe si serán de utilidad en el futuro.
* ****Ver la tabla de puntuaciones.**** Para ello, deberás escribir la letra 'B'.
> En esta, podrás observar el nombre de los jugadores que han pasado por el juego anteriormente, junto al tiempo (en segundos) que tardó cada uno de ellos en completar el juego y la puntuación final otorgada al final del programa.
* ****Iniciar el tutorial.**** Para ello, deberás escribir la letra 'C'.
> El tutorial te explicará la historia inicial, la causa de la muerte de nuestra víctima e información que puede ser útil para crear un primer boceto del panorama. También te explicará la metodología de resolución de los problemas que se le plantea, además de indicarte qué se debe utilizar (ya le adelantamos que lápiz y papel) para completar el juego.
* ****Salir del programa.**** Para ello, deberás escribir la letra 'D'.

![Captura - Menú](https://user-images.githubusercontent.com/101046224/170240588-52b7054d-de3f-4984-bba3-46b5e7fb9ff3.PNG)

***

## ¿Qué se necesita para jugar a Incógnita correctamente?

- Lo primero, es cerciorarnos de que tenemos descargados correctamente el archivo como .c, además de tener a nuestra disposición el fichero extra para poder ver correctamente las puntuaciones anteriores (si queremos consultarlas). Este fichero se crea con la primera ejecución del juego, con el nombre puntuaciones_incognita, y es del tipo .txt 


- Una vez de habernos asegurado de ello, debemos de tener un tiempo real asequible para poder disfrutar de la experiencia al completo y lograr jugarlo hasta completarlo. Para ello, que no se nos olvide coger nuevamente lápiz y papel, puesto que será muy necesario a la hora de obtener nuestras preciadas pistas. 

- Por último pero no por ello menos importante, hay que tener una mente de investigador, abierta a todo tipo de detalles, y muchas ganas de ponerse en la piel del Inspector para ser capaz de resolver el asesinato y ajusticiar a la víctima.

***

## Explicación del código.
* **Comienzo del turno**. Al comienzo de cada turno, se inicializa una variable de tipo clock_t incluida en la librería time.h. Para ello, utilizamos el método start_time() que llama al método clock() definido en la propia librería. Devolverá una variable de tipo double que almacena el tiempo en el cual se ha iniciado el contador de tiempo.
```
#include <time.h>

double start_time(){
        clock_t begin = clock();
	return begin;
}
```
* **Validación de la respuestas**. El programa recibe por consola la respuesta del jugador y esta se enviará a un método (función) que contiene un switch-case que compara la respuesta introducida con la correcta (según el numero de interrogatorio en el que se encuentre el jugador) y devuelve 1 si son iguales, condición necesaria para proceder. 

```
printf("\n\nRespuesta del jugador: ");
scanf(" %[^\n]s", &respuesta);
respuesta_correcta = validar_respuesta(jugadores[i].interrogatorio_actual, respuesta);
```
Si la respuesta fuera incorrecta, se cede el turno al siguiente jugador.
* **Finalización del turno**. Utilizamos el método _end_time()_ que recibe la hora inicial y del mismo modo, como hemos procedido en el momento de inicializar el turno, se llama nuevamente al método _clock()_ que registra la hora local de la segunda llamada. Asi, se calcula la diferencia entre ambas horas dividido por la variable por defecto CLOCKS_PER_SEC (incluida en la libería time.h). La diferencia podría ser un decimal, pero redondeamos este valor al entero más próximo para proceder con el sistema de puntuación.
```
int end_time(double begin){
	clock_t end = clock();
	int time_spent = round((double)(end-begin)/CLOCKS_PER_SEC);
	return time_spent;
}
```
El dato obtenido correspondiente al tiempo invertido por cada turno o interrogatorio se suma y almacena en el atributo _int tiempo_total_ de la estructura _Jugador_ cuya finalidad es almacenar el tiempo total de cada jugador invertido en la partida. 
```
tiempo_final = end_time(hora_inicio);
jugadores[i].tiempo_total += tiempo_final;
```
* **Finalización de partida**. Tras la validación de cada respuesta, comprobamos si es la última pregunta ha sido validada. Si fuera el caso, procedemos a llamar al método _rango_puntuacion()_ que recibe el tiempo total del jugador que ha finalizado y que mediante un switch-case devuelve una puntación determinada en función del rango al cual pertenece dicho tiempo. También, para acabar, con el método _guardar_en_fichero()_ se almacenan los datos de cada jugador en el fichero _puntuaciones_incognita.txt_ , los cuales son el nombre del jugador, el tiempo total invertido en la partida y su respectiva puntuación.
```
if(jugadores[i].interrogatorio_actual == 7){

        jugadores[i].puntuacion = rango_puntuacion(jugadores[i].tiempo_total);
        printf("\n -----> Puntuacion final: %d puntos.\n", jugadores[i].puntuacion);

        guardar_en_fichero(jugadores[i].nombre, jugadores[i].tiempo_total, jugadores[i].puntuacion);

        terminado++;

        if(terminado == 1){
             ganador = i;
        }
```
Para finalizar, comprueba si los dos jugadores han terminado el juego, de modo que si esto no procede, incrementamos en 1 una variable denominada _terminado_ para únicamente mostrar las preguntas del jugador que queda por acabar. Nótese que se almacena el índice del jugador que gana.

***

## Diagrama de flujo.

![Diagrama Incognita](https://user-images.githubusercontent.com/101046224/170024009-39c12785-105c-4c29-b363-545e55a4b208.jpeg)

***

## Comparativa con objetivos del trabajo y conclusión final.
Veamos ahora, punto por punto, cada uno de los objetivos marcados al comienzo del trabajo y una pequeña conclusión final de cada uno de ellos de forma objetiva y sincera:

```
Practicar la audacia, el uso de la lógica y el correcto uso de las herramientas otorgadas para lograr un determinado objetivo, en este caso, encontrar al asesino.
```
_Los valores que se querían demostrar que se obtenían mientras se iba completando el juego creo que queda reflejado a la hora de finalizar correctamente este. En ese momento, te das cuenta de la astucia que has debido de tener por el camino, sobre todo a la hora de recordar detalles que podían marcar un antes y un después. Además, el programa logra proporcionarte todas las herramientas necesarias que enlazan la propia historia y al final de esta quedan reflejada en la explicación final que existe una vez dado en el clavo con el nombre del asesino._
```
Competencia entre jugadores si se decide jugar 2.
```
_Más allá de reflejar una competencia sana entre dos jugadores, si se decidieran jugar 2 en vez de una única persona, también puedes capaz de demostrarte a ti mismo que lo puedes hacer mejor entre otros jugadores que ya han jugado previamente antes que tú. A la vez, te puedes retar a ti mismo para ser capaz de acabar el juego lo antes posible (ya sabiendo las respuestas de las preguntas) y obtener el máximo de puntuación en el menor tiempo posible, aunque tus otros intentos pasados quedarán reflejados en la tabla y no podrás actualizarlos._
```
En lenguaje C, destaca el uso de funciones, ficheros, vectores y manejos del propio lenguaje.
```
_Creo que ha sido uno de mis mayores avances, haber podido plasmar todas las ideas que tenía al inicio del proyecto y como he ido conectando la historia mediante el código. Me he llegado a sorprender a mi mismo por la capacidad en el uso de gran parte de elementos que posee el lenguaje C, aunque también me hubiera gustado haberme complicado un pelín más para añadir, quizás, dificultad al juego o la capacidad de retomar una partida donde se encontrase el jugador si se decidía salir de esta. Pero, aunque la versión final del proyecto no contemple estas características, estoy más que feliz con el resultado obtenido y espero que sea también de tu agrado jugarlo._

***

### Espero que te haya sido de utilidad la información proporcionada. ¡Disfruta del juego!

![Captura - Saliendo del juego](https://user-images.githubusercontent.com/101046224/170241208-0efb57d8-3abe-48b1-b0b6-82aeb4c679cf.PNG)


