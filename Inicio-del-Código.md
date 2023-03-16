## Importación de librerías
Para el desarrollo de este juego se requirió de las librerías para la animación de gif, audio, video y lectura de puerto serial.

<html><body><pre>
<span style="color: #B813C0;">import</span> gifAnimation.*; <span style="color: #5E5E5E;">//libreria para el uso de gifs</span>
<span style="color: #B813C0;">import</span> ddf.minim.*; <span style="color: #5E5E5E;">//libreria para el uso de audios</span>
<span style="color: #B813C0;">import</span> processing.video.*; <span style="color: #5E5E5E;">//Libreria para el procesamiento de video</span>
<span style="color: #B813C0;">import</span> processing.serial.*; <span style="color: #5E5E5E;">//Libreria de puerto serial</span>
</pre></body></html>

## Inicialización de variables

<html><body><pre>
<span style="color: #FF4144;">PImage</span>[] animation;
<span style="color: #FF4144;">char</span> LetraNew, Letra; 
Serial&nbsp;MiPuerto;
<span style="color: #5E5E5E;">//Declaracion&nbsp;de&nbsp;valores</span>
<span style="color: #FF4144;">int</span> screen; <span style="color: #5E5E5E;">// variable que define en que pantalla de juego se esta.</span>
<span style="color: #5E5E5E;">//Audio</span>
Minim&nbsp;minim0,&nbsp;minim1,&nbsp;minim2,&nbsp;minim3;
AudioPlayer&nbsp;songMenu,&nbsp;songL1,&nbsp;songL2,&nbsp;exploteL2,&nbsp;songL3,&nbsp;exploteL3;
<span style="color: #5E5E5E;">//Video</span>
Movie&nbsp;movie,&nbsp;movie2,&nbsp;movie3,&nbsp;creditos;
<span style="color: #FF4144;">boolean</span> press = <span style="color: #B813C0;">false</span>;
<span style="color: #FF4144;">boolean</span> press2 = <span style="color: #B813C0;">false</span>;
<span style="color: #FF4144;">boolean</span> press3 = <span style="color: #B813C0;">false</span>;
<span style="color: #FF4144;">char</span> change = <span style="color: #008DAF;">&apos;w&apos;</span>; 
<span style="color: #FF4144;">char</span> lastLetra = <span style="color: #008DAF;">&apos;e&apos;</span>;
<span style="color: #5E5E5E;">//Juego&nbsp;1</span>
Gif&nbsp;menu,&nbsp;insectoF,&nbsp;insecto,&nbsp;point;
<span style="color: #FF4144;">int</span> insectoX=0, insectoY=0; 
<span style="color: #FF4144;">int</span> pointX = 800; <span style="color: #5E5E5E;">// Posici&#243;n inicial del punto en X</span>
<span style="color: #FF4144;">float</span> pointY = 415; 
<span style="color: #FF4144;">float</span> pointSpeed = 13; <span style="color: #5E5E5E;">// Velocidad del robot</span>
<span style="color: #FF4144;">int</span> scoreL1 = 0;
<span style="color: #FF4144;">float</span> insectoHeight = 50;
<span style="color: #FF4144;">boolean</span> collision = <span style="color: #B813C0;">false</span>;
<span style="color: #5E5E5E;">//Juego&nbsp;2</span>
Gif&nbsp;background,&nbsp;alien,&nbsp;robot,&nbsp;alienJump,&nbsp;explosion;
<span style="color: #FF4144;">int</span> groundLevel = 410; <span style="color: #5E5E5E;">// Nivel del suelo</span>
<span style="color: #FF4144;">float</span> alienX = 100; <span style="color: #5E5E5E;">// Posici&#243;n inicial del alien</span>
<span style="color: #FF4144;">float</span> alienY = groundLevel; <span style="color: #5E5E5E;">// Altura inicial del alien</span>
<span style="color: #FF4144;">float</span> alienVelocity = 1000; <span style="color: #5E5E5E;">// Velocidad inicial del alien</span>
<span style="color: #FF4144;">boolean</span> isJumping = <span style="color: #B813C0;">false</span>; <span style="color: #5E5E5E;">// Indica si el alien est&#225; saltando</span>
<span style="color: #FF4144;">int</span> robotX = 800; <span style="color: #5E5E5E;">// Posici&#243;n inicial del robot</span>
<span style="color: #FF4144;">int</span> robotY= groundLevel; <span style="color: #5E5E5E;">//Altura inicial del robot</span>
<span style="color: #FF4144;">float</span> robotSpeed = 8; <span style="color: #5E5E5E;">// Velocidad inicial del robot</span>
<span style="color: #FF4144;">float</span> gravity; <span style="color: #5E5E5E;">//Gravedad</span>
<span style="color: #FF4144;">int</span> scoreL2 = 0; <span style="color: #5E5E5E;">// Puntuaci&#243;n</span>
<span style="color: #FF4144;">PFont</span> pixelFont; <span style="color: #5E5E5E;">//Crea tipos de fuentes de texto</span>
<span style="color: #5E5E5E;">//Fuego&nbsp;3</span>
<span style="color: #FF4144;">PImage</span> fondo, jumpR, jumpL, fallR, fallL, shoot,
platform,&nbsp;disp,&nbsp;dQR,&nbsp;dQL;
Gif&nbsp;DQR,&nbsp;DQL,&nbsp;DWR,&nbsp;DWL,&nbsp;enemyAnimation,&nbsp;ex;&nbsp;
<span style="color: #5E5E5E;">//variables&nbsp;booleanas&nbsp;para&nbsp;validaci&#243;n&nbsp;y&nbsp;comprobaci&#243;n</span>
<span style="color: #FF4144;">boolean</span> right=<span style="color: #B813C0;">false</span>, left=<span style="color: #B813C0;">false</span>, up=<span style="color: #B813C0;">false</span>, lookR=<span style="color: #B813C0;">true</span>, isJumping_lvl3=<span style="color: #B813C0;">false</span>, 
moveBulletR&nbsp;=&nbsp;<span style="color: #B813C0;">false</span>, moveBulletL = <span style="color: #B813C0;">false</span>, enemy = <span style="color: #B813C0;">false</span>, isFalling = <span style="color: #B813C0;">false</span>; 
<span style="color: #5E5E5E;">//Algunas&nbsp;varaibles&nbsp;constantes</span>
<span style="color: #FF4144;">int</span> xP3 = 5, yP3 = 360; <span style="color: #5E5E5E;">//Posici&#243;n del jugador en los ejes (iniciales); </span>
<span style="color: #FF4144;">float</span> ySpeed_lvl3 = 0;  <span style="color: #5E5E5E;">//Velocidad del juador en el eje y</span>
<span style="color: #FF4144;">int</span> largoP = 450, anchoP = 30; <span style="color: #5E5E5E;">//Son las dimensiones de las plataformas</span>
<span style="color: #FF4144;">int</span> ptx1 = 150, pty1 = 400, ptx2 = -100, pty2 = 270 , ptx3 =200 , pty3 = 150; <span style="color: #5E5E5E;">//Posiciones de las plataformas</span>
<span style="color: #FF4144;">int</span> limitY = 360, groundlevel_lvl3 = 360; <span style="color: #5E5E5E;">//Valores iniciales (limitY varia su valor dependiendo de las plataformas) </span>
<span style="color: #FF4144;">int</span> heightP = 170, widthP = 152; <span style="color: #5E5E5E;">//Dimensiones de nuestro personaje</span>
<span style="color: #FF4144;">float</span> gravity_lvl3 = 0.6; <span style="color: #5E5E5E;">//gravedad</span>
<span style="color: #FF4144;">float</span> xEnemy = 1000, yEnemy,spdEnemy, auxX, auxY; <span style="color: #5E5E5E;">//Agregamos un valor a xEnemy para colocarlo inicialmente fuera de pantalla</span>
<span style="color: #5E5E5E;">//El&nbsp;resto&nbsp;de&nbsp;las&nbsp;variables&nbsp;de&nbsp;Enemy&nbsp;obtienen&nbsp;un&nbsp;valor&nbsp;mediante&nbsp;random&nbsp;en&nbsp;la&nbsp;funcion&nbsp;UPDATE</span>
<span style="color: #FF4144;">float</span> xBulSpeed = 15; <span style="color: #5E5E5E;">//Velocidad de los disparos</span>
<span style="color: #FF4144;">int</span> xBullet, yBullet; <span style="color: #5E5E5E;">//Posiciones del proyectil o disparo </span>
<span style="color: #FF4144;">int</span> score_lvl3 = 0; <span style="color: #5E5E5E;">//Lleva la puntuaci&#243;n del jugador (se incrementa al eliminar enemigos) </span>
<span style="color: #FF4144;">int</span> health_lvl3 = 100; <span style="color: #5E5E5E;">//Lleva el conteo de vida (disminuye al contacto con un enemigo)</span>
<span style="color: #FF4144;">int</span> loopF = 0;
</pre></body></html>

