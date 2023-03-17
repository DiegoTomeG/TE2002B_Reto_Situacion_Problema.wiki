## Introducción del reto

Como principal situación del juego fue el realizar un juego creado en el programa de processing que tuviera un buen diseño y jugabilidad adecuada, al igual que el reto buscaba implementar los conocimientos que tuvimos durante las 5 semanas del bloque. Poniendo a prueba nuestro conocimiento sobre el lenguaje de VHDL y Picoblaze; por lo que con la ayuda de la tarjeta Arty y un acelerómetro tendríamos que hacer la conexión serial adecuada con los puertos y con ello hacer que la tarjeta Arty funcionaria como un sensor el cual pudiera captar movimientos para el videojuego. Hacer la conexión adecuada con Vivado y PicoBlaze para que en conjunto pudieran trabajar en un mismo archivo de vivado lo que haría que nuestra tarjeta quedará ya programada con el alambrado correcto, generando una conexión serial con processing también y verificar en el programa de Putty si se esta ejecutando y captando las posiciones de los ejes de la tajeta y funcionará finalmente como un sensor de movimiento para controlar los movimientos del personaje en el juego de processing.

## Especificaciones del reto

* **Processing:** Crear un juego que contenga imágenes, fondo, musica de fondo y tenga una jugabilidad adecuada, así como un sistema de puntaje, contará con dos jugadores o puede ser solo un juego pero que se pueda jugar tanto con la tarjeta Arty como con el teclado de la computadora.

* **PicoBlaze Lenguaje ensamblador:** Realizar un código en lenguaje ensamblador que permita realizar la lectura de datos de un acelerómetro, interpretarla y entregar una salida por puerto serial indicando el movimiento de nuestros personajes del juego de processing. 

* **Vivado VHDL:** Crear un proyecto en vivado que, en conjunto con el código en lenguaje ensamblador y otros archivos .vhd nos permitan realizar la programación de nuestra FPGA con el objetivo de controlar las acciones del juego directamente desde el acelerometro. 

* **Conexión serial:** Hacer la correcta conexión serial con processing para que processing pueda recibir que movimientos va a querer identificar para los ejes de la tarjeta ARTY, de esta forma la arty va a poder ser manejada como un sensor con ayuda del acelerómetro para que pueda funcionar como un mando para el juego.

* **Putty:** Hacer la conexión serial con la ejecución de vivado para observar que se estan mostrando las posiciones de los ejes de la Arty correctamente cuando se hace el movimiento de esta continuamente.