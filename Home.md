## Introducción del reto

El reto consistió en elaborar y diseñar un juego por medio del lenguaje gráfico en processing que ocupase un acelerómetro, la intención es implementar los conocimientos obtenidos durante las 5 semanas del bloque de Diseño con lógica programable, en donde aprendimos a ocupar el FPGA Arty y configurarlo a través del entorno de desarrollo Vivado. Durante el desarrollo fue necesario realizar la programación en ensamblador que relacionara los puertos con el procesador, utilizar el lenguaje VHDL para describir y moldear componentes así como realizar conexiones en PicoBlaze.

## Especificaciones del reto

* **Processing:** Crear un juego que contenga imágenes, fondo, musica y que cuente con una jugabilidad adecuada, así como un sistema de puntaje. El juego podrá contar con dos jugadores o, en dado caso, un solo jugador pero permitiendo controlar los movimientos tanto con tarjeta Arty como con el teclado de la computadora.

* **PicoBlaze Lenguaje ensamblador:** Realizar un código en lenguaje ensamblador que permita realizar la lectura de datos de un acelerómetro, interpretarla y entregar una salida por puerto serial indicando el movimiento de nuestros personajes del juego de processing. 

* **Vivado VHDL:** Crear un proyecto en vivado que, en conjunto con el código en lenguaje ensamblador y otros archivos .vhd nos permitan realizar la programación de nuestra FPGA con el objetivo de controlar las acciones del juego directamente desde el acelerometro. 

* **Conexión serial:** Hacer la correcta conexión serial con processing para que processing pueda recibir que movimientos va a querer identificar para los ejes de la tarjeta ARTY, de esta forma la arty va a poder ser manejada como un sensor con ayuda del acelerómetro para que pueda funcionar como un mando para el juego.

* **Putty:** Hacer la conexión serial con la ejecución de vivado para observar que se estan mostrando las posiciones de los ejes de la Arty correctamente cuando se hace el movimiento de esta continuamente.