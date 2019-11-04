

## Libreria  

La comunicacion serial se realizo utilizando la libreria Pyserial. Esta libreria provee de una API que hace facil el manejo de la data obtenida por puerto serial. Utiliza la clase "bytes" para representar y operar sobre data adquirida desde un puerto serial. Sobre esta clase es posible realiza operaciones bit a bit (bitwise) lo que permite realizar facilmente el desentramado de la data recibida. 

## Desentramado 

El desentramado se realiza utilizando la rutina "receiveData". Esta rutina adquiere la data a traves de la instancia del puerto serial provista por la libreria Pyserial y lee el tamano de una trama completa. Antes de empezar a desentramar, se verifica que la trama obtenida este alineada correctamente. Si esto es asi, se procede a realizar el desentramado y asignacion de los valores para la posicion, sonar y lidar. Por el contrario, si no esta alineada, se procede a llamar la rutina "synchronize" para realizar el alineamiento. 



```python
def receiveData(dataSerial):
    
    ... 
    f = dataSerial.read(4) # lectura de la trama
    ...


    if f[0] & 0x80 == 0: #verificacion de aliniamiento 
        ...

    else:
        synchronize(dataSerial)

    return (pos,s,l)

```

La rutina "synchronize" se encarga de sincronizar la data adquiriendo un byte por vez hasta que obtiene un byte con el primer bit en 0. Una vez esto ocurre se realiza la lectura de 3 bytes adicionales, con el proposito de desechar la trama parcialmente leida, y se retorna el control de la comunicacion a la rutina "receiveData".

```python

def synchronize(dataSerial):
    """ Synchronize data received from serial port
    """
    while 1:
        f = dataSerial.read(1) # 1 byte por vez 
        if f[0] & 0x80 == 0: #verificacion
            dataSerial.read(3) # resto de la trama 
            break
```

<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/dia1.PNG" class="img"/>

<style>
.img{
   margin-left:auto;
   margin-right:auto;
   display:block;
}
</style>


## Interfaz Grafica 

Para realizar la interfaz grafica se utilizó la libreria PyQt5 en conjunto con Matplotlib y Numpy para realizar la parte de los graficos. 

La libreria utiliza una superclase QMainWindow que tiene el proposito de ser heredada a la clase que formara la estructura de la interfaz. La clase "Window" en este caso es una subclase de la clase QMainWindow, y en cuyo constructor de clase ( el metodo __init__() de la clase) se definen todos los elementos que van a estar contenidos dentro de la interfaz. Entre estos elementos estan los botones, menus desplegables, e incluyendo la instancia del grafico que vamos a mostrar. 

```python
class Window(QMainWindow): 
    def __init__(self):
        super().__init__()

        #Status bar 
        self.file_menu = QtWidgets.QMenu('&File', self)
        self.file_menu.addAction('&Quit', self.fileQuit,
                                 QtCore.Qt.CTRL + QtCore.Qt.Key_Q)
        self.file_menu.addAction('&Save As', self.fileSave,
                                 QtCore.Qt.CTRL + QtCore.Qt.Key_S)
        self.menuBar().addMenu(self.file_menu)
        
        #Help option
        self.help_menu = QtWidgets.QMenu('&Help', self)
        self.menuBar().addSeparator()
        self.menuBar().addMenu(self.help_menu)

        #create canvas object 
        self.canvas = MplCanvas(self)

        ....

```

Se muestra parcialmente el metodo __init__() de la clase Window() especificado dentro del archivo interface.py. En esta parte del codigo se agregan los menu de la parte superior de la interfaz que sirven para desplegar las opciones "File", "Help" y "Save As". Asi mismo, se muestra como se inicializa el objeto MplCanvas que se utiliza para poder graficar internamente haciendo uso de Matplotlib. 

El objeto MplCanvas crea la instancia del grafico utilizando la libraria "matplotlib.backends.backend_qt5agg". A partir de esta se importa "FigureCanvasQTAgg", que es una superclase que sirve de "wraper" para la clase MplCanvas, y se importa con el alias "FigureCanvas". Dentro del constructor de la clase se realizan las preconfiguraciones necesarias para poder comenzar a graficar. 

```python
class MplCanvas(FigureCanvas):
    """ 
    
        Matplotlib Canvas object for creating plotting window
    """

    def __init__(self, parent=None, width=1, height=1, dpi=100):

        #Plot config
        self.fig = plt.figure()  
        FigureCanvas.__init__(self, self.fig)
        self.axes = self.fig.add_subplot(111, projection="polar")
        self.axes.set_thetamin(-30)
        self.axes.set_thetamax(210)
        #hide x's and y's labels 
        self.axes.set_xticklabels(np.linspace(0,360,10))
        self.axes.set_yticklabels([])
```

En esta figura se observa como se utiliza el constructor de la superclase para poder crear el grafico dentro de la interfaz con FigureCanvas.__init(...). Luego, una vez creada la figura es posible modificarla como se muestra. 


La logica de la interfaz radica en el uso de los timers provistos por la clase QTimer. Y la cual cada cierto intervalo de tiempo refresca el grafico que tiene MplCanvas. Este timer se utiliza dentro la funcion plot() de la clase Window. Esta funcion plot() llama a la funcion plot() dentro de la clase MplCanvas que adquiere los datos desde el puerto serial y grafica nuevamente los datos en el grafico. A continuacion se muestra la funcion plot() de la clase Window. 

```python
 def plot(self):
        
        """ 
            Sets timer and calls canvas plot internal function
        """
        
        if self.timer: #if timer is running stop and restart a new one
            self.timer.stop()
            self.timer.deleteLater()

        self.timer = QtCore.QTimer(self)
        self.timer.timeout.connect(self.canvas.plot(self.channels))
        self.timer.start(16) 

```

Para poder adquirir los datos e irlos actualizando cada vez que se adquieren se utilizaron diccionarios o dict() que asociaban la posicion con la data de cada sensor. En la funcion update_figure() que es llamada a partir de la funcion plot() en la clase MplCanvas se define la actualizacion de estas variables de tipo dictionary. 

```python
    def update_figure(self, channels):
        self.axes.clear()
        
         #empty array to receive data from DEM0QE
        data = receiveData(self.dataSerial)
        self.sonar[data[0]] = data[1]
        self.lidar[data[0]] = data[2]
```

A partir de estos diccionarios es posible acceder, verificar y modificar de manera eficiente para la data recibida del puerto serial. 
