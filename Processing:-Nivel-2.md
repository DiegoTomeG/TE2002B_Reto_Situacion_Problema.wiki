Para la creación del nivel 2, se busco que se tuviera una dificultad mayor a la del nivel 1 ya que conforme avancemos de nivel va a ser más difícil y también se va a tener una mayor jugabilidad. Por lo que para este nivel decidimos hacer un juego que tuvieras que ir saltando al enemigo y conforme avanzará el tiempo, el enemigo fuera más y más rápido, añadimos que se pudiera mover el personaje para que pudieras calcular mejor el salto y también la tecla "space bar" que funciona para realizar el salto. 

## Objetivo
El desarrollo del nivel 2 consiste en que el personaje principal (alíen) tiene que ir esquivando a los robots que se le acercan, por lo que debe de ir saltando. Cada vez que el tiempo avance el robot va aumentar su velocidad, el nivel se pasa cuando saltes 5 veces al robot, de otra forma mueres si saltas mal y tocas al robot o si no logras saltar bien; con que el robot te toque pierdes completamente.



## Comienzo del código

Al inicio del código podemos observar que primeramente hay que importar las librerías para el uso de gif, audios; así como también la creación de objetos para las imágenes de animación, de fondo, los GIFS que se requieren para cada personaje y los diferentes ints y float para todas las características y acciones que vamos a utilizar dentro de nuestro juego.

<img width="280" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/225746213-cc8abba7-4ce9-4173-a125-53bf2d4bffef.gif">

<img width="500" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/225749767-03af67c7-192c-4d9a-8c01-ce2d6ee512a7.gif">

<html><body><pre>
<span style="color: #656565;">//Nivel-2&nbsp;&nbsp;XLR8</span>
<span style="color: #656565;">//Se&nbsp;importan&nbsp;las&nbsp;librerias</span>
<span style="color: #30987F;">import</span> gifAnimation.*; <span style="color: #656565;">//libreria para el uso de gifs</span>
<span style="color: #30987F;">import</span> ddf.minim.*; <span style="color: #656565;">//libreria para el uso de audios</span>

<span style="color: #656565;">//Creaci&#243;n&nbsp;de&nbsp;objetos</span>
<span style="color: #656565;">//PImage&nbsp;fondo;</span>
<span style="color: #E7671C;">PImage</span>[] animation; 
Gif&nbsp;background,&nbsp;alien,&nbsp;robot,&nbsp;alienJump,&nbsp;explosion;
<span style="color: #E7671C;">float</span> y, x, speed;

<span style="color: #E7671C;">int</span> groundLevel = 410; <span style="color: #656565;">// Nivel del suelo</span>
<span style="color: #E7671C;">float</span> alienX = 100; <span style="color: #656565;">// Posici&#243;n inicial del alien</span>
<span style="color: #E7671C;">float</span> alienY = groundLevel; <span style="color: #656565;">// Altura inicial del alien</span>
<span style="color: #E7671C;">float</span> alienVelocity = 1000; <span style="color: #656565;">// Velocidad inicial del alien</span>
<span style="color: #E7671C;">boolean</span> isJumping = <span style="color: #30987F;">false</span>; <span style="color: #656565;">// Indica si el alien est&#225; saltando</span>
<span style="color: #E7671C;">int</span> robotX = 800; <span style="color: #656565;">// Posici&#243;n inicial del robot</span>
<span style="color: #E7671C;">int</span> robotY= groundLevel; <span style="color: #656565;">//Altura inicial del robot</span>
<span style="color: #E7671C;">float</span> robotSpeed = 10; <span style="color: #656565;">// Velocidad inicial del robot</span>
<span style="color: #E7671C;">float</span> gravity; <span style="color: #656565;">//Gravedad</span>
<span style="color: #E7671C;">int</span> score = 0; <span style="color: #656565;">// Puntuaci&#243;n</span>

