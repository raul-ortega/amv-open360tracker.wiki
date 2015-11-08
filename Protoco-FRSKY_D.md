# Protocolo FRSKY_D

## Hardware Necesario

Para utilizar este protocolo es necesario disponer de los siguientes dispositivos:

* En el **aeromodelo**:

     - Receptor FrSKY D compatible (por ejemplo DR4-II).

     - [Hub Sensor FrSKY](http://www.frsky-rc.com/product/pro.php?pro_id=103),  una controladora o dispositivo capaz de codificar las posiciones GPS en tramas Hub de FrSKY (por ejemplo [NAZE32 + cleanflight](https://github.com/raul-ortega/amv-open360tracker/blob/master/docs/NAZE32%2BCleanflight%2BGPS%2BFrSkyD.pdf)).

     - Un módulo GPS compatible NMEA 0183 capaz de transmitir tramas a 1 Hz y 9600 baudios.

* En la **estación de tierra**:

     - Un módulo transmisor FrSKY DJT.

     - Una emisora compatible con módulos DJT, como por ejemplo Turnigy 9x, Taranis, etc...

* Además, será necesario algún sistema inhalámbrico capaz de establecer un enlace serie a 9600 baudios entre el módulo DJT y nusetro amv-open360tracker, para poder entregarle los datos de telemetría (por ejemplo [módulos Bluetooth](https://github.com/raul-ortega/amv-open360tracker/blob/master/docs/Bluetooth.pdf))

## Señal Invertida TTL

Es muy importante tener en cuenta que conector del módulo FrSKY DJT (pines RX/TX) trabaja a niveles lógicos y de voltaje de RS232, por lo que será necesario disponer además de algún dispositivo que invierta la señal a niveles lógicos y de voltaje TTL, o realizar alguno de los [mods para extraer la señal invertida](http://projects.onomato.biz/projects/android-dash/wiki/BlueTooth). 

La señal de telemetría se tomará del módulo DJT

## Configuración del Firmware (config.h)

Será necesario tener las siguientes líneas sin comentar:

* #define FRSKY_D

* #define BAUD 9600

El protocolo FRSKY_D ha sido verfificado por el usuario rortega de la comunidad española de FPV.  