## Carga de archivos
Dentro del setup se relacionaron los archivos del juego con las variables definidas para así ser ocupadas en el desarrollo del mismo.

<html><body><pre>
<span style="color: #B813C0;">void</span> <span style="color: #CE94F0;"><b>setup</b></span>() {
&nbsp;&nbsp;MiPuerto&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Serial(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;COM13&quot;</span>, 115200);
&nbsp;&nbsp;<span style="color: #CE94F0;">size</span>(988, 628); <span style="color: #5E5E5E;">//Tama&#241;o de la pantalla</span>
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Menu</span>
&nbsp;&nbsp;menu&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;menu.gif&quot;</span>); <span style="color: #5E5E5E;">//Imagen de inicio del menu</span>
&nbsp;&nbsp;menu.<span style="color: #CE94F0;">loop</span>();<span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Musica</span>
&nbsp;&nbsp;minim0&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Minim(<span style="color: #B813C0;">this</span>); 
&nbsp;&nbsp;songMenu&nbsp;=&nbsp;minim0.loadFile(<span style="color: #008DAF;">&quot;songMenu.mp3&quot;</span>); <span style="color: #5E5E5E;">//Cancion de inicio </span>
&nbsp;&nbsp;minim1&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Minim(<span style="color: #B813C0;">this</span>);
&nbsp;&nbsp;songL1&nbsp;=&nbsp;minim1.loadFile(<span style="color: #008DAF;">&quot;songL1.mp3&quot;</span>); <span style="color: #5E5E5E;">// Cancion del nivel 1</span>
&nbsp;&nbsp;minim2&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Minim(<span style="color: #B813C0;">this</span>);
&nbsp;&nbsp;songL2&nbsp;=&nbsp;minim2.loadFile(<span style="color: #008DAF;">&quot;songL2.mp3&quot;</span>); <span style="color: #5E5E5E;">//Canciones del nivel 2</span>
&nbsp;&nbsp;exploteL2&nbsp;=&nbsp;minim2.loadFile(<span style="color: #008DAF;">&quot;explosion.mp3&quot;</span>);
&nbsp;&nbsp;minim3&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Minim(<span style="color: #B813C0;">this</span>);
&nbsp;&nbsp;songL3&nbsp;=&nbsp;minim3.loadFile(<span style="color: #008DAF;">&quot;songL3.mp3&quot;</span>); <span style="color: #5E5E5E;">//Canciones del nivel 3</span>
&nbsp;&nbsp;exploteL3&nbsp;=&nbsp;minim3.loadFile(<span style="color: #008DAF;">&quot;explosion.mp3&quot;</span>);
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Seleccion de menu</span>
&nbsp;&nbsp;screen&nbsp;=&nbsp;0;&nbsp;<span style="color: #5E5E5E;">//Por default selecciona la pantalla de inicio</span>
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Videos</span>
&nbsp;&nbsp;movie&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Movie(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;Level1.mp4&quot;</span>); <span style="color: #5E5E5E;">//Video de transicion al nivel 1</span>
&nbsp;&nbsp;movie2&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Movie(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;Level2.mp4&quot;</span>); <span style="color: #5E5E5E;">//Video de transicion al nivel 2</span>
&nbsp;&nbsp;movie3&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Movie(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;Level3.mp4&quot;</span>); <span style="color: #5E5E5E;">//Video de transicion al nivel 3</span>
&nbsp;&nbsp;creditos&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Movie(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;Creditos.mp4&quot;</span>); <span style="color: #5E5E5E;">//Video de creditos finales</span>
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Juego 1</span>
&nbsp;&nbsp;insectoF&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;insectoF.gif&quot;</span>); <span style="color: #5E5E5E;">///Fondo del nivel 1</span>
&nbsp;&nbsp;insectoF.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;insecto&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;insecto.gif&quot;</span>);<span style="color: #5E5E5E;">//Personaje nivel 1</span>
&nbsp;&nbsp;insecto.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;point&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;point2.gif&quot;</span>); <span style="color: #5E5E5E;">//Puntos a recolectar</span>
&nbsp;&nbsp;point.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Juego 2</span>
&nbsp;&nbsp;gravity&nbsp;=&nbsp;0.5;&nbsp;<span style="color: #5E5E5E;">//Gravedad</span>
&nbsp;&nbsp;background&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;fondo.gif&quot;</span>); <span style="color: #5E5E5E;">//Fondo del nivel 2</span>
&nbsp;&nbsp;background.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;alien&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;alien.gif&quot;</span>); <span style="color: #5E5E5E;">//Personaje del nivel 2</span>
&nbsp;&nbsp;alien.<span style="color: #CE94F0;">loop</span>();<span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;robot&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;enemy.gif&quot;</span>);<span style="color: #5E5E5E;">//Enemigo del nivel 2</span>
&nbsp;&nbsp;robot.<span style="color: #CE94F0;">loop</span>();<span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;alienJump&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;jumpy.gif&quot;</span>); <span style="color: #5E5E5E;">//Personaje del nivel 2 saltando</span>
&nbsp;&nbsp;alienJump.<span style="color: #CE94F0;">loop</span>();<span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;explosion&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;explosion.gif&quot;</span>); <span style="color: #5E5E5E;">//Explosion de colision</span>
&nbsp;&nbsp;explosion.<span style="color: #CE94F0;">loop</span>();<span style="color: #5E5E5E;">//Comienza la ejecucion del gif</span>
&nbsp;&nbsp;<span style="color: #5E5E5E;">//Juego 3</span>
&nbsp;&nbsp;platform&nbsp;=&nbsp;<span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;platform.png&quot;</span>);  fondo = <span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;fondoLvl3.png&quot;</span>); <span style="color: #5E5E5E;">//Fondo del nivel 3</span>
&nbsp;&nbsp;jumpR&nbsp;=&nbsp;<span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;jump0.png&quot;</span>);  jumpL = <span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;jump1.png&quot;</span>); <span style="color: #5E5E5E;">//Salto izquierda y derecha del personaje 3</span>
&nbsp;&nbsp;fallR&nbsp;=&nbsp;<span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;fall0.png&quot;</span>);  fallL = <span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;fall1.png&quot;</span>); <span style="color: #5E5E5E;">//Caida de salto izquierda y derecha del personaje 3</span>
&nbsp;&nbsp;disp&nbsp;=&nbsp;<span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;disparo.png&quot;</span>); dQR = <span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;dsr.png&quot;</span>); dQL = <span style="color: #CE94F0;">loadImage</span>(<span style="color: #008DAF;">&quot;dsl.png&quot;</span>); <span style="color: #5E5E5E;">//Personaje disparando y balas</span>
&nbsp;&nbsp;DQR&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;quietRight.gif&quot;</span>); DQR.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Personaje derecha parado</span>
&nbsp;&nbsp;DQL&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;quietLeft.gif&quot;</span>); DQL.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Personaje izquierda parado</span>
&nbsp;&nbsp;DWR&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;walksRight.gif&quot;</span>); DWR.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Personaje derecha caminando</span>
&nbsp;&nbsp;DWL&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;walksLeft.gif&quot;</span>);  DWL.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Personaje izquierda caminando</span>
&nbsp;&nbsp;enemyAnimation&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;enemy3.gif&quot;</span>); enemyAnimation.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Enemigo nivel 2</span>
&nbsp;&nbsp;ex&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Gif(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;explosion.gif&quot;</span>); ex.<span style="color: #CE94F0;">loop</span>(); <span style="color: #5E5E5E;">//Explosion de colision</span>
&nbsp;&nbsp;<span style="color: #5E5E5E;">// Estilo de texto</span>
&nbsp;&nbsp;pixelFont&nbsp;=&nbsp;<span style="color: #CE94F0;">createFont</span>(<span style="color: #008DAF;">&quot;PixelFont.ttf&quot;</span>, 35); <span style="color: #5E5E5E;">//Crear una variable para llamar al archivo de la fuente</span>
}

