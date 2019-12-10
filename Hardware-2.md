# Microcontrolador

<p align="justify">
Como elemento principal para el procesamiento del proyecto, se utilizó el microcontolador 
<a title="Datasheet" href="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/datasheets/MC9S08QE128RM.pdf" target="_blank">MC9S08QE128</a>, 
junto con la tarjeta de desarrollo 
<a title="Wikitronica" href="http://wikitronica.labc.usb.ve/index.php/Tarjeta_de_Desarrollo_-_DEMOQE128"  target="_blank">DEMOQE128</a>. 
</p>

<p align="center">
<img src="http://wikitronica.labc.usb.ve/images/thumb/5/54/DEMOQE128%2BMC9S08QE128.png/278px-DEMOQE128%2BMC9S08QE128.png">
<br>
<em>Microcontrolador DEMOQE128</em>
</p>

# Circuitos de alimentación y acondicionamiento

<p align="justify">
Para la <em><b>alimentación</b></em> de los circuitos integrados, sensores y motor, se utiliza un circuito regulador como el que se muestra a continuación.
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/regulador.png">
<br>
<em>Circuito de alimentación</em>
</p>

<p align="justify">
El circuito consta de un diodo de potencia que se conecta a la fuente y al regulador de 5 voltios, además de capacitores que eliminan el rizado de los voltajes de salida y de entrada. Los capacitores de 10 y 100uF son electrolíticos, el del 100pF es de tántalo.
</p>

## LED infrarrojo (emisor)

<p align="justify">
El circuito de acondicionamiento del LED infrarrojo se muestra a continuación.
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/TOWERS/Circuito_infrarrojo.jpeg">
<br>
<em>Circuito del infrarrojo</em>
</p>

<p align="justify">
El circuito consta de un transistor que actúa como conmutador según la señal moduladora aplicada a la base, permitiendo el paso de la corriente por el LED y, así, transmitiendo la señal.
</p>

## Receptor

<p align="justify">
Se utilizó el sensor <a title="Datasheet" href="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/datasheets/TSOP1136.pdf" target="_blank">TSOP1136</a>.
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/TOWERS/TSOP1136.jpg">
<br>
<em>Receptor infrarrojo</em>
</p>

<p align="justify">
El sensor recibe señales digitales con una portadora de 36KHz. A su salida se encuentra la señal digital invertida y sin portadora. Para este caso, solo se colocó una resistencia entre la salida del sensor y tierra a manera de divisor de voltaje para bajar el nivel de señal. 
</p>

# Asignación de pines
 
<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/TOWERS/pinlayout.png" heigh="620" width="467">
<br>
<em>Asignación de pines</em>
</p>
