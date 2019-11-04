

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

<img src="https://github.com/USB-EC3883-III-2019/EC3883-G09/blob/master/docs/wiki/informe/dia1.PNG" />