### Generación de _your_program.vhd_

Una vez listo nuestro archivo psm (código en ensamblador), realizamos el procedimiento correspondiente para generar nuestro equivalente en VHDL:
* Lo primero que debemos realizar es asegurarnos que nuestro archivo psm tenga el nombre de _your_program_. 

![image](https://user-images.githubusercontent.com/128020246/225750189-c476ea55-4b6e-4a8d-85fc-9ec46dcef417.png)


**NOTA:** Es importante mencionar que no es esencial que nuestro archivo psm tenga dicho nombre, pero eventualmente será necesario para realizar el alambrado correspondiente entre componentes en vivado. 

* Una vez listo nuestro psm, usaremos la aplicación **kcpsm6** y el archivo **ROM_form** proporcionados por nuestro profesor para generar nuestro archivo.

![image](https://user-images.githubusercontent.com/128020246/225750777-33df9425-9b01-4583-9173-30e1998ffef5.png)

* Abriremos la aplicación **kcpsm6** y escribimos el nombre de nuestro archivo:

![image](https://user-images.githubusercontent.com/128020246/225754059-2363c461-0e0a-480f-bf99-f0a7b79e6763.png)
 
En caso de existir errores de sintaxis, la aplicación nos avisará antes de poder generar el archivo .vhd

**NOTA:** Es importante que la aplicación **kcpsm6** y el archivo **ROM_form** estén en la misma ubicación que nuestro archivo psm. 

* Después de realizar cada uno de los pasos previamente descritos, habremos generado nuestro archivo .vhd:

![image](https://user-images.githubusercontent.com/128020246/225754818-b903799a-d73b-4d46-8781-a3ce068d8242.png)


### Proyecto en VHDL

Procedemos ahora a generar nuestro proyecto en vivado (VHDL), el cual nos permitirá realizar la comunicación serial entre el acelerómetro y nuestra computadora. Para ello, utilizamos los archivos que usamos para la _Actividad 5.1. Módulo UART_ y la _Actividad 5.2 Módulo SPI - ADXL 345_


### Top_level

### Esquemático

### Generación de bitstream

### Programación de FPGA

