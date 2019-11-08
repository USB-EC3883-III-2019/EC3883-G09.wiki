<p align="center">
Elaboración de un sonar-lidar de dos dimensiones, de bajo costo y de fusión sensorial.
</p>
<p align="center">
  <img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/anteproyecto/SOLINDAR.png" height="320" width="290">
<br>
<em>Modelo SOLINDAR</em>
</p>

# Requerimientos del proyecto
* Rango de operación: 30 a 80 cm
* Frecuencia de actualización mas alta permitida por el hardware
* Definir un protocolo de comunicación
* Implementación de un filtro de datos en el microcontrolador
* GUI que permita visualizar el mapa 2D con opción de seleccionar la procedencia de la data (sonar, lidar o fusión), la posición actual y guardar los datos en un log


# Recursos
* Microcontrolador: [DEMOQE128](http://wikitronica.labc.usb.ve/index.php/Tarjeta_de_Desarrollo_-_DEMOQE128)
* Sensor ultrasónico: [SRF05](https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/datasheets/SRF05%20Technical%20Documentation.pdf)
* Sensor infrarojo: [GP2Y0A21YK](https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/datasheets/GP2Y0A21YK.pdf)
* Módulo bluetooth: [eb501-SER](https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/datasheets/A7-UM-ebSerial.pdf)
* Motor de pasos

# Metodología

<p align="justify"> 
El siguiente diagrama de bloques muestra una vista general del funcionamiento del sistema. Las siguientes secciones explican cada uno de los bloques.
</p>
<p align="center">
  <img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/anteproyecto/diagrama%20general.png" height="443" width="180">
<br>
<em>Diagrama de bloques general</em>
</p>


## Control del Motor de paso
<p align="justify">
El motor tiene un driver que se controla con señales digitales para dar los pasos. La tabla de los pasos se muestra a continuación.
</p>
<p align="center">
   <img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/anteproyecto/Se%C3%B1ales%20de%20control%20del%20motor.png" heigh="2822" width="670">
   <br>
   <em>Señales de control para el motor. Izquierda: un paso. Derecha: medios pasos.</em>
</p>
<p align="justify">
Para implementar el control de el motor basado en la tabla, se almacenarán los valores de la tabla en un arreglo en la memoria del microcontrolador. Se utilizará una variable como contador que se incrementa a medida que el motor da un paso que, además de servir para saber la posición del motor en el momento, mediante la operación módulo 4 (módulo 8 si se trabaja a medios pasos) se pueda saber la señal que hay que aplicar para dar el siguiente paso. Cuando el contador llegue a su máximo, se invierte el sentido de giro y se repite el mismo proceso. Se evaluará la opción de cambiar la dirección de giro manualmente, por hardware o en la interfaz en la PC.
</p>

## Medición del sensor infrarojo (LIDAR)
<p align="justify"> 
El sensor infrarojo a utilizar es analógico. Dado el comportamiento no lineal de la salida de voltaje en función de la distancia medida, se utilizará la resolución máxima posible del ADC (12 bits). Se evaluará la necesidad de caracterizar el sensor para tener una tabla de valores para comparar según el dato medido ya que, por su respuesta, no es posible determinar una expresión cerrada (ecuación) de la relación voltaje/distancia. Debido a esto, se evaluará la posibilidad de determinar la distancia con el microcontrolador o si resulta más conveniente determinarla en la PC, dada la capacidad de computo y tiempo que el proceso requiere.
</p>

## Medición del sensor ultrasónico (SONAR)

<p align="justify">
El sensor ultrasónico es digital. Para activarlo, hay que aplicar una señal digital en alto (HIGH) por al menos 10us en la terminal de "trigger". Para esto, se utilizará un pin I/O del microcontrolador donde, luego de que la señal se ponga en alto, se habilite una interrupción temporal de 10us y, luego de este tiempo, la señal se pone en bajo (LOW) y se deshabilite la interrupción.
</p>
<p align="justify">
Para medir el tiempo que dura la señal de "echo", se utilizará un pin del microcontrolador donde implementará una interrupción por eventos de tal manera que, cuando se detecte el flanco de subida, el contador se reinicie y, cuando se detecte el flanco de bajada, se determine el tiempo en microsegundos. Para reducir el tamaño de la data a enviar, se hará el calculo de la distancia (dividir el tiempo en microsegundos entre 58) en el microcontrolador.
</p>
<p align="justify">
<b>Nota:</b> hay que tener en cuenta que el sensor trabaja con señales digitales de 5V y el microcontrolador de 3.3V. Se debe adaptar el hardware en función de esto.
</p>

## Filtrar los datos
<p align="justify">
Se implementará un filtro de datos de tipo "moving average" (promedio). En primera instancia, se considerará tomar 5 muestras en cada paso del motor, sin embargo, esto puede cambiar según el desempeño global del sistema.
</p>

## Envío de la data del microcontrolador al PC
<p align="justify">
Para la comunicación entre el microcontrolador y la PC se utilizará el modulo bluetooth, conectándolo al microcontrolador por el puerto serial mediante la interfaz DB9 RS232. Se define una trama para el envío de los datos que consta de 4 bytes que, además de incluir los datos, incluye bytes de cabecera para la sincronización.
</p>

<p align="center">
   <img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/anteproyecto/trama.png">
   <br>
   <em>Trama para el envío de datos. P: posición del motor. S: data del SONAR. L: data del LIDAR</em>
</p>

<p align="justify">
La comunicacion serial sera manejada a traves de la libreria PySerial con la interfaz grafica. 
</p>


## Interfaz Grafica 

<p align="justify">
La interfaz grafica se realizara utilizando la framework de python PyQt5, en conjunto con las librerias especializadas para graficas y manipulacion de matrices, Matplotlib y Numpy, respectivamente. El desentramado como la sincronizacion con el dispositivo serial se llevara a cabo con la libreria PySerial, que en directa comunicacion con la interfaz grafica, graficaran los datos, punto a punto, en un grafico polar generado usando Matplotlib. La interfaz de ser capaz de reconstruir punto a punto los obstaculos detectados por ambos sensores, segun lo permita la resolucion. Asi mismo, se graficara tambien la reconstruccion a partir de la combinacion de la data de ambos sensores. 
</p>

<p align="justify"> 
Una primera aproximacion al diseno de la interfaz se muestra en la siguiente imagen. 
</p> 

<p align="center">
   <img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/anteproyecto/interface.jpeg" heigh="2822" width="670">
   <br>
   <em>Diseño de la interfaz.</em>
</p>

