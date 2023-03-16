## Objetivo
El desarrollo del nivel 1 consiste en el que el personaje principal (insecto) debe recolectar 5 esferas de manera aleatoria para adquirir puntos la idea principal de este nivel es permitir al jugador comprender el funcionamiento del acelerómetro dentro de los controles el videojuego.
## Comienzo del codigo
La pantalla comienza con el personaje posicionado en las coordenadas (0,0) y un score (scoreL1) de 0, Además de ello se llaman las funciones moveInsecto() que determina el movimiento del personaje y a showScoreL1() mostrando las puntuaciones iniciales así como el valor en tiempo real del acelerómetro.

`//void screen2(){
  background(0);
  songL1.play();
  image(insectoF, 0, 0, 988,628);
  image(insecto, insectoX, insectoY, 150, 150);
  moveInsecto();
  showScoreL1();
  if(scoreL1 >= 5){
   songL1.pause();
   screen = 3;
  }
}`