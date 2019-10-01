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

## Medición del sensor infrarojo (LIDAR)
<p align="justify"> 
El sensor infrarojo a utilizar es analógico. Dado el comportamiento no lineal de la salida de voltaje en función de la distancia medida, se utilizará la resolución máxima posible del ADC (12 bits). Se evaluará la necesidad de caracterizar el sensor para tener una tabla de valores para comparar según el dato medido ya que, por su respuesta, no es posible determinar una expresión cerrada (ecuación) de la relación voltaje/distancia. Debido a esto, se evaluará la posibilidad de determinar la distancia con el microcontrolador o si resulta más conveniente determinarla en la PC, dada la capacidad de computo y tiempo que el proceso requiere.
</p>