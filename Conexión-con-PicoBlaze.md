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


### Inicio del programa

**Loop**
Iniciamos nuestro programa llamando a la sub-rutina delay_1s con el objetivo de disminuir la velocidad con la que vamos realizando la lectura de los datos del acelerómetro.

Para nuestro videojuego, únicamente incluiremos movimientos de izquierda a derecha, por lo que no necesitamos de mucha precisión y por ello basta con realizar un COMPARE a un solo eje (en este caso el eje X). Recordemos que los datos del acelerómetro son de 16 bits, no obstante, realizaremos el COMPARE con los bits más significativos puesto que son estos los de menor sensibilidad, lo que resulta en mayor facilidad para controlar el FPGA.

![image](https://user-images.githubusercontent.com/128020246/225731420-c882cc40-26ab-4c91-ab6d-26cfb8ab7ac1.png)

**delay_1s**

A continuación se muestran la sub-rutina **delay_1s** que nos permitirá disminuir la velocidad en la que se leen los datos del acelerómetro: 

![image](https://user-images.githubusercontent.com/128020246/225745345-0194a204-9a19-4d83-8703-3c4a78912990.png)

#### Salidas

**Salida0**

Tal como podemos observar en el la sección **loop**, cuando se cumple alguna de las condiciones se llama a la subrutina **Salida0** en donde mandará un dato "R" por puerto serial:

![image](https://user-images.githubusercontent.com/128020246/225745460-5c607d63-b301-42b9-9c56-fcde72cd33a5.png)

**Salida1**

Igual que en la salida 0, en esta subrutina se asigna el valor de "L" al registro **DatoSerial**. Este registro se mandará por el puerto serial:

![image](https://user-images.githubusercontent.com/128020246/225745491-9632a209-24ed-4994-9dfa-6628cf5d0532.png)

**tx_uart**

Por último, incluimos la sección de código de la subrutina **tx_uart**, la cual es la encargada de mandar los datos por el puerto serial:

![image](https://user-images.githubusercontent.com/128020246/225745946-5c2cb164-d01b-4f3c-97b4-071362673b36.png)
