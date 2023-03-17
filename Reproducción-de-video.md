## Libreria
Para la realización de este proyecto fue necesario ocupar las librerías de video de processing que permitieran pausar el video para que el usuario pudiera interactuar de una mejor manera con el cambio de nivel además se ocupó dentro de los créditos cuando el juego finaliza.

<html><body><pre>
<span style="color: #B813C0;">import</span> processing.video.*; <span style="color: #5E5E5E;">//Libreria para el procesamiento de video</span>

</pre></body></html>


<html><body><pre>
<span style="color: #B813C0;">void</span> movieEvent(Movie m) { <span style="color: #5E5E5E;">//Clase de la libreria de video para leer videos</span>
&nbsp;&nbsp;m.read();
}

</pre></body></html>

## Videos de transición 

Para poder generar la pausa de las pantallas fue necesario ocupar de las funciones duration() que retornaba el valor total de tiempo de duración y time() que definía el tiempo actual del video además de una variable externa llamada press que se encargaba de determinar si se había oprimido alguna tecla para la reproducción de video debido a que sin esta variable se creaba un ciclo infinito.


### Nivel 1

<img width="350" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225814402-b2eb590e-3f0c-4095-a97f-822cd49e50e1.png">
<img width="350" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225814817-ab2ea2c4-7127-41c3-8640-2c9df51956cd.png">


<html><body><pre>
<span style="color: #B813C0;">void</span> screen1(){ <span style="color: #5E5E5E;">//Reproducir video de transicion 1</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">background</span>(0); <span style="color: #5E5E5E;">//Fondo blanco</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(movie, 0, 0, 988, 628);
&nbsp;&nbsp;<span style="color: #FF4144;">float</span> md = movie.duration(); <span style="color: #5E5E5E;">//Duracion maxima del video</span>
&nbsp;&nbsp;<span style="color: #FF4144;">float</span> mt = movie.time(); <span style="color: #5E5E5E;">//Duracion del video actual</span>
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (mt &gt;= 3 &amp;&amp; press == <span style="color: #B813C0;">false</span> ) { <span style="color: #5E5E5E;">//Pausa de continuacion</span>
&nbsp;&nbsp;&nbsp;movie.pause();
&nbsp;&nbsp;&nbsp;press&nbsp;=&nbsp;<span style="color: #B813C0;">true</span>;
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (<span style="color: #D13B82;">keyPressed</span> &amp;&amp; screen == 1) { <span style="color: #5E5E5E;">//Ejecucion continuacion de reproduccion</span>
&nbsp;&nbsp;&nbsp;movie.play();
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (mt == md &amp;&amp; press == <span style="color: #B813C0;">true</span>) { <span style="color: #5E5E5E;">//Cambio despues de terminar el video</span>
&nbsp;&nbsp;&nbsp;screen&nbsp;=&nbsp;2;
&nbsp;&nbsp;}
}

</pre></body></html>

</pre></body></html>

### Nivel 2

<img width="350" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225814510-37a7dad5-3ee1-4a60-b3a0-b91f89b76fb2.png">
<img width="350" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225818647-7185502c-6c84-4c61-9c3a-a8e753f5ae32.png">

<html><body><pre>
<span style="color: #B813C0;">void</span> screen3(){
&nbsp;&nbsp;<span style="color: #CE94F0;">background</span>(0);
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(movie2, 0, 0, 988, 628);
&nbsp;&nbsp;<span style="color: #FF4144;">float</span> md2 = movie2.duration();
&nbsp;&nbsp;<span style="color: #FF4144;">float</span> mt2 = movie2.time();
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (mt2 &gt;= 1.7 &amp;&amp; press2 == <span style="color: #B813C0;">false</span> ) {
&nbsp;&nbsp;&nbsp;movie2.pause();
&nbsp;&nbsp;&nbsp;press2&nbsp;=&nbsp;<span style="color: #B813C0;">true</span>;
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (<span style="color: #D13B82;">keyPressed</span> &amp;&amp; screen == 3) {
&nbsp;&nbsp;&nbsp;movie2.play();
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (mt2 == md2 &amp;&amp; press2 == <span style="color: #B813C0;">true</span>  ) {
&nbsp;&nbsp;&nbsp;screen&nbsp;=&nbsp;4;
&nbsp;&nbsp;}
}

</pre></body></html>


### Nivel 3

<img width="350" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225818478-49c6ad35-1cc4-4497-94de-a2d0d8fc3b06.png">
<img width="350" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225818753-a121335f-f8e6-437b-83e4-25cc4453283a.png">

<html><body><pre>
<span style="color: #B813C0;">void</span> screen5(){
&nbsp;&nbsp;<span style="color: #CE94F0;">background</span>(0);
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(movie3, 0, 0, 988, 628);
&nbsp;&nbsp;<span style="color: #FF4144;">float</span> md3 = movie3.duration();
&nbsp;&nbsp;<span style="color: #FF4144;">float</span> mt3 = movie3.time();
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (mt3 &gt;= 2 &amp;&amp; press3 == <span style="color: #B813C0;">false</span> ) {
&nbsp;&nbsp;&nbsp;&nbsp;movie3.pause();
&nbsp;&nbsp;&nbsp;&nbsp;press3&nbsp;=&nbsp;<span style="color: #B813C0;">true</span>;
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (<span style="color: #D13B82;">keyPressed</span> &amp;&amp; screen == 5) {
&nbsp;&nbsp;&nbsp;&nbsp;movie3.play();
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (mt3 == md3 &amp;&amp; press3 == <span style="color: #B813C0;">true</span> ) {
&nbsp;&nbsp;&nbsp;&nbsp;screen&nbsp;=&nbsp;6;
&nbsp;&nbsp;}
}

</pre></body></html>

### Creditos


<html><body><pre>
<span style="color: #B813C0;">void</span> screen7(){
&nbsp;&nbsp;<span style="color: #CE94F0;">background</span>(0);
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(creditos, 0, 0, 988, 628);
&nbsp;&nbsp;creditos.play();
}

</pre></body></html>