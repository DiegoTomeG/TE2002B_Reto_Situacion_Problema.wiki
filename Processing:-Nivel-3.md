## Objetivo
Para el tercer nivel de nuestro juego el usuario tendrá que manipular a un tercer personaje: Diamante. El tercer nivel incluye plataformas por las que el jugador podrá irse desplazando y, además, contará con la capacidad de disparar fragmentos de diamante que le permitirán derribar a los enemigos que se incluyen para este nivel. El nivel cuenta con un contador de puntos (SCORE) y un contador de salud (HEALTH) y terminará cuando el jugador alcance cierto límite de puntos (enemigos derribados) o, en dado caso, que pierda toda su salud y quedé derribado.

## Comienzo del código


Previo a realizar la codificación del nivel, es esencial importar las librerías que de las que vamos a hacer uso. Basta con importar dichas librerías una sola vez en todo el código (lo cual se realiza desde antes de la descripción del nivel 1). Estas librerías nos permitirán usar gifs, audios y videos con el fin de mejorar la experiencia de nuestros usuarios. A continuación, mostramos algunos de los gifs que usamos para modelar el movimiento de nuestro personaje: 

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225782621-a3d40df3-05a5-4294-9d6e-4e3ded2c57d5.gif>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225782860-0a4c78f3-d592-4789-ade0-1132b5a606cc.gif>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225783466-8399b28b-6618-4c19-97b6-4a8994fb2e43.gif>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225783582-e7ea9961-456d-491c-9741-6db757ed13d6.gif>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225783582-e7ea9961-456d-491c-9741-6db757ed13d6.gif>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225783809-2f1d280a-65d5-4c4c-b2af-eb0a1e079269.gif>


## Movimiento del personaje

## Relación con el puerto serial 


Para la lectura del puerto serial se necesita la librería processing.serial.* de la cual es necesario crear un objeto del tipo serial que en este caso fue llamado “MiPuerto”; dentro del setup() se agregan las características correspondientes al nombre del puerto y la velocidad de transmisión.

<html><body><pre>
&nbsp;&nbsp;MiPuerto&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Serial(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;COM13&quot;</span>, 115200);
</pre></body></html>

Siempre y cuando el puerto serial esté habilitado la lectura de datos se hará por medio de una variable char escrita como Letra, y mostrada dentro de processing en la salida del puerto. Para poder ocupar esta variable dentro del movimiento es necesario respaldarla dentro de otra que sea global en este caso LetraNew debido a que si se omite este procedimiento la lectura de datos tardará por el delay programado en el ensamblador.

<html><body><pre>
<span style="color: #B813C0;">void</span> serialEvent(Serial p) {
&nbsp;&nbsp;<span style="color: #00B080;">while</span> (MiPuerto.available() == 1) {
&nbsp;&nbsp;&nbsp;Letra&nbsp;=&nbsp;MiPuerto.readChar();
&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">print</span>(Letra);
&nbsp;&nbsp;}
&nbsp;&nbsp;LetraNew&nbsp;=&nbsp;Letra;
}
</pre></body></html>

## Colisiones

## Plataformas

## Puntuación y salud



