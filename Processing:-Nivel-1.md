## Objetivo
El desarrollo del nivel 1 consiste en el que el personaje principal (insecto) debe recolectar 5 esferas de manera aleatoria para adquirir puntos la idea principal de este nivel es permitir al jugador comprender el funcionamiento del acelerómetro dentro de los controles el videojuego.

## Comienzo del código 
La pantalla comienza con el personaje posicionado en las coordenadas (0,0) y un score (scoreL1) de 0, Además de ello se llaman las funciones moveInsecto() que determina el movimiento del personaje y a showScoreL1() mostrando las puntuaciones iniciales así como el valor en tiempo real del acelerómetro.

<img width="180" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225738411-3e8de1bc-68c4-445a-82b2-16b2f75bf864.gif">



<img width="500" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/225793709-445ee9d6-b81c-40f8-bfa0-91e52a1d30db.gif">


<html><body><pre>
<span style="color: #B813C0;">void</span> screen2(){ <span style="color: #5E5E5E;">//Agregar personajes y movimiento al nivel 1</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">background</span>(0); <span style="color: #5E5E5E;">//Nuevo fondo vacio</span>
&nbsp;&nbsp;songL1.play();&nbsp;<span style="color: #5E5E5E;">//Reproduce musica del L1</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(insectoF, 0, 0, 988,628); <span style="color: #5E5E5E;">//Fondo de pantalla de L1</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(insecto, insectoX, insectoY, 150, 150); <span style="color: #5E5E5E;">//Personaje principal aparece</span>
&nbsp;&nbsp;showScoreL1();&nbsp;<span style="color: #5E5E5E;">//Llama a la funcion de Score</span>
&nbsp;&nbsp;moveInsecto();&nbsp;<span style="color: #5E5E5E;">//Se encarga de mover al personaje</span>
&nbsp;&nbsp;<span style="color: #00B080;">if</span>(scoreL1 &gt;= 5){ <span style="color: #5E5E5E;">//Continuar al video de transferencia 2 cuando se alcanzen los puntos necesarios</span>
&nbsp;&nbsp;&nbsp;songL1.pause();&nbsp;<span style="color: #5E5E5E;">//Pausa la musica del L1</span>
&nbsp;&nbsp;&nbsp;screen&nbsp;=&nbsp;3;&nbsp;<span style="color: #5E5E5E;">// Mueve a la siguiente pantalla</span>
&nbsp;&nbsp;}
}

</pre></body></html>

## Movimiento del personaje

El movimiento del personaje consiste en que cuando se opriman las teclas arriba y abajo del teclado las coordenadas del personaje se modifiquen reduciendo los valores -en Y cuando suban y aumentando los valores en Y cuándo baje. Además de ello el acelerómetro controla la posición en el eje de las x incrementándolo cuando se mueve a la derecha o aumentándolo cuando se mueve a la izquierda.

