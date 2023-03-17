## Objetivo
Para el tercer nivel de nuestro juego el usuario tendrá que manipular a un tercer personaje: Diamante. El tercer nivel incluye plataformas por las que el jugador podrá irse desplazando y, además, contará con la capacidad de disparar fragmentos de diamante que le permitirán derribar a los enemigos que se incluyen para este nivel. El nivel cuenta con un contador de puntos (SCORE) y un contador de salud (HEALTH) y terminará cuando el jugador alcance cierto límite de puntos (enemigos derribados) o, en dado caso, que pierda toda su salud y quedé derribado.

## Comienzo del código


Previo a realizar la codificación del nivel, es esencial importar las librerías que de las que vamos a hacer uso. Basta con importar dichas librerías una sola vez en todo el código (lo cual se realiza desde antes de la descripción del nivel 1). Estas librerías nos permitirán usar gifs, audios y videos con el fin de mejorar la experiencia de nuestros usuarios. A continuación, mostramos algunos de los gifs que usamos para modelar el movimiento de nuestro personaje: 

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225783582-e7ea9961-456d-491c-9741-6db757ed13d6.gif>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225783466-8399b28b-6618-4c19-97b6-4a8994fb2e43.gif>



<html><body><pre>
<span style="color: #30987F;">import</span> gifAnimation.*; <span style="color: #656565;">//libreria para el uso de gifs</span>
<span style="color: #30987F;">import</span> ddf.minim.*; <span style="color: #656565;">//libreria para el uso de audios</span>
<span style="color: #30987F;">import</span> processing.video.*; <span style="color: #656565;">//Libreria para el procesamiento de video</span>
<span style="color: #30987F;">import</span> processing.serial.*;

</pre></body></html>

Las variables globales que se escriben al inicio son las siguientes; en dónde se determinan los valores para todos los personajes (Diamante, Enemigo y Bullet) es importante remarcar que este nivel contiene una barra de salud que decrementa con las colisiones de los enemigos.

<html><body><pre>
<span style="color: #656565;">//Juego&nbsp;3</span>
<span style="color: #E7671C;">PImage</span> fondo, jumpR, jumpL, fallR, fallL, shoot,
platform,&nbsp;disp,&nbsp;dQR,&nbsp;dQL;
Gif&nbsp;DQR,&nbsp;DQL,&nbsp;DWR,&nbsp;DWL,&nbsp;enemyAnimation,&nbsp;ex;&nbsp;
<span style="color: #656565;">//variables&nbsp;booleanas&nbsp;para&nbsp;validaci&#243;n&nbsp;y&nbsp;comprobaci&#243;n</span>
<span style="color: #E7671C;">boolean</span> right=<span style="color: #30987F;">false</span>, left=<span style="color: #30987F;">false</span>, up=<span style="color: #30987F;">false</span>, lookR=<span style="color: #30987F;">true</span>, isJumping_lvl3=<span style="color: #30987F;">false</span>, 
moveBulletR&nbsp;=&nbsp;<span style="color: #30987F;">false</span>, moveBulletL = <span style="color: #30987F;">false</span>, enemy = <span style="color: #30987F;">false</span>, isFalling = <span style="color: #30987F;">false</span>; 
<span style="color: #656565;">//Algunas&nbsp;varaibles&nbsp;constantes</span>
<span style="color: #E7671C;">int</span> xP3 = 5, yP3 = 360; <span style="color: #656565;">//Posici&#243;n del jugador en los ejes (iniciales); </span>
<span style="color: #E7671C;">float</span> ySpeed_lvl3 = 0;  <span style="color: #656565;">//Velocidad del juador en el eje y</span>
<span style="color: #E7671C;">int</span> largoP = 450, anchoP = 30; <span style="color: #656565;">//Son las dimensiones de las plataformas</span>
<span style="color: #E7671C;">int</span> ptx1 = 150, pty1 = 400, ptx2 = -100, pty2 = 270 , ptx3 =200 , pty3 = 150; <span style="color: #656565;">//Posiciones de las plataformas</span>
<span style="color: #E7671C;">int</span> limitY = 360, groundlevel_lvl3 = 360; <span style="color: #656565;">//Valores iniciales (limitY varia su valor dependiendo de las plataformas) </span>
<span style="color: #E7671C;">int</span> heightP = 170, widthP = 152; <span style="color: #656565;">//Dimensiones de nuestro personaje</span>
<span style="color: #E7671C;">float</span> gravity_lvl3 = 0.6; <span style="color: #656565;">//gravedad</span>
<span style="color: #E7671C;">float</span> xEnemy = 1000, yEnemy,spdEnemy, auxX, auxY; <span style="color: #656565;">//Agregamos un valor a xEnemy para colocarlo inicialmente fuera de pantalla</span>
<span style="color: #656565;">//El&nbsp;resto&nbsp;de&nbsp;las&nbsp;variables&nbsp;de&nbsp;Enemy&nbsp;obtienen&nbsp;un&nbsp;valor&nbsp;mediante&nbsp;random&nbsp;en&nbsp;la&nbsp;funcion&nbsp;UPDATE</span>
<span style="color: #E7671C;">float</span> xBulSpeed = 15; <span style="color: #656565;">//Velocidad de los disparos</span>
<span style="color: #E7671C;">int</span> xBullet, yBullet; <span style="color: #656565;">//Posiciones del proyectil o disparo </span>
<span style="color: #E7671C;">int</span> score_lvl3 = 0; <span style="color: #656565;">//Lleva la puntuaci&#243;n del jugador (se incrementa al eliminar enemigos) </span>
<span style="color: #E7671C;">int</span> health_lvl3 = 100; <span style="color: #656565;">//Lleva el conteo de vida (disminuye al contacto con un enemigo)</span>
<span style="color: #E7671C;">int</span> loopF = 0;

