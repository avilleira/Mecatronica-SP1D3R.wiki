En esta sección,explicaremos como solucionamos el problema de la comunicación con el robot. Para esto usamos la librería de Python Paho MQTT.

## Paho Mqtt

La biblioteca Paho MQTT es una implementación de código abierto del protocolo MQTT (Message Queuing Telemetry Transport) desarrollada en varios lenguajes de programación, incluyendo Python. MQTT es un protocolo de mensajería ligero y eficiente diseñado para situaciones donde la conectividad es limitada o inestable.

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/3f76223750d98fd8bd4e5d22182f83137c80a373/images/MQTT_protocol.png)

Paho MQTT proporciona una implementación cliente tanto para publicar como para suscribirse a mensajes MQTT. Permite que dispositivos y aplicaciones se comuniquen de manera asíncrona mediante un modelo de publicación/suscripción, donde los dispositivos publican mensajes en "temas" y otros dispositivos pueden suscribirse a esos temas para recibir los mensajes.

En el contexto de nuestro proyecto, la biblioteca Paho MQTT en Python se utiliza para establecer una comunicación eficiente entre la araña robótica y el sistema de control a través de mensajes MQTT. Pudiendo así darle órdenes a la araña.

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/3f76223750d98fd8bd4e5d22182f83137c80a373/images/PubSubSp1d3r.png)

Puedes encontrar más información sobre la biblioteca Paho MQTT para Python en la documentación oficial: [Paho Python Client](https://www.eclipse.org/paho/clients/python/).