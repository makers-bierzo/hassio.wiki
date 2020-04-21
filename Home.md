# Introducción a HASS.IO

Hass.io es una distribución Linux que incluye el software Home Assistant para un hardware específico que se ejecuta dentro de un docker. 

Home Assistant es el software en sí que gestiona todo nuestro sistema y se puede instalar en Raspbian. Sin embargo, al estar iniciándonos en este tema domótico, vamos a empezar con Hass.io ya que evita muchos pasos de instalación y tiene integrado un sistema Add-Ons que hace que sea fácil de configurar y manejar. 

Otra característica a destacar de Hass.io es poder crear Snapshots (copias de seguridad). En caso de algún desastre, bastará con volver a instalar Hassio, cargar el Snapshot y todo a funcionar de nuevo. 

# ¿Que podemos hacer con Hass.io?

Hass.io es un servidor domótico, con el que podremos gestionar una gran cantidad de dispositivos domóticos comerciales como enchufes, cámaras, luces, persianas, sensores, … compatibles con este sistema. Puede enlazarse con Google Home, Alexa y podemos automatizar procesos. 

Pero también nos va a permitir integrar dispositivos que nosotros mismos creemos con Arduino, ESP8266 y ESP32. Intentaremos documentarlos en este repositorio. 

Los add-ons también nos proporcionarán la posibilidad de adentrarnos a conocer MQTT, Node-Red, Bases de datos, Grafana, entre otras muchas cosas. Todo un mundo a explorar.

# Elementos necesarios 

Para estos modelos de Raspberry Pi hay disponible una imagen, en este momento, en la página de [Home Assistant](https://www.home-assistant.io/hassio/installation/)
	
    Raspberry Pi 3 Model B and B+ 32bit (recommended)
	Raspberry Pi 3 Model B and B+ 64bit
	Raspberry Pi 4 Model B 32bit (recommended)
	Raspberry Pi 4 Model B 64bit

También será necesaria una tarjeta micro SD recomendada de al menos 32 gigas. 

Y una conexión a Internet recomendado mediante cable de red.  

# Instalación

Seguimos las instrucciones de la página oficial [Home Assistant](https://www.home-assistant.io/getting-started/)

1. Bajar la imagen para la Raspberry Pi que vayamos a usar.
2. Después instalamos el programa [balenaEtcher](https://www.balena.io/etcher/) que nos permitirá grabar la imagen en la tarjeta SD. Yo he usado un adaptador microSD a USB para hacer esto. 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/hassio1.PNG">
</p>

3. Ponemos la tarjeta ya flasheada en la Raspberry Pi, conectamos cable de red y alimentación. 

4. Instalamos el programa [Advanced IP Scanner](https://www.advanced-ip-scanner.com/es/) y lo ejecutamos para buscar la dirección ip que tiene nuestra Raspberry.

5. Abrimos el navegador y ponemos http://X.X.X.X:8123 (reemplace X.X.X.X por su dirección ip). 
Una vez dentro y después de que se haya terminado la instalación ... 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/hassio2.png">
</p>

Ponemos nuestro nombre, usuario, contraseña y estaría  todo listo para explorar.

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/hassio3.png">
</p>

5. Es conveniente Configurar la ip estática para que siempre sea la misma aunque se reinicie el router. Se puede hacer accediendo a nuestro router y ponerle una dirección estática a nuestro dispositivo (distintos pasos para cada router)  o siguiendo los pasos indicados en la web mediante un stick usb. 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/hassio4.png">
</p>


# Referencias 

Aconsejo ver los vídeos de la lista de reproducción de [Jorge Pascual sobre domótica barata](https://www.youtube.com/watch?v=tAqmGNz4z1U&list=PLFe_vhJmgS_4G17E8RruieQ7F5Z7U1Cj6) para una mejor comprensión. 