</pre></body></html>

## Menú se selección
El menú cero realizó dentro de draw() debido a que constantemente tiene que evaluarse el estado de la pantalla presente, Se ocupa la función if para direccionar de manera más rápida la evaluación de screen.

<html><body><pre>
<span style="color: #B813C0;">void</span> <span style="color: #CE94F0;"><b>draw</b></span>() { <span style="color: #5E5E5E;">//Menu de niveles</span>
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (screen == 0) { <span style="color: #5E5E5E;">//Selecion menu</span>
&nbsp;&nbsp;&nbsp;&nbsp;screen0();&nbsp;<span style="color: #5E5E5E;">//Menu</span>
&nbsp;&nbsp;}&nbsp;
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (screen == 1){ <span style="color: #5E5E5E;">//Selecion transcion nivel 1</span>
&nbsp;&nbsp;&nbsp;&nbsp;screen1();
&nbsp;&nbsp;&nbsp;&nbsp;alienX&nbsp;=&nbsp;100;
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (screen == 2){ <span style="color: #5E5E5E;">//Nivel 1</span>
&nbsp;&nbsp;&nbsp;&nbsp;screen2();
&nbsp;&nbsp;&nbsp;&nbsp;drawPoint();&nbsp;<span style="color: #5E5E5E;">//Dibujar puntos</span>
&nbsp;&nbsp;&nbsp;&nbsp;movePoint();&nbsp;<span style="color: #5E5E5E;">//Mover los puntos de forma aleatoria en  Y</span>
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (screen == 3){ <span style="color: #5E5E5E;">//Selecion transcion nivel 2</span>
&nbsp;&nbsp;&nbsp;&nbsp;screen3();
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (screen == 4){ <span style="color: #5E5E5E;">//Nivel 2</span>
&nbsp;&nbsp;&nbsp;&nbsp;screen4();
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (screen == 5){ <span style="color: #5E5E5E;">//Selecion transcion nivel 3</span>
&nbsp;&nbsp;&nbsp;&nbsp;screen5();
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (screen == 6){ <span style="color: #5E5E5E;">//Nivel 3</span>
&nbsp;&nbsp;&nbsp;&nbsp;screen6();
&nbsp;&nbsp;}
&nbsp;&nbsp;<span style="color: #00B080;">if</span>(screen &gt;= 7){ <span style="color: #5E5E5E;">//Presentacion creditos</span>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #00B080;">if</span> (loopF == 0){ <span style="color: #5E5E5E;">//Continuar con la ejecucion 1 vez</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">loop</span>();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;loopF++;
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;screen7();
&nbsp;&nbsp;}
}
</pre></body></html>

## Pantalla de inicio
En esta pantalla solo se muestra un gif, reproduce la música de entrada además de esperar a que se oprima cualquier tecla para continuar al video de transición del nivel 1.

<html><body><pre>
<span style="color: #B813C0;">void</span> screen0(){ <span style="color: #5E5E5E;">//Menu inicial</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">background</span>(0); <span style="color: #5E5E5E;">//Fondo en blanco</span>
&nbsp;&nbsp;<span style="color: #CE94F0;">image</span>(menu, 0, 0); 
&nbsp;&nbsp;songMenu.play();&nbsp;<span style="color: #5E5E5E;">//Reproduccion sonido inicial</span>
&nbsp;&nbsp;<span style="color: #00B080;">if</span> (<span style="color: #D13B82;">keyPressed</span>) { <span style="color: #5E5E5E;">//Continuar al video de transferencia 1 con cualquier tecla</span>
&nbsp;&nbsp;&nbsp;&nbsp;songMenu.pause();
&nbsp;&nbsp;&nbsp;&nbsp;screen&nbsp;=&nbsp;1;&nbsp;<span style="color: #5E5E5E;">//Seleccion de menu</span>
&nbsp;&nbsp;}
}
</pre></body></html>

<img width="600" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/94876975/225743290-e280e7ac-417c-4068-86d4-72a7d8a692da.gif">


