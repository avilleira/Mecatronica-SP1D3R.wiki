## Introducción

En esta sección se va a explicar como se realizó el montaje de todos los elementos, sobre todo de los electrónicos. La parte del montaje de las partes físicas del SP1D3R se encuentra en la parte del Diseño y Embalaje.

## Baterías
En este aspecto hay destacar varios datos. Las baterías son necesarias debido a que:

* Necesidad de Autonomía del Robot
* Requerimiento de Amperaje de los servo-motores y elementos futuros.

Para esto, se ha requerido de 4 baterías de Litio, de 2400mAh y 4.2V cada una. Los servos trabajan a 5V y pueden llegar a requerir de 500mAh en ocasiones, por tanto era necesario tener suficiente amperaje para alimentar los 18 servo-motores, sin aumentar excesivamente el votaje. Para ello se decide que las baterías formen en realidad 2 conectadas en paralelo, donde cada batería estará formada por dos baterías conectadas en paralelo.

Además, debido al tamaño de las baterías y de la protección y sujección que se tiene, se decide ponerlas debajo de la plataforma base del robot. El circuito se observa mejor en el esquema del [módulo de carga](https://github.com/avilleira/Mecatronica-SP1D3R/wiki/Electr%C3%B3nica#m%C3%B3dulo-de-carga-10a-2-bater%C3%ADas-litio-18650-84v), donde se puede observar 2 baterías conectadas en paralelo.

## Soldadura
se utiliza estaño para el soldaje de elementos, Se debe hacer soldadura en varias zonas:

* **Baterías**: En ellas, se deben soldar cables que aguanten el amperaje y voltaje que circularán por ellas, así mismo se soldadarán las patas de las baterías conectadas en 