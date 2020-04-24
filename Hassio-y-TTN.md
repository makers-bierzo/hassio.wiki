# Introducción a la integración TTN

Otra [integración](https://www.home-assistant.io/integrations/) interesante de Hassio es la de [The Things Network](https://www.home-assistant.io/integrations/thethingsnetwork/).

Lo que vamos a hacer aquí es mostrar los datos almacenados en el Data Storage de una aplicación TTN en Hassio. 

# Requisitos 

Necesitamos un dispositivo LoRA en modo LoRaWAN enviando datos a una aplicación TTN que no tenga guiones bajos en su nombre. Me resultó imposible hacer este proceso con una aplicación llamada así: pycom_app_bierzo. 

Tenemos mucha información de cómo hacer eso en nuestro [GitHub](https://github.com/makers-bierzo/TTN-Bierzo/tree/master/TTN_Microcontrolador/LoRaWAN) 

La aplicación TTN debe tener al menos la integración Data Storage y necesitamos saber en que formato nos envía los datos. 

Por ejemplo la función decode del PAYLOAD FORMATS de mi aplicación es este:

```
function Decoder(bytes, port) {
  // Decode an uplink message from a buffer
  // (array) of bytes to an object of fields.
  var voltios = (bytes[0]<<8 | bytes[1])
  var temp = (bytes[2] << 8 | bytes [3])
  var hume = (bytes[4] << 8 | bytes [5])
  var pres = (bytes[6] << 8 | bytes [7])
  
  var decoded = {
    Bateria: voltios /100.0,
    Temperatura: temp / 100.0,
    Humedad: hume / 100.0,
    Presion: pres / 10.0
  };

  // if (port === 1) decoded.led = bytes[0];

  return decoded;
}
```

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/ttn/ttn1.png">
</p>

# Menú Resumen Hassio

Con la aplicación en marcha en TTN, tan sólo debemos agregar unas líneas en nuestro configuration.yaml usando el add-on File Editor, tal y como se indica en la figura para este caso de ejemplo.

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/ttn/ttn2.png">
</p>

Guardamos el archivo, reiniciamos el servidor Hassio y se hace la magia. 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/ttn/ttn3.png">
</p>

Pulsando sobre el indicador podemos ver la gráfica de esos datos. 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/ttn/ttn4.png">
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/ttn/ttn5.png">
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/ttn/ttn6.png">
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/ttn/ttn7.png">
</p>


