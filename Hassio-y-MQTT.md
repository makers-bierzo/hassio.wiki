# Introducción
Pequeño ejemplo para enviar datos, usando el protocolo MQTT, desde un [ESP8266 Wemos D1 Mini](https://www.luisllamas.es/wemos-d1-mini-una-genial-placa-de-desarrollo-con-esp8266/) a nuestro servidor Hassio.

# Instalación de los add-ons necesarios
Una vez hecha la instalación lo primero que hacemos es ir a Supervisor en el menú de la izquierda y después a ADD-ON STORE. Hay muchos add-ons que  darán funcionalidades a nuestro servidor. 
addons.png

El primero que debemos instalar es el File Editor antes llamado Configurator necesario para poder acceder a los archivos de configuración del servidor Hassio. Lo buscamos, lo instalamos y lo ponemos en marcha.
feditor.png

Después buscamos mqtt e instalamos el add-on oficial MQTT Mosquitto Broker.
mqtt1.png y mqtt2.png

Antes de la puesta en marcha, nos vamos a la configuración del add-on y ponemos al menos un usuario y una contraseña (a mí sin usuario y contraseña no me funciono en las primeras pruebas que hice) de este modo: 
mqtt3.png

Damos a Save y ya podemos poner en marcha el add-on. 
mqtt4.png

El  último paso es ir a configuración, integraciones y configurar la integración descubierta MQTT. 
mqtt5.png

Habilitamos el descubrimiento y le damos a enviar.
mqtt6.png 
mqtt7.png

De esta manera tan sencilla, ya tenemos un Broker MQTT Mosquito en nuestro servidor hassio.

# Programa de prueba en ESP8266 Wemos D1 Mini 