<html><body><pre>
<span style="color: #B813C0;">void</span> moveInsecto() {
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (<span style="color: #D13B82;">keyPressed</span>) { <span style="color: #5E5E5E;">//Cuando una tecla se oprime</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span> (<span style="color: #D13B82;">keyCode</span> == <span style="color: #0071F0;">UP</span>) { <span style="color: #5E5E5E;">//Si es la flecha de arriba</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;insectoY&nbsp;-=&nbsp;15;&nbsp;<span style="color: #5E5E5E;">//Disminuye la poscicion del insecto en Y</span>
&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span> (<span style="color: #D13B82;">keyCode</span> == <span style="color: #0071F0;">DOWN</span>) { <span style="color: #5E5E5E;">//Aumenta la posicion del insecto en Y</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;insectoY&nbsp;+=&nbsp;15;
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span>(LetraNew == <span style="color: #008DAF;">&apos;d&apos;</span>){ <span style="color: #5E5E5E;">//La variable LetraNew es del puerto serial si es derecha</span>
&nbsp;&nbsp;&nbsp;&nbsp;insectoX&nbsp;+=&nbsp;15;&nbsp;<span style="color: #5E5E5E;">//Aumenta la poscicion del insecto en X</span>
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span>(LetraNew == <span style="color: #008DAF;">&apos;i&apos;</span>){ <span style="color: #5E5E5E;">//Si es izquierda</span>
&nbsp;&nbsp;&nbsp;&nbsp;insectoX&nbsp;-=&nbsp;15;&nbsp;<span style="color: #5E5E5E;">//Disminuye la poscicion del insecto en X</span>
&nbsp;&nbsp;}
}
</pre></body></html>


## Relación con el puerto serial
Para la lectura del puerto serial se necesita la librería processing.serial.*  de la cual es necesario crear un objeto del tipo serial que en este caso fue llamado “MiPuerto”; dentro del setup() se agregan las características correspondientes al nombre del puerto y la velocidad de transmisión. 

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

## Puntos aleatorios
Los métodos drawPoint() y movePoint() se llaman en la selección de pantalla dentro del draw().

<img width="150" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225743524-982bba10-f59b-4a28-841a-a21359b4863a.gif">

<html><body><pre>
<span style="color: #B813C0;">void</span> drawPoint(){
&nbsp;<span style="color: #CE94F0;">image</span>(point, pointX, pointY, 50, 50);
}

</pre></body></html>

movePoint() es el encargado de definir los puntos aleatorios dentro del eje Y siempre y cuando exista una colisión además de ello se encarga de incrementar los valores del score.

<html><body><pre>
<span style="color: #B813C0;">void</span> movePoint(){  <span style="color: #5E5E5E;">//Movimiento del punto</span>
&nbsp;&nbsp;&nbsp;pointX&nbsp;-=&nbsp;pointSpeed;&nbsp;
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (pointX &lt; -200) { <span style="color: #5E5E5E;">//Mueve el punto en el mismo eje de las X</span>
&nbsp;&nbsp;&nbsp;&nbsp;pointX&nbsp;=&nbsp;1000;
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (( <span style="color: #CE94F0;">dist</span>(insectoX + 100, insectoY - 100, pointX + 100, pointY - 100) &lt; 110) &amp;&amp; collision == <span style="color: #B813C0;">false</span>) {
&nbsp;&nbsp;&nbsp;&nbsp;scoreL1&nbsp;=&nbsp;scoreL1&nbsp;+&nbsp;1;&nbsp;<span style="color: #5E5E5E;">// Detener el juego</span>
&nbsp;&nbsp;&nbsp;&nbsp;pointY&nbsp;=&nbsp;<span style="color: #CE94F0;">random</span>(<span style="color: #D13B82;">height</span>); <span style="color: #5E5E5E;">//Crea valor random en Y</span>
&nbsp;&nbsp;&nbsp;&nbsp;pointX&nbsp;=&nbsp;800;&nbsp;&nbsp;<span style="color: #5E5E5E;">//El valor de X se reinicia para aparecer en el mismo origen</span>
&nbsp;&nbsp;&nbsp;&nbsp;collision&nbsp;=&nbsp;<span style="color: #B813C0;">true</span>; <span style="color: #5E5E5E;">//Detecta que hay una colision</span>
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">else</span> {
&nbsp;&nbsp;&nbsp;&nbsp;collision&nbsp;=&nbsp;<span style="color: #B813C0;">false</span>;
&nbsp;&nbsp;}
}
</pre></body></html>

## Puntuación
Dentro de la función showScoreL1() solo se presentan los datos guardados dentro de la variable scoreL1 y LetraNew además de ello se le añade el tipo de fuente pixelFont que pertenece a una tipografía dentro de los archivos del juego.

<img width="300" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225745678-7a4a65f0-e0ff-4a00-9284-7c329898009a.png">


<html><body><pre>
<span style="color: #B813C0;">void</span> showScoreL1() {
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #5E5E5E;">// Mostrar el contador enemigos eliminados con la fuente pixeleada</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">fill</span>(#7CE8E7);
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">textFont</span>(pixelFont); <span style="color: #5E5E5E;">//Llamar a la fuente pixeleada y usarla para el texto</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">textSize</span>(35);
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">text</span>(<span style="color: #008DAF;">&quot;Score: &quot;</span> + scoreL1 + <span style="color: #008DAF;">&quot; Letra new: &quot;</span>+ LetraNew, 5, 33);
}
</pre></body></html>

<img width="600" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225744903-305339f0-804b-4431-9ee9-0e94c13729fa.png">

<img width="600" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225744079-af1e84a6-08f7-473c-8b41-e884cc11a8eb.png">


_Nota: Las ultimas imagenes corresponden a una version anterior_

