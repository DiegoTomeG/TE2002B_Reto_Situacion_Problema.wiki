## Objetivo
Para el tercer nivel de nuestro juego el usuario tendrá que manipular a un tercer personaje: Diamante. El tercer nivel incluye plataformas por las que el jugador podrá irse desplazando y, además, contará con la capacidad de disparar fragmentos de diamante que le permitirán derribar a los enemigos que se incluyen para este nivel. El nivel cuenta con un contador de puntos (SCORE) y un contador de salud (HEALTH) y terminará cuando el jugador alcance cierto límite de puntos (enemigos derribados) o, en dado caso, que pierda toda su salud y quedé derribado.

## Comienzo del código

## Movimiento del personaje

## Relación con el puerto serial 

Para la lectura del puerto serial se necesita la librería processing.serial.* de la cual es necesario crear un objeto del tipo serial que en este caso fue llamado “MiPuerto”; dentro del setup() se agregan las características correspondientes al nombre del puerto y la velocidad de transmisión.

Siempre y cuando el puerto serial esté habilitado la lectura de datos se hará por medio de una variable char escrita como Letra, y mostrada dentro de processing en la salida del puerto. Para poder ocupar esta variable dentro del movimiento es necesario respaldarla dentro de otra que sea global en este caso LetraNew debido a que si se omite este procedimiento la lectura de datos tardará por el delay programado en el ensamblador.

## Colisiones

## Plataformas

## Puntuación y salud
