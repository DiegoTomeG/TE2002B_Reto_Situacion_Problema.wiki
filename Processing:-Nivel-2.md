Para la creación del nivel 2, se busco que se tuviera una dificultad mayor a la del nivel 1 ya que conforme avancemos de nivel va a ser más difícil y también se va a tener una mayor jugabilidad. Por lo que para este nivel decidimos hacer un juego que tuvieras que ir saltando al enemigo y conforme avanzará el tiempo, el enemigo fuera más y más rápido, añadimos que se pudiera mover el personaje para que pudieras calcular mejor el salto y también la tecla "space bar" que funciona para realizar el salto. 

## Objetivo


## Comienzo del código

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


## Movimiento del personaje

## Relación con el puerto serial

## Sistema de colisión

## Puntuación