### Generación de _your_program.vhd_

Una vez listo nuestro archivo psm (código en ensamblador), realizamos el procedimiento correspondiente para generar nuestro equivalente en VHDL:
* Lo primero que debemos realizar es asegurarnos que nuestro archivo psm tenga el nombre de _your_program_. 

![image](https://user-images.githubusercontent.com/128020246/225750189-c476ea55-4b6e-4a8d-85fc-9ec46dcef417.png)


**NOTA:** Es importante mencionar que no es esencial que nuestro archivo psm tenga dicho nombre, pero eventualmente será necesario para realizar el alambrado correspondiente entre componentes en vivado. 

* Una vez listo nuestro psm, usaremos la aplicación **kcpsm6** y el archivo **ROM_form** proporcionados por nuestro profesor para generar nuestro archivo.

![image](https://user-images.githubusercontent.com/128020246/225750777-33df9425-9b01-4583-9173-30e1998ffef5.png)

* Abriremos la aplicación **kcpsm6** y escribimos el nombre de nuestro archivo:

<img width="700" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225754059-2363c461-0e0a-480f-bf99-f0a7b79e6763.png>

En caso de existir errores de sintaxis, la aplicación nos avisará antes de poder generar el archivo .vhd

**NOTA:** Es importante que la aplicación **kcpsm6** y el archivo **ROM_form** estén en la misma ubicación que nuestro archivo psm. 

* Después de realizar cada uno de los pasos previamente descritos, habremos generado nuestro archivo .vhd:

![image](https://user-images.githubusercontent.com/128020246/225754818-b903799a-d73b-4d46-8781-a3ce068d8242.png)


### Proyecto en VHDL

Procedemos ahora a generar nuestro proyecto en vivado (VHDL), el cual nos permitirá realizar la comunicación serial entre el acelerómetro y nuestra computadora. Para ello, utilizamos los archivos que usamos para la _Actividad 5.1. Módulo UART_ y la _Actividad 5.2 Módulo SPI - ADXL 345_.

* Cuando creamos nuestro proyecto, es importante que seleccionemos la Arty como nuestra FPGA, pues más adelante realizaremos la programación de la tarjeta: 


<img width="700" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src=https://user-images.githubusercontent.com/128020246/225757473-9c57961a-9ed3-4e3f-bdd9-5bf4052b315b.png>

### Top_level

Una vez creado nuestro proyecto, agregaremos los elementos de las actividades previamente mencionadas. A continuación, mostraremos la entidad Top_level:

#### Entity

![image](https://user-images.githubusercontent.com/128020246/225759500-5962df0b-8269-45b3-a333-2191757fc697.png)

#### Declaración de signals

Tal como hemos mencionado, nuestro archivo Top_level es el encargado de reunir y alambrar cada uno de los componentes que permitirán el funcionamiento de nuestro programa en Vivado, es por ello, que dentro de la _architecture_ utilizaremos signals que nos permitirán enlazar o alambrar los componentes entre sí: 

![image](https://user-images.githubusercontent.com/128020246/225762159-a788136b-634a-4c2f-9a66-73589c84a3e5.png)


#### Alambrado de componentes (Port Map)

Posteriormente, utilizando las signals que declaramos previamente, declaramos cada uno de los componentes de nuestro Top_level y procedemos a enlazar:

![image](https://user-images.githubusercontent.com/128020246/225763337-7262b5b6-b653-4f2d-940d-fef93678831d.png)

**NOTA:** Se incluyen una carpeta ZIP con todos los códigos del proyecto, en la sección _<> Code_ del proyecto. 

### Esquemático

Tras realizar la conexión entre componentes de nuestro Top_level, procedemos a generar nuestro esquemático con el objetivo de visualizar con mayor claridad el alambrado previamente elaborado: 

![image](https://user-images.githubusercontent.com/128020246/225764552-b5c4f997-adea-4a3b-9bd1-58a735bc5eb7.png)


### Generación de bitstream

Una vez listo nuestro alambrado entre componentes en la entidad Top_level y, después de haber visualizado nuestro esquemático para corroborar que nuestro código haya sido descrito apropiadamente, procedemos a generar nuestro bitstream para posteriormente realizar la programación de nuestro programa en la FPGA. Para ello, debemos realizar la declaración de pines para cada una de las entradas y salidas de nuestro programa: 


![image](https://user-images.githubusercontent.com/128020246/225766806-1a6527ec-8040-47a1-98be-c9a82bf23e4a.png)

### Programación de FPGA

Finalmente, si el bitstream se generó apropiadamente, realizaremos la programación de la tarjeta abriendo la sección _Open Hardware Manager_ y, una vez dentro, buscaremos el archivo .bit que se genera dentro de la carpeta del proyecto.


