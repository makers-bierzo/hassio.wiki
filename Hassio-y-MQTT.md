# Introducción
Pequeño ejemplo para enviar datos, usando el protocolo MQTT, desde un [ESP8266 Wemos D1 Mini](https://www.luisllamas.es/wemos-d1-mini-una-genial-placa-de-desarrollo-con-esp8266/) a nuestro servidor Hassio.

# Instalación de los add-ons necesarios
Una vez hecha la instalación lo primero que hacemos es ir a Supervisor en el menú de la izquierda y después a ADD-ON STORE. Hay muchos add-ons que  darán funcionalidades a nuestro servidor. 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/addons.PNG">
</p>

Lo primero que debemos instalar es el File Editor, antes llamado Configurator, necesario para poder acceder a los archivos de configuración del servidor Hassio. Lo buscamos, lo instalamos y lo ponemos en marcha.

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/feditor.png">
</p>

Después buscamos mqtt e instalamos el add-on oficial MQTT Mosquitto Broker.

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt1.PNG">
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt2.PNG">
</p>

Antes de la puesta en marcha, nos vamos a la configuración del add-on y ponemos al menos un usuario y una contraseña (a mí sin usuario y contraseña no me funciono en las primeras pruebas que hice) de este modo: 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt3.PNG">
</p>

Damos a Save y ya podemos poner en marcha el add-on. 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt4.PNG">
</p>

El  último paso es ir a Configuración en el menú izquierdo, integraciones y configurar la integración descubierta MQTT. 

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt5.PNG">
</p>

Habilitamos el descubrimiento y le damos a enviar.

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt6.PNG">
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt7.PNG">
</p>

De esta manera tan sencilla, ya tenemos un Broker MQTT Mosquito en nuestro servidor hassio.
Una forma muy sencilla de comprobar que está en marcha es intentar conectar un cliente mqtt usando el programa [MQTTbox](http://workswithweb.com/mqttbox.html). Yo uso la extensión para Chrome y debe configurarse así:

Protocol - mqtt/tcp  
Host – su dirección ip y puerto   
El usuario y la contraseña que se haya elegido.  

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt8.PNG">
</p>

Si todo ha ido bien deberíamos de establecer la conexión con nuestro broker MQTT. Con este programa también podremos suscribirnos a topics y publicar un topic para asegurarnos de que todo funciona correctamente.

<p align="center">
<img src="https://raw.githubusercontent.com/makers-bierzo/hassio/master/img/mqtt/mqtt9.PNG">
</p>

# Programa de prueba en ESP8266 Wemos D1 Mini 