</pre></body></html>

## Movimiento del personaje

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225782621-a3d40df3-05a5-4294-9d6e-4e3ded2c57d5.gif>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225782860-0a4c78f3-d592-4789-ade0-1132b5a606cc.gif>

El movimiento del personaje se realiza de izquierda a derecha usando el puerto serial y del mismo modo las teclas de arriba y abajo para moverse en el eje de las Y, además de ello con la tecla de ENTER es posible disparar a los enemigos.

<html><body><pre>
<span style="color: #5E5E5E;">//Determina&nbsp;que&nbsp;teclas&nbsp;est&#225;n&nbsp;siendo&nbsp;presionadas&nbsp;&nbsp;&nbsp;</span>
<span style="color: #B813C0;">void</span> <span style="color: #CE94F0;"><b>keyPressed</b></span>() {
&nbsp;&nbsp;<span style="color: #00B080;">switch</span>(<span style="color: #D13B82;">keyCode</span>) {
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #B813C0;">case</span> <span style="color: #0071F0;">RIGHT</span>: right = <span style="color: #B813C0;">true</span>; left = <span style="color: #B813C0;">false</span>; <span style="color: #B813C0;">break</span>;
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #B813C0;">case</span> <span style="color: #0071F0;">LEFT</span>: left = <span style="color: #B813C0;">true</span>; right = <span style="color: #B813C0;">false</span>;  <span style="color: #B813C0;">break</span>;
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #B813C0;">case</span> <span style="color: #0071F0;">UP</span>: up = <span style="color: #B813C0;">true</span>; <span style="color: #B813C0;">break</span>;
&nbsp;&nbsp;}
}
<span style="color: #B813C0;">void</span> <span style="color: #CE94F0;"><b>keyReleased</b></span>() {
&nbsp;&nbsp;<span style="color: #00B080;">switch</span>(<span style="color: #D13B82;">keyCode</span>) {
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #B813C0;">case</span> <span style="color: #0071F0;">RIGHT</span>: right = <span style="color: #B813C0;">false</span>; <span style="color: #B813C0;">break</span>;
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #B813C0;">case</span> <span style="color: #0071F0;">LEFT</span>: left = <span style="color: #B813C0;">false</span>; <span style="color: #B813C0;">break</span>;
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #B813C0;">case</span> <span style="color: #0071F0;">UP</span>: up = <span style="color: #B813C0;">false</span>; <span style="color: #B813C0;">break</span>;
&nbsp;&nbsp;}
}

