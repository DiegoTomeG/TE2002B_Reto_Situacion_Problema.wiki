## Relacion con el puerto serial
Para la lectura del puerto serial se necesita la librería processing.serial.*  de la cual es necesario crear un objeto del tipo serial que en este caso fue llamado “MiPuerto”; dentro del setup() se agregan las características correspondientes al nombre del puerto y la velocidad de transmisión. 

<html><body><pre>
&nbsp;&nbsp;MiPuerto&nbsp;=&nbsp;<span style="color: #B813C0;">new</span> Serial(<span style="color: #B813C0;">this</span>, <span style="color: #008DAF;">&quot;COM13&quot;</span>, 115200);
</pre></body></html>

Siempre y cuando el puerto serial esté habilitado la lectura de datos se hará por medio de una variable char escrita como Letra, y mostrada dentro de processing en la salida del puerto. Para poder ocupar esta variable dentro del movimiento es necesario respaldarla dentro de otra que sea global en este caso LetraNew debido a que si se omite este procedimiento la lectura de datos tardará por el delay programado en el ensamblador.

<html><body><pre>
<span style="color: #B813C0;">void</span> serialEvent(Serial p) {
&nbsp;&nbsp;<span style="color: #00B080;">while</span> (MiPuerto.available() == 1) {
&nbsp;&nbsp;&nbsp;Letra&nbsp;=&nbsp;MiPuerto.readChar();
&nbsp;&nbsp;&nbsp;<span style="color: #CE94F0;">print</span>(Letra);
&nbsp;&nbsp;}
&nbsp;&nbsp;LetraNew&nbsp;=&nbsp;Letra;
}
</pre></body></html>

## Puntos aleatorios

## Puntuacion
