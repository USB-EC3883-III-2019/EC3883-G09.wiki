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

# Sonar

<p align="justify">
Se utilizó el sensor ultrasónico <a title="Datasheet" href="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/datasheets/SRF05%20Technical%20Documentation.pdf" target="_blank">SRF05</a>. 
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/ultrasonic.jpg" heigh="325" width="246">
<br>
<em>Sensor ultrasónico SRF05</em>
</p>


Este sensor es digital, funciona con una lógica de 5V y tiene 5 terminales: 
<ul>
<li><b>Vcc</b>: alimentación de 5V.</li>
<li><b>GND</b>: tierra.</li>
<li><b>Trigger</b>: terminal donde se envía señal que activa el sensor. Debe estar en alto por al menos 10us.</li>
<li><b>Echo</b>: terminal donde se recibe la señal de eco.</li>
<li><b>Do not connect</b>: no conectado.</li>
</ul>

<p align="justify">
<b>Funcionamiento</b>: para activar el sensor, hay que aplicar una señal digital en alto por al menos 10us. Luego de esto, el sonar envía una onda ultrasónica correspondiente a un tren de 8 pulsos a 40KHz. Posteriormente, la señal de echo se pone en alto hasta que se recibe la onda reflejada. Si no se recibe la onda reflejada (no hay objetos en el rango del sensor) la señal de echo se mantiene en alto hasta haber transcurrido 36ms. Se deben esperar al menos 10ms luego de que la señal de echo cambia a estado bajo para poder realizar otra medición (activar el trigger). Para determinar la distancia en centímetros, se mide la duración de la señal echo en estado alto en microsegundos y se divide entre 58.
</p>

# Lidar 

<p align="justify">
Se utilizó el sensor infrarrojo <a title="Datasheet" href="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/datasheets/GP2Y0A21YK.pdf" target="_blank">GP2Y0A21YK</a>. 
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/infrared.jpg" heigh="270" width="211">
<br>
<em>Sensor infrerrojo GP2Y0A21YK</em>
</p>

Este sensor es analógico, se alimenta con 5V y tiene 3 terminales: 
<ul>
<li><b>Vcc</b>: alimentación de 5V.</li>
<li><b>GND</b>: tierra.</li>
<li><b>Analog output</b>: salida analógica.</li>
</ul>

<p align="justify">
<b>Funcionamiento</b>: el voltaje que se obtiene en la salida analógica del sensor es convertido a distancia mediante una curva que se obtiene mediante la caracterización del sensor. El sensor actualiza la salida aproximadamente cada 50ms.
</p>

<p align="justify">
Como la salida del sensor es analógica, hay que hacer uso del ADC del microcontrolador y esto implica que hay que multiplicar por constantes para llevar el dato a voltaje, ya sea en el microcontrolador o en una PC. Para evitar esto, se caracterizó el sensor directamente con los datos del ADC y se eleboró la curva respuesta en función de los datos del ADC y la distancia en centímetros. El resultado de la caracterización fue la siguiente ecuación: <b>distancia = 24067*x^(-1.011)</b>, donde x es el dato del ADC.
</p>

# Motor

<p align="justify">
Se utilizó un motor de pasos y un 
<a title="Schematic" href="https://github.com/ncertad/USB-EC3883/blob/master/docs/hardware/Stepper_motor_LabC/Control_Digital_Discreto/Stepper%20Motor%20Driver%20Schematic.pdf" target="_blank">driver<a>,
 ambos con alimentación de 5V, de manera que se controla con una combianción de señales digitales provenientes del microcontrolador
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/motor-driver.jpg" heigh="534" width="300">
<br>
<em>Motor con plataforma para sensores (derecha) y driver (izquierda)</em>
</p>

# Circuito de alimentación y acondicionamiento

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

<p align="justify">
El circuito de <em><b>protección</em></b>, utilizado para las señales de entrada del microcontrolador (echo del sonar y voltaje del lidar), se muestra a continuación.
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/preteccion.png">
<br>
<em>Circuito de protección</em>
</p>

<p align="justify">
El circuito consta de un buffer realizado a partir de uno de los 4 op amps del integrado LM324. Además, se utiliza un capacitor electrolítico en la entrada de alimentación del integrado para evitar el rizado. La función del buffer es limitar la corriente que proviene de los sensores. A la salida del buffer se implementa un divisor de voltaje que se encarga de disminuir el voltaje proveniente de los sensores ya que ambos superan los 3V que soporta el microcontrolador.
</p>

<p align="justify">
Además, se colocó un capacitor de 100uF en los terminales de VCC de cada sensor para mitigar la variaciones que puedan surgir por el consumo de corriente del motor.
</p>

# Asignación de pines

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/pin_layout.png" heigh="620" width="467">
<br>
<em>Asignación de pines del microcontrolador</em>
</p>
