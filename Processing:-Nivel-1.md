## Objetivo
> > > > El desarrollo del nivel 1 consiste en el que el personaje principal (insecto) debe recolectar 5 esferas de manera aleatoria para adquirir puntos la idea principal de este nivel es permitir al jugador comprender el funcionamiento del acelerómetro dentro de los controles el videojuego.
## Comienzo del codigo
La pantalla comienza con el personaje posicionado en las coordenadas (0,0) y un score (scoreL1) de 0, Además de ello se llaman las funciones moveInsecto() que determina el movimiento del personaje y a showScoreL1() mostrando las puntuaciones iniciales así como el valor en tiempo real del acelerómetro.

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

> > > > > El movimiento del personaje consiste en que cuando se opriman las teclas arriba y abajo del teclado las coordenadas del personaje se modifiquen reduciendo los valores -en Y cuando suban y aumentando los valores en Y cuándo baje. Además de ello el acelerómetro controla la posición en el eje de las x incrementándolo cuando se mueve a la derecha o aumentándolo cuando se mueve a la izquierda.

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

</pre></body></html>

## Relacion con el puerto serial

## Puntos aleatorios

## Puntuacion
