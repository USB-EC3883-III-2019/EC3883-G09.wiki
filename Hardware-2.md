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

## LED infrarrojo

<p align="justify">
El circuito de acondicionamiento del LED infrarrojo se muestra a continuación.
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/TOWERS/Circuito_infrarrojo.jpeg">
<br>
<em>Circuito del infrarrojo</em>
</p>

<p align="justify">
El circuito consta de un transistor que actúa como conmutador según la señal moduladora aplicada a la base, permitiendo el paso de la corriente por el LED y así, transmitiendo la señal.
</p>

## Receptor TSOP1136

<p align="justify">
Respecto al receptor, solo se colocó una resistencia entre la salida del sensor y tierra a manera de divisor de voltaje para bajar el nivel de señal. 
</p>



# Asignación de pines

* 