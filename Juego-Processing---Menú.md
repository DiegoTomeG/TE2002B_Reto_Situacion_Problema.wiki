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

void setup() {
  MiPuerto = new Serial(this, "COM13", 115200);
  size(988, 628); //Tamaño de la pantalla
  //Menu
  menu = new Gif(this, "menu.gif"); //Imagen de inicio del menu
  menu.loop();//Comienza la ejecucion del gif
  //Musica
  minim0 = new Minim(this); 
  songMenu = minim0.loadFile("songMenu.mp3"); //Cancion de inicio 
  minim1 = new Minim(this);
  songL1 = minim1.loadFile("songL1.mp3"); // Cancion del nivel 1
  minim2 = new Minim(this);
  songL2 = minim2.loadFile("songL2.mp3"); //Canciones del nivel 2
  exploteL2 = minim2.loadFile("explosion.mp3");
  minim3 = new Minim(this);
  songL3 = minim3.loadFile("songL3.mp3"); //Canciones del nivel 3
  exploteL3 = minim3.loadFile("explosion.mp3");
  //Seleccion de menu
  screen = 0; //Por default selecciona la pantalla de inicio
  //Videos
  movie = new Movie(this, "Level1.mp4"); //Video de transicion al nivel 1
  movie2 = new Movie(this, "Level2.mp4"); //Video de transicion al nivel 2
  movie3 = new Movie(this, "Level3.mp4"); //Video de transicion al nivel 3
  creditos = new Movie(this, "Creditos.mp4"); //Video de creditos finales
  //Juego 1
  insectoF = new Gif(this, "insectoF.gif"); ///Fondo del nivel 1
  insectoF.loop(); //Comienza la ejecucion del gif
  insecto = new Gif(this, "insecto.gif");//Personaje nivel 1
  insecto.loop(); //Comienza la ejecucion del gif
  point = new Gif(this, "point2.gif"); //Puntos a recolectar
  point.loop(); //Comienza la ejecucion del gif
  //Juego 2
  gravity = 0.5; //Gravedad
  background = new Gif(this, "fondo.gif"); //Fondo del nivel 2
  background.loop(); //Comienza la ejecucion del gif
  alien = new Gif(this, "alien.gif"); //Personaje del nivel 2
  alien.loop();//Comienza la ejecucion del gif
  robot = new Gif(this, "enemy.gif");//Enemigo del nivel 2
  robot.loop();//Comienza la ejecucion del gif
  alienJump = new Gif(this, "jumpy.gif"); //Personaje del nivel 2 saltando
  alienJump.loop();//Comienza la ejecucion del gif
  explosion = new Gif(this, "explosion.gif"); //Explosion de colision
  explosion.loop();//Comienza la ejecucion del gif
  //Juego 3
  platform = loadImage("platform.png");  fondo = loadImage("fondoLvl3.png"); //Fondo del nivel 3
  jumpR = loadImage("jump0.png");  jumpL = loadImage("jump1.png"); //Salto izquierda y derecha del personaje 3
  fallR = loadImage("fall0.png");  fallL = loadImage("fall1.png"); //Caida de salto izquierda y derecha del personaje 3
  disp = loadImage("disparo.png"); dQR = loadImage("dsr.png"); dQL = loadImage("dsl.png"); //Personaje disparando y balas
  DQR = new Gif(this, "quietRight.gif"); DQR.loop(); //Personaje derecha parado
  DQL = new Gif(this, "quietLeft.gif"); DQL.loop(); //Personaje izquierda parado
  DWR = new Gif(this, "walksRight.gif"); DWR.loop(); //Personaje derecha caminando
  DWL = new Gif(this, "walksLeft.gif");  DWL.loop(); //Personaje izquierda caminando
  enemyAnimation = new Gif(this, "enemy3.gif"); enemyAnimation.loop(); //Enemigo nivel 2
  ex = new Gif(this, "explosion.gif"); ex.loop(); //Explosion de colision
  // Estilo de texto
  pixelFont = createFont("PixelFont.ttf", 35); //Crear una variable para llamar al archivo de la fuente
}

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


