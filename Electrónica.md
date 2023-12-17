Para esta sección, se explica todos los elementos de los que se compone el SP1D3R. Se han tenido que ajustar los productos seleccionados para cumplir una relación de calidad-precio.

## Microprocesador: Raspberry Pi 3B+
Es un microprocesador de la marca **RASPBERRY** utilizado comúnmente para la industria. Debido a su amplia funcionalidad y alto rendimiento, se puede usar también como emulador de otras máquinas, como máquinas recreativas. Debido a la cantidad de pines de salida y entrada, también se puede utilizar para proyectos de robótica como este, permitiendo su programación con lenguajes de código abierto como Python que permiten comunicación y multiprocesamiento, un extra que un microcontrolador como Arduino.

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/49ec07126332aed8dc67e34f8fffe2502fea2f30/images/raspb.jpg)

## Servo Motores Tower-Pro SG-90
Para el movimiento del robot se utilizan servo motores, los cuales pueden llegar a levantar más de 1kg. Estos servo motores sólo realizan rotaciones de 180º, suficiente movimiento para este proyecto puesto que para desplazar el SP1D3R, no necesitarán una rotación mayor a este rango. Además, al no tener que moverse 360º, el precio de éstos aumentaba considerablemente.

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/49ec07126332aed8dc67e34f8fffe2502fea2f30/images/Servos.JPG)

## Batería 
Durante el diseño de la araña nos dimos cuenta que la Raspberry Pi 3B+ no era capaz de alimentar todos los servos que usamos para moverla, lo que ocasionaba reinicios de la placa. Por lo tanto, tuvimos que añadir una batería para poder alimentar a todos los servos por separados sin usar la Raspberry. Con esto ya eramos capaces de poder alimentar todos los servos.

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/49ec07126332aed8dc67e34f8fffe2502fea2f30/images/modulo-de-carga-10a-2-baterias-litio-18650-84v.jpg)

## Esquema de conexiones

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/30cd2142628d0f136a5d36d3441f3769d00270af/images/Esquema.png)