## Objetivo
El desarrollo del nivel 1 consiste en el que el personaje principal (insecto) debe recolectar 5 esferas de manera aleatoria para adquirir puntos la idea principal de este nivel es permitir al jugador comprender el funcionamiento del acelerómetro dentro de los controles el videojuego.
## Comienzo del codigo
La pantalla comienza con el personaje posicionado en las coordenadas (0,0) y un score (scoreL1) de 0, Además de ello se llaman las funciones moveInsecto() que determina el movimiento del personaje y a showScoreL1() mostrando las puntuaciones iniciales así como el valor en tiempo real del acelerómetro.

<html><body><pre>
<span style="color: #B813C0;">void</span> screen2(){
&nbsp;&nbsp;<span style="color: #CE94F0;">background</span>(0);
&nbsp;&nbsp;songL1.play();
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(insectoF, 0, 0, 988,628);
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(insecto, insectoX, insectoY, 150, 150);
&nbsp;&nbsp;moveInsecto();
&nbsp;&nbsp;showScoreL1();
&nbsp;&nbsp;<span style="color: #00B080;">if</span>(scoreL1 &gt;= 5){
&nbsp;&nbsp;&nbsp;songL1.pause();
&nbsp;&nbsp;&nbsp;screen&nbsp;=&nbsp;3;
&nbsp;&nbsp;}
}
</pre></body></html>

## Movimiento del personaje
<html><body><pre>
<span style="color: #B813C0;">void</span> screen2(){
&nbsp;&nbsp;<span style="color: #CE94F0;">background</span>(0);
&nbsp;&nbsp;songL1.play();
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(insectoF, 0, 0, 988,628);
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(insecto, insectoX, insectoY, 150, 150);
&nbsp;&nbsp;moveInsecto();
&nbsp;&nbsp;showScoreL1();
&nbsp;&nbsp;<span style="color: #00B080;">if</span>(scoreL1 &gt;= 5){
&nbsp;&nbsp;&nbsp;songL1.pause();
&nbsp;&nbsp;&nbsp;screen&nbsp;=&nbsp;3;
&nbsp;&nbsp;}
}

</pre></body></html>

## Relacion con el puerto serial

## Puntos aleatorios

## Puntuacion
