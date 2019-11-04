# Esquema general

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/diagrama-gneral.png" heigh="60" width="170">
<br>
<em>Diagrama de flujo del proceso por etapas</em>
</p>

# Etapa de mediciones

<p align="justify">
En la siguiente imagen se puede observar con mayor detalle el proceso de medicón. En ella, la columna de el medio representa el flujo principal del programa mientras que las columnas laterales representan los procesos de interrupciones y como afectan al programa principal. El proceso se repite dos veces e "i" representa la variable iterativa.
</p>

<p align="center">
<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/diagrama-mediciones.png">
<br>
<em>Diagrama de flujo de la etapa de mediciones</em>
</p>

<p align="justify">
En síntesis, el proceso se inicia habilitando una interrupción temporal que se encargará de cambiar el estado del trigger del <b><em>sonar</em></b> de alto a bajo cuando hayan transcurrido 50us. Posteriormente, el proceso principal se mantendrá en estado IDLE mientras la señal de echo no termine su proceso. La interrupción de tipo capture es la que se encarga de hacer el manejo de la señal de echo: cada vez que haya un flanco de subida o de bajada, se mide el tiempo transcurrido desde el último reset (la primera vez ocurre un error porque se empieza a contar desde que el programa comienza), pero solo se almacena la duración del echo cuando ocurre la interrupción por un flanco de bajada; posteriormente, se resetea el contador. Luego de que la interrupción generada por el flanco de bajada termina, el programa principal continua.
</p>

<p align="justify">
Como se mencionó en el parrafo anterior, para medir la duración (ancho temporal) de la señal de echo, se utilizó el módulo <em>Capture</em> de <em>Processor Expert</em> que emplea un contador cuya resolución depende del timeout que se le coloque. Dada la cantidad de bits que se dispone en la <a title="Comunicación serial" href="https://github.com/USB-EC3883-III-2019/EC3883-G09/wiki/Anteproyecto-SOLINDAR-pt.-1#env%C3%ADo-de-la-data-del-microcontrolador-al-pc" target="_blank">trama</a> definida para la comuniación serial, se configura el timeout a 4ms, lo que implica que la resolución del contador es de 61.035156us que al dividirlo entre 58 para llevarlo a centímetros, da como resultado que <b>la resolución con la que el sonar es capaz de medir distancias es aproximadamente 1.05cm.</b>
</p>

<p align="justify">
Respecto al <b><em>lidar</b></em>, puesto que el sensor se actualiza cada 50ms, se implementó una interrupción temporal que ocurre cada 60ms que habilita la medición; mientras la interrupción no ocurra, el programa permanece en estado IDLE. Esta interrupción se habilita antes de comenzar las mediciones y se deshabilita luego de concluir el proceso completo, es decir, luego de las iteraciones.  
</p>

<p align="justify">

</p>

# Movimiento del motor

<p align="justify">
Luego de que termine el proceso de medición, se procede al movimiento del motor. La <a title="Motor control" href="https://github.com/USB-EC3883-III-2019/EC3883-G09/wiki/Anteproyecto-SOLINDAR-pt.-1#control-del-motor-de-paso" target="_blank">secuencia</a> de las señales de control del motor se encuenta definida como un arreglo global y constante, denominado <em>steps</em> en el archivo <a title="Code" href="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/firmware/SOLINDAR/Sources/main.c" target="_blank">main.c</a>. En este mismo archivo, se define una variable global denominada <em>STEPS_MODE</em> a la que se le asigna el valor 1 si se desea que el motor se mueva a medios pasos o 0 si se desea que se mueva a pasos completos. Si se configura para que el motor se mueva a medios pasos, el arreglo steps se recorre de a uno en uno mienteas que si se configura para que se mueva a pasos completos, el arreglo se recorre de a dos en dos.
</p>

<p align="justify">
En cuanto a la resolución de los pasos, se tiene que el motor tiene que dar 96 medios pasos o 48 pasos completos para completar los 360°, esto implica que <b>el motor gira 3.75° cada medio paso o 7.5° cada paso completo.</b>
</p>

<p align="justify">
El motor se debe mover luego de que las mediciones se hayan realizado. Para garantizar esto y dado que el programa solo realiza dos mediciones, se implementó una interrupción temporal cada 150ms, tiempo suficiente para que las mediciones y el resto de procesos hayan culminado.
</p>

# Filtro

<p align="justify">
El filtro implementado calcula el promedio de las mediciones realizadas (dos). El filtro se puede activar y desactivar pulsando el botón PTA2 del DEMOQE128; al activarlo, se enciende el LED PTC1 y al desactivarlo, el LED se apaga. Cuando el filtro se encuentra desactivado, el valor que se envía por el puerto serial es el de la última medición.
</p>

# Enviar data

<p align="justify">
Para la comuniación serial entre el microcontrolador y la PC, se definió una trama para el envío de los datos que consta de 4 bytes que, además de incluir los datos, incluye bytes de cabecera para la sincronización.
</p>

<p align="center">
   <img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/anteproyecto/trama.png">
   <br>
   <em>Trama para el envío de datos. P: posición del motor. S: data del SONAR. L: data del LIDAR</em>
</p>