</pre></body></html>

## Animaciones de movimiento


<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/94876975/225806350-048e201b-4d19-4562-92b3-995848db5be9.png>

<img width="100" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/94876975/225806517-edd67a63-b2e7-484e-a3dd-a1fd508cf124.png>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/94876975/225806397-35ea4ecf-ff4f-4b85-adb6-32225de3ff46.png>

Las animaciones de movimiento para determinar la posición del jugador son definidas por las teclas presionadas presentes y la dirección a dónde el personaje se dirige, además de ello, se modifican si está saltando, corriendo o parado.

<html><body><pre>
&nbsp;&nbsp;<span style="color: #00B080;">if</span>(<span style="color: #D13B82;">keyPressed</span> &amp;&amp; <span style="color: #D13B82;">key</span>==<span style="color: #008DAF;">&apos; &apos;</span>){ <span style="color: #5E5E5E;">//Animaciones de disparo</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span>(lookR){ <span style="color: #CE94F0;">image</span>(dQR, xP3, yP3, widthP, heightP); } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span>{ <span style="color: #CE94F0;">image</span>(dQL,xP3,yP3,widthP, heightP); }     
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span>(right){ <span style="color: #5E5E5E;">//Animaciones de movimiento (derecha)</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span>(!isJumping_lvl3 &amp;&amp; !isFalling){ <span style="color: #CE94F0;">image</span>(DWR, xP3, yP3,widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span> { 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span>(ySpeed_lvl3 &lt; 0){ <span style="color: #CE94F0;">image</span>(jumpR, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span> { <span style="color: #CE94F0;">image</span>(fallR, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span>(left){ <span style="color: #5E5E5E;">//Animaciones de movimiento (izquierda)</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span>(!isJumping_lvl3 &amp;&amp; !isFalling){ <span style="color: #CE94F0;">image</span>(DWL, xP3, yP3,widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span>{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span>(ySpeed_lvl3 &lt; 0){ <span style="color: #CE94F0;">image</span>(jumpL, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span> { <span style="color: #CE94F0;">image</span>(fallL, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">else</span>{ <span style="color: #5E5E5E;">//Jugador sin moviento (izquierda-derecha), se incluye una animaci&#243;n</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span>(lookR){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span>(!isJumping_lvl3){ <span style="color: #CE94F0;">image</span>(DQR, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span>(ySpeed_lvl3 &lt; 0){ <span style="color: #CE94F0;">image</span>(jumpR, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span>{ <span style="color: #CE94F0;">image</span>(fallR, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span> (!lookR){ 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span>(!isJumping_lvl3){ <span style="color: #CE94F0;">image</span>(DQL, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span>(ySpeed_lvl3 &lt; 0){ <span style="color: #CE94F0;">image</span>(jumpL, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">else</span>{ <span style="color: #CE94F0;">image</span>(fallL, xP3, yP3, widthP, heightP); }
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Animamos el disparo</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(disp, xBullet, yBullet, 50, 50);
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(enemyAnimation, xEnemy, yEnemy, 120, 120);  

</pre></body></html>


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

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225783809-2f1d280a-65d5-4c4c-b2af-eb0a1e079269.gif>

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225784062-4cee20f7-fa03-4798-9d2b-6cf8909c9b4a.gif>

Para determinar una colisión es necesario determinar un rango en X que permita evaluar si existe una colisión como se observa dentro de las líneas de código, si existe una colisión se reproduce el gif correspondiente a una explosión

<html><body><pre>
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Verificamos colisiones entre disparo y enemigo </span>
&nbsp;&nbsp;<span style="color: #00B080;">if</span>((yBullet + 50 &gt; yEnemy &amp;&amp; yBullet  &lt; yEnemy + 100 )&amp;&amp; (xBullet+50 &gt; xEnemy &amp;&amp; xBullet &lt; xEnemy) &amp;&amp; moveBulletR ){
&nbsp;&nbsp;&nbsp;&nbsp;auxX&nbsp;=&nbsp;xEnemy;auxY&nbsp;=&nbsp;yEnemy;&nbsp;yBullet&nbsp;=&nbsp;-500;&nbsp;xBullet&nbsp;=1100;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;enemy&nbsp;=&nbsp;<span style="color: #B813C0;">false</span>;     
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(ex,auxX, auxY, 100,100);
&nbsp;&nbsp;&nbsp;&nbsp;score_lvl3&nbsp;+=1;
&nbsp;&nbsp;&nbsp;&nbsp;exploteL3.play();exploteL3.rewind();
&nbsp;&nbsp;}
&nbsp;<span style="color: #00B080;">if</span>((yBullet + 50 &gt; yEnemy &amp;&amp; yBullet  &lt; yEnemy + 100 )&amp;&amp; (xBullet &gt; xEnemy &amp;&amp; xBullet - 50&lt; xEnemy)&amp;&amp;moveBulletL){
&nbsp;&nbsp;&nbsp;&nbsp;auxX&nbsp;=&nbsp;xEnemy;auxY&nbsp;=&nbsp;yEnemy;&nbsp;yBullet&nbsp;=&nbsp;-500;&nbsp;xBullet&nbsp;=1100;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;enemy&nbsp;=&nbsp;<span style="color: #B813C0;">false</span>;     
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(ex,auxX, auxY, 100,100);
&nbsp;&nbsp;&nbsp;&nbsp;score_lvl3&nbsp;+=1;
&nbsp;&nbsp;&nbsp;&nbsp;exploteL3.play();exploteL3.rewind();
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Comprobamos una colisi&#243;n entre el enemigo y el jugador</span>
&nbsp;&nbsp;<span style="color: #00B080;">if</span>((xEnemy &lt; xP3 + widthP &amp;&amp; xEnemy &gt; xP3 ) &amp;&amp; (yEnemy &lt; yP3 + heightP &amp;&amp; yEnemy + 100 &gt; yP3)){
&nbsp;&nbsp;&nbsp;&nbsp;auxX&nbsp;=&nbsp;xEnemy;&nbsp;auxY&nbsp;=&nbsp;yEnemy;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;enemy&nbsp;=&nbsp;<span style="color: #B813C0;">false</span>; 
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(ex, xP3, yP3, 300,300);
&nbsp;&nbsp;&nbsp;&nbsp;health_lvl3&nbsp;-=10;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;exploteL3.play();
&nbsp;&nbsp;&nbsp;&nbsp;exploteL3.rewind();
&nbsp;&nbsp;}

</pre></body></html>

## Plataformas

<img width="500" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/118226099/225793540-6f1d2ccd-80f4-4082-92fd-26f887f8fd54.png>

Las plataformas son objetos que se crean en el mapa con las mismas caracteristicas que permiten que el jugador se encuentre sobre ellas, se dibujan dentro de la funcion dibujar_plataformas().

<html><body><pre>
<span style="color: #B813C0;">void</span> dibujar_plataformas() { 
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(platform, ptx1, pty1-anchoP, largoP, anchoP); 
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(platform, ptx2, pty2-anchoP, largoP, anchoP);
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(platform, ptx3, pty3-anchoP, largoP, anchoP);
}

</pre></body></html>

Una vez creadas las plataformas es necesario evaluar si el jugador se encuentra encima de ellas y por lo tanto se requiere de evaluar la posición en la cual se encuentra localizado.

<html><body><pre>
<span style="color: #B813C0;">void</span> onPlatform(){ <span style="color: #5E5E5E;">//Se verifica si el jugador esta sobre plataforma</span>
&nbsp;&nbsp;<span style="color: #00B080;">if</span>( (xP3 + 50 &gt; ptx3 &amp;&amp; xP3 +50 &lt; ptx3 + largoP) &amp;&amp; (yP3 + heightP &lt;= pty3 ) ){
&nbsp;&nbsp;&nbsp;&nbsp;limitY&nbsp;=&nbsp;pty3-heightP;
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #5E5E5E;">//onPlatform = true; </span>
&nbsp;&nbsp;}<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span>((xP3 + 50 &gt; ptx2 &amp;&amp; xP3 +50 &lt; ptx2 + largoP) &amp;&amp; (yP3 + heightP &lt;= pty2) ){
&nbsp;&nbsp;&nbsp;&nbsp;isFalling&nbsp;=&nbsp;<span style="color: #B813C0;">true</span>; 
&nbsp;&nbsp;&nbsp;&nbsp;limitY&nbsp;=&nbsp;pty2-heightP;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #5E5E5E;">//onPlatform = false; </span>
&nbsp;&nbsp;}&nbsp;<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span> ((xP3 + 50 &gt; ptx1 &amp;&amp; xP3 +50 &lt; ptx1 + largoP) &amp;&amp; (yP3 + heightP &lt;= pty1 )){
&nbsp;&nbsp;&nbsp;&nbsp;isFalling&nbsp;=&nbsp;<span style="color: #B813C0;">true</span>; 
&nbsp;&nbsp;&nbsp;&nbsp;limitY&nbsp;=&nbsp;pty1-heightP;&nbsp;
&nbsp;&nbsp;}<span style="color: #00B080;">else</span> <span style="color: #00B080;">if</span>(!isJumping_lvl3) {
&nbsp;&nbsp;&nbsp;&nbsp;limitY&nbsp;=&nbsp;groundlevel_lvl3;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;isFalling&nbsp;=&nbsp;<span style="color: #B813C0;">true</span>; 
&nbsp;&nbsp;}
}

</pre></body></html>



## Puntuación y salud

Cada que existe un disparo o una colisión la cantidad de puntos y de vida incrementa o disminuye en caso de cumplirse la función, ambos valores se ven reflejados en la parte superior izquierda.

<html><body><pre>
&nbsp;&nbsp;<span style="color: #5E5E5E;">// Mostrar el contador enemigos eliminados con la fuente pixeleada</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">fill</span>(#7CE8E7);
&nbsp;&nbsp;<span style="color: #CE94F0;">textFont</span>(pixelFont); <span style="color: #5E5E5E;">//Llamar a la fuente pixeleada y usarla para el texto</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">textSize</span>(35);
&nbsp;&nbsp;<span style="color: #CE94F0;">text</span>(<span style="color: #008DAF;">&quot;Score: &quot;</span> + score_lvl3, 5, 33);
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Mostrar el contador de vida con la fuente pixeleada </span>
&nbsp;&nbsp;<span style="color: #CE94F0;">fill</span>(#7CE8E7);
&nbsp;&nbsp;<span style="color: #CE94F0;">textFont</span>(pixelFont); <span style="color: #5E5E5E;">//Llamar a la fuente pixeleada y usarla para el texto</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">textSize</span>(35);
&nbsp;&nbsp;<span style="color: #CE94F0;">text</span>(<span style="color: #008DAF;">&quot;Health: &quot;</span> + health_lvl3, 5, 66);

</pre></body></html>

<img width="700" alt="Captura de pantalla 2023-03-16 a la(s) 22 56 03" src="https://user-images.githubusercontent.com/118226099/225816242-49fcb7c9-77d5-42bd-bc16-bb4864a82e5f.png">

<img width="700" alt="Captura de pantalla 2023-03-16 a la(s) 22 56 13" src="https://user-images.githubusercontent.com/118226099/225816282-b51ab4ce-f97f-4f1c-8c28-a5067ab55bf8.png">

