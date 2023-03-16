## Propósito
Para alcanzar nuestro objetivo de controlar nuestro videojuego con nuestro acelerómetro, fue necesario realizar un código en ensamblador que describiese el comportamiento de un miro-controlador de PicoBlaze. Realizar este código tiene múltiples funciones dentro de nuestro proyecto, dentro de las cuales destacan: 
* Realizar la lectura del acelerómetro, los 16 bits para cada uno de los ejes
* Interpretar la información del acelerómetro y, acorde con nuestros intereses, decodificar dicha información. 
* Realizar la comunicación entre nuestro dato decodificado y el puerto serial
A continuación, describiremos en términos generales nuestro código en Ensamblador: 

## Código
### Declaración de Puertos

Declaramos los puertos que están relacionados con la comunicación con el puerto serial:

![image](https://user-images.githubusercontent.com/128020246/225716875-2c88d71e-0753-4ba0-bb52-b000bff3ec4f.png)

Declaramos, de igual forma, los puertos que utilizaremos para lectura del acelerómetro: 

![image](https://user-images.githubusercontent.com/128020246/225719175-46678ef1-8c9a-41c4-a23d-a80af9478cab.png)

Por último, declararemos el puerto de salida que será el puerto por el que se indiquen los leds que se encenderán en nuestro FPGA:

![image](https://user-images.githubusercontent.com/128020246/225720066-7934d93c-320d-4497-ac9d-1637179304a7.png)

### Declaración de registros

Declaramos los registros que usaremos para la comunicación serial: 

![image](https://user-images.githubusercontent.com/128020246/225721097-323c209e-43f9-48f6-9cbc-10f01aaced91.png)

Declaramos los registros para realizar la lectura del acelerómetro: 

![image](https://user-images.githubusercontent.com/128020246/225721782-c0cf41b6-9110-46f6-8c07-fee55da25e71.png)


