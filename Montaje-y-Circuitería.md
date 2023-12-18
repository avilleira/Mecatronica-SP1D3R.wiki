## Introducción

En esta sección se va a explicar como se realizó el montaje y conexión de todos los elementos, sobre todo de los electrónicos. La parte del montaje de las partes físicas del SP1D3R se encuentra en la parte del Diseño y Embalaje.

## Baterías
En este aspecto hay destacar varios datos. Las baterías son necesarias debido a que:

* Necesidad de Autonomía del Robot
* Requerimiento de Amperaje de los servo-motores y elementos futuros.

Para esto, se ha requerido de 4 baterías de Litio, de 2400mAh y 4.2V cada una. Los servos trabajan a 5V y pueden llegar a requerir de 500mAh en ocasiones, por tanto era necesario tener suficiente amperaje para alimentar los 18 servo-motores, sin aumentar excesivamente el votaje. Para ello se decide que las baterías formen en realidad 2 conectadas en paralelo, donde cada batería estará formada por dos baterías conectadas en paralelo.

![Baterías en paralelo](https://github.com/avilleira/Mecatronica-SP1D3R/blob/main/images/bateria.jpg)

Además, debido al tamaño de las baterías y de la protección y sujección que se tiene, se decide ponerlas debajo de la plataforma base del robot. El circuito se observa mejor en el esquema del [módulo de carga](https://github.com/avilleira/Mecatronica-SP1D3R/wiki/Electr%C3%B3nica#m%C3%B3dulo-de-carga-10a-2-bater%C3%ADas-litio-18650-84v), donde se puede observar 2 baterías conectadas en paralelo.

Conexión en serie:
![Ubicación de las baterías en serie](https://github.com/avilleira/Mecatronica-SP1D3R/blob/main/images/base%20con%20baterias.jpg)

## Soldadura
Se utiliza **estaño** para el soldaje de elementos. Se debe hacer soldadura en varias zonas:

### Baterías
En ellas, se deben soldar cables que aguanten el amperaje y voltaje que circularán por ellas, así mismo se soldadarán las patas de las baterías conectadas en paralelo, para así formar dos baterías con el doble de capacidad.

### Módulos de carga y DC-DC STEP-DOWN
Al tratarse de circuitos integrados, es necesario la soldadura de cable para poder ser utilizados

## Utilización de Clemas
Cuando se plantea este problema, hay que tener en cuenta la cantidad de material que se va a usar y como se debe estructurar. En este proyecto se busca la modularidad, ya que si se quiere sustituir, extraer o añadir nuevos elementos, debe poder hacerse sin tener que desarmar el robot en su totatilidad.

Aquí aparece el uso de clemas, el cual permite el modular las conexiones y no utilizar un sólo cable para todo el circuito. Además permite separar y organizar los cables para las conexiones como se puede ver en la siguiente imagen:

![Utiización de clemas](https://github.com/avilleira/Mecatronica-SP1D3R/blob/main/images/transformador.jpg)

## Esquema final de Conexiones 
Se puede visualizar como se hizo las conexiones con los servo-motores y la Raspberry con este esquema:
![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/30cd2142628d0f136a5d36d3441f3769d00270af/images/Esquema.png)