<span style="color: #656565;">//Objeto&nbsp;para&nbsp;la&nbsp;creaci&#243;n&nbsp;de&nbsp;sonidos</span>
Minim&nbsp;minim;&nbsp;
AudioPlayer&nbsp;song,&nbsp;explote;&nbsp;
<span style="color: #656565;">//Objeto&nbsp;para&nbsp;la&nbsp;fuente&nbsp;para&nbsp;los&nbsp;t&#237;tulos</span>
<span style="color: #E7671C;">PFont</span> pixelFont; 

</pre></body></html>


A continuación en el void setup será donde pondremos nuestro tamaño de la pantalla y también definiremos la gravedad del juego, al igual que se definen y crean las variables para poder añadir los gifs para los personajes y fondos; al igual que cargamos los archivos de audio con la variable "minim" y por último creamos la variable "PixelFont" para utilizar esta variable cargándola con el archivo descargado, esta fuente se ocupa ya que el diseño del juego es en pixelart y quisimos darle más diseño al juego. 

<html><body><pre>
<span style="color: #30987F;">void</span> <span style="color: #006698;"><b>setup</b></span>() {
&nbsp;&nbsp;<span style="color: #006698;">size</span>(988,628); <span style="color: #656565;">//Tama&#241;o de la pantallas</span>
&nbsp;&nbsp;gravity&nbsp;=&nbsp;0.5;&nbsp;<span style="color: #656565;">//gravedad del juego</span>
&nbsp;&nbsp;
&nbsp;&nbsp;<span style="color: #656565;">//Se cargan los gifs desde la carpeta</span>
&nbsp;&nbsp;background&nbsp;=&nbsp;<span style="color: #30987F;">new</span> Gif(<span style="color: #30987F;">this</span>, <span style="color: #738A63;">&quot;fondo.gif&quot;</span>);
&nbsp;&nbsp;background.<span style="color: #006698;">loop</span>();
&nbsp;&nbsp;alien&nbsp;=&nbsp;<span style="color: #30987F;">new</span> Gif(<span style="color: #30987F;">this</span>, <span style="color: #738A63;">&quot;alien.gif&quot;</span>);
&nbsp;&nbsp;alien.<span style="color: #006698;">loop</span>();
&nbsp;&nbsp;robot&nbsp;=&nbsp;<span style="color: #30987F;">new</span> Gif(<span style="color: #30987F;">this</span>, <span style="color: #738A63;">&quot;enemy.gif&quot;</span>);
&nbsp;&nbsp;robot.<span style="color: #006698;">loop</span>();
&nbsp;&nbsp;alienJump&nbsp;=&nbsp;<span style="color: #30987F;">new</span> Gif(<span style="color: #30987F;">this</span>, <span style="color: #738A63;">&quot;jumpy.gif&quot;</span>);
&nbsp;&nbsp;alienJump.<span style="color: #006698;">loop</span>();
&nbsp;&nbsp;explosion&nbsp;=&nbsp;<span style="color: #30987F;">new</span> Gif(<span style="color: #30987F;">this</span>, <span style="color: #738A63;">&quot;explosion.gif&quot;</span>);
&nbsp;&nbsp;explosion.<span style="color: #006698;">loop</span>();
&nbsp;&nbsp;
&nbsp;&nbsp;<span style="color: #656565;">//Cargamos los archivos de sonido</span>
&nbsp;&nbsp;minim&nbsp;=&nbsp;<span style="color: #30987F;">new</span> Minim(<span style="color: #30987F;">this</span>);
&nbsp;&nbsp;song&nbsp;=&nbsp;minim.loadFile(<span style="color: #738A63;">&quot;cancion.mp3&quot;</span>);
&nbsp;&nbsp;explote&nbsp;=&nbsp;minim.loadFile(<span style="color: #738A63;">&quot;explosion.mp3&quot;</span>);
&nbsp;&nbsp;song.play();&nbsp;<span style="color: #656565;">//reproducimos la canci&#243;n</span>
&nbsp;&nbsp;
&nbsp;&nbsp;
&nbsp;&nbsp;<span style="color: #656565;">//Crear una variable para llamar al archivo de la fuente</span>
&nbsp;&nbsp;pixelFont&nbsp;=&nbsp;<span style="color: #006698;">createFont</span>(<span style="color: #738A63;">&quot;PixelFont.ttf&quot;</span>, 35);
}

</pre></body></html>


## Movimiento del personaje

En esta parte del código creamos la función de draw para poder dibujar el fondo correctamente, al igual que dibujamos el suelo de nuestro juego que es un rectángulo; finalmente mandamos a llamar a las demás funciones para poderlas ejecutar correctamente dentro de la funcionalidad del código.


<html><body><pre>
<span style="color: #30987F;">void</span> <span style="color: #006698;"><b>draw</b></span>() {  
&nbsp;&nbsp;<span style="color: #006698;">background</span>(0);
&nbsp;&nbsp;<span style="color: #656565;">//Imagen del gif para cargarla al fondo</span>
&nbsp;&nbsp;<span style="color: #006698;">image</span>(background, 0, 0, 1030,650);
&nbsp;&nbsp;
&nbsp;&nbsp;<span style="color: #656565;">// Dibujar el suelo</span>
&nbsp;&nbsp;<span style="color: #006698;">fill</span>(#6F376F);
&nbsp;&nbsp;<span style="color: #006698;">rect</span>(0,550,1000,225);  <span style="color: #656565;">//1.coodenada en x,  2.coordenada en Y, 3.largo, 4.alto de la figura </span>
&nbsp;&nbsp;drawAlien();&nbsp;
&nbsp;&nbsp;moveAlien();&nbsp;
&nbsp;&nbsp;drawRobot();
&nbsp;&nbsp;moveRobot();&nbsp;
&nbsp;&nbsp;

</pre></body></html>

Para el movimiento del personaje consiste en que cuando presionemos la tecla de la barra espaciadora el alíen pueda realizar el salto para pasar encima del robot reduciendo la velocidad del alíen para el salto y también modificando los valores de reducción en Y; al igual que cuando se pudiera detectar cuando el alíen ya estuviera en el suelo entonces la variable "isJumping" sería falso. Además de eso el acelerómetro controla la posición en el eje de las x incrementándolo cuando se mueve a la derecha o aumentándolo cuando se mueve a la izquierda. También hacemos la función para las características del robot que es donde pondremos la imagen y también las dimensiones en X y Y, para darle más tamaño al robot y sea coherente con el tamaño del alíen, tendremos la función de movimiento del robot donde solo se pondrá su velocidad para el eje X ya que se mantendrá constantemente en movimiento para el eje X pero en el sentido de los negativos ya que va hacia el alíen, por eso un signo menos en la declaración. Y como último crearemos un ciclo if para que cuando el robot salga de la pantalla del lado izquierdo en eje X negativo, se colocará en el eje X de los positivos para que pueda ir reapareciendo cada vez que salga de la pantalla.

<img width="280" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/225746746-44602ec5-fefb-4e77-a636-a2db8e89fcc3.gif">

<img width="250" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/225746808-8063b3dd-f2c0-4483-8602-959526e62e9f.gif">

<html><body><pre>
<span style="color: #656565;">//Caracter&#237;sticas&nbsp;del&nbsp;alien</span>
<span style="color: #30987F;">void</span> drawAlien() {
&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (isJumping) {
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">image</span>(alienJump, alienX, alienY, 200, 200); <span style="color: #656565;">//Si esta saltando se carga el gif de salto</span>
&nbsp;&nbsp;}&nbsp;<span style="color: #6D9810;">else</span> {
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">image</span>(alien, alienX, alienY, 200, 200); <span style="color: #656565;">//si no esta saltando se carga el gif normal del alien</span>
&nbsp;&nbsp;}
}



<span style="color: #656565;">//Movimiento&nbsp;del&nbsp;alien</span>
<span style="color: #30987F;">void</span> moveAlien() {
&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (<span style="color: #DB4D7A;">keyPressed</span>){
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #6D9810;">if</span>(<span style="color: #DB4D7A;">keyCode</span> == <span style="color: #754891;">LEFT</span>) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alienX&nbsp;-=&nbsp;15;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;<span style="color: #6D9810;">else</span> <span style="color: #6D9810;">if</span>(<span style="color: #DB4D7A;">keyCode</span> == <span style="color: #754891;">RIGHT</span>) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alienX&nbsp;+=&nbsp;15;
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (<span style="color: #DB4D7A;">keyPressed</span> &amp;&amp; <span style="color: #DB4D7A;">key</span> == <span style="color: #738A63;">&apos; &apos;</span> &amp;&amp; !isJumping) {
&nbsp;&nbsp;&nbsp;&nbsp;alienVelocity&nbsp;=&nbsp;-13;&nbsp;<span style="color: #656565;">// Hacer que el alien salte</span>
&nbsp;&nbsp;&nbsp;&nbsp;isJumping&nbsp;=&nbsp;<span style="color: #30987F;">true</span>;
&nbsp;&nbsp;&nbsp;&nbsp;score++;&nbsp;<span style="color: #656565;">// Aumentar el contador de saltos del alien</span>
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (isJumping) {
&nbsp;&nbsp;&nbsp;&nbsp;alienY&nbsp;+=&nbsp;alienVelocity;
&nbsp;&nbsp;&nbsp;&nbsp;alienVelocity&nbsp;+=&nbsp;gravity;
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (alienY &gt;= groundLevel) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alienY&nbsp;=&nbsp;groundLevel;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isJumping&nbsp;=&nbsp;<span style="color: #30987F;">false</span>;
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;}&nbsp;
}

<span style="color: #656565;">//Caracter&#237;sticas&nbsp;del&nbsp;robot</span>
<span style="color: #30987F;">void</span> drawRobot(){
&nbsp;&nbsp;<span style="color: #006698;">image</span>(robot, robotX, robotY, 200, 150);
}
&nbsp;
<span style="color: #656565;">//Movimiento&nbsp;del&nbsp;robot</span>
<span style="color: #30987F;">void</span> moveRobot(){
&nbsp;&nbsp;robotX&nbsp;-=&nbsp;robotSpeed;
&nbsp;&nbsp;
&nbsp;&nbsp;<span style="color: #656565;">// Si el robot se sale de la pantalla, lo volvemos a colocar al final</span>
&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (robotX &lt; -200) {
&nbsp;&nbsp;&nbsp;&nbsp;robotX&nbsp;=&nbsp;1000;
&nbsp;&nbsp;}

</pre></body></html>


<img width="770" alt="Captura de pantalla 2023-03-16 a la(s) 22 58 53" src="https://user-images.githubusercontent.com/118226099/225816723-2a12224e-6608-4ed7-beaa-674c2d8d4518.png">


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

## Sistema de colisión

Como este nivel tendrá el choque contra el robot, tendremos que poner un sistema de colisiones para que se pueda detectar cuando el alien toque al robot, se hace una comprobación con la declaración de un condicional if donde si la distancia del alíen en x tiene 100 y en Y tiene -100, el robotX detectara esto con el +100 que es el campo de coordenadas de colisiones, con el grounlevel -100 ya que el robot se encuentra igual en el groundlevel y para la distancia en Y que se medirá la colisión empieza desde el grounlevel a la altura del alíen, todo esto mayor a 100 ya que medimos un valor aproximado a lo que será la colisión del alíen ya que el alíen sus dimensiones son de 200 x 200 y es por ello que para todas las variables para las colisiones se puso un valor de 100. Y cuando esto ocurra se mostrara la imagen de la explosión, se reproducirá el sonido de la explosión, la canción de fondo y el juego se detendrán y finalmente se mostrara el mensaje de GAME OVER con la fuente pixeleada.

<img width="200" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/225749611-1cd4e662-4f99-47a6-94b1-9aad6fa0c667.gif">


<html><body><pre>
&nbsp;&nbsp;<span style="color: #656565;">//Sistema de colisiones</span>
&nbsp;&nbsp;<span style="color: #656565;">// Comprobar si el alien choca con el robot</span>
&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (<span style="color: #006698;">dist</span>(alienX + 100, alienY - 100, robotX + 100, groundLevel - 100) &lt; 110) {
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">image</span>(explosion,robotX, robotY, 100,100); <span style="color: #656565;">//Cargar gif de la explosion</span>
&nbsp;&nbsp;&nbsp;&nbsp;explote.play();&nbsp;<span style="color: #656565;">//cargar sonido de explosion</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">fill</span>(#20F5EF);
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">textFont</span>(pixelFont); <span style="color: #656565;">//Llamar a la fuente pixeleada y usarla para el texto</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">textSize</span>(80); <span style="color: #656565;">//tama&#241;o de la fuente</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">text</span>(<span style="color: #738A63;">&quot;GAME OVER&quot;</span>, 350, 300); <span style="color: #656565;">//texto que se muestra en pantalla</span>
&nbsp;&nbsp;&nbsp;&nbsp;song.pause();&nbsp;<span style="color: #656565;">//Detener la m&#250;sica</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">noLoop</span>(); <span style="color: #656565;">// Detener el juego</span>
&nbsp;&nbsp;}
}

</pre></body></html>

<img width="700" alt="Captura de pantalla 2023-03-16 a la(s) 14 53 40" src="https://user-images.githubusercontent.com/118226099/225750294-a2bb3375-8959-46a8-b027-84018bf6edd0.png">


## Puntuación

Para la puntuación, se va a hacer un int de score para poder hacer el conteo de saltos correctamente.
<html><body><pre>
<span style="color: #E7671C;">int</span> score = 0; <span style="color: #656565;">// Puntuaci&#243;n</span>

</pre></body></html>

Ahora tendríamos que también vamos a mostrar el contador de saltos con la fuente pixeleada que ya teníamos declarada antes y la usamos para ponerle el texto al score y mostrarlo en la pantalla del juego. Por último crearemos un condicional en el que el puntaje máximo sea de 3 puntos para el score entonces con el no Loop el juego parara cuando se llegue al score máximo de 3.

<img width="100" alt="Captura de pantalla 2023-03-16 a la(s) 15 22 33" src="https://user-images.githubusercontent.com/118226099/225755699-a4e8a507-2bae-4c4a-b053-fcfa9de1d1f2.png">


<html><body><pre>
&nbsp;&nbsp;<span style="color: #656565;">// Mostrar el contador de saltos del alien con la fuente pixeleada</span>
&nbsp;&nbsp;<span style="color: #006698;">fill</span>(#7CE8E7);
&nbsp;&nbsp;<span style="color: #006698;">textFont</span>(pixelFont); <span style="color: #656565;">//Llamar a la fuente pixeleada y usarla para el texto</span>
&nbsp;&nbsp;<span style="color: #006698;">textSize</span>(35);
&nbsp;&nbsp;<span style="color: #006698;">text</span>(<span style="color: #738A63;">&quot;Score: &quot;</span> + score, 5, 33);
&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #656565;">// Cuando el puntaje llegue a 3 se va a detener el loop del juego</span>
&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (score == 3) {
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #006698;">noLoop</span>();
&nbsp;&nbsp;}
}

</pre></body></html>

Finalmente este contador de score será puesto en la función de moveAlien en la parte del brinco donde se pondrá score++ para hacer el conteo de saltos al robot del alíen.

<html><body><pre>
&nbsp;&nbsp;<span style="color: #6D9810;">if</span> (<span style="color: #DB4D7A;">keyPressed</span> &amp;&amp; <span style="color: #DB4D7A;">key</span> == <span style="color: #738A63;">&apos; &apos;</span> &amp;&amp; !isJumping) {
&nbsp;&nbsp;&nbsp;&nbsp;alienVelocity&nbsp;=&nbsp;-13;&nbsp;<span style="color: #656565;">// Hacer que el alien salte</span>
&nbsp;&nbsp;&nbsp;&nbsp;isJumping&nbsp;=&nbsp;<span style="color: #30987F;">true</span>;
&nbsp;&nbsp;&nbsp;&nbsp;score++;&nbsp;<span style="color: #656565;">// Aumentar el contador de saltos del alien</span>
&nbsp;&nbsp;}

</pre></body></html>






