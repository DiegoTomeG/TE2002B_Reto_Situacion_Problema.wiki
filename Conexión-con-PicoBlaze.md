## Propósito
Para alcanzar nuestro objetivo de controlar nuestro videojuego con nuestro acelerómetro, fue necesario realizar un código en ensamblador que describiese el comportamiento de un miro-controlador de PicoBlaze. Realizar este código tiene múltiples funciones dentro de nuestro proyecto, dentro de las cuales destacan: 
* Realizar la lectura del acelerómetro, los 16 bits para cada uno de los ejes
* Interpretar la información del acelerómetro y, acorde con nuestros intereses, decodificar dicha información. 
* Realizar la comunicación entre nuestro dato decodificado y el puerto serial
A continuación, describiremos en términos generales nuestro código en Ensamblador: 

## Código
### Declaración de Puertos

![image](https://user-images.githubusercontent.com/128020246/225716875-2c88d71e-0753-4ba0-bb52-b000bff3ec4f.png)
