Para esta sección, se explica todos los elementos de los que se compone el **SP1D3R**. Se han tenido que ajustar los productos seleccionados para cumplir una relación de calidad-precio.

La lista de elementos utilizados es la siguiente:

| Elementos  | Número de Elementos |
| ------------- | ------------- |
| Raspberry Pi 3B+  | 1  |
| Batería de Litio  | 4  |
| Módulo de Carga | 1  |
| MODULO DC-DC STEP-DOWN | 1  |
| Servo-Motor SG90  | 18  |
| Clema  | 19  |
| Cables | NaN  |

## Microprocesador: Raspberry Pi 3B+
Es un microprocesador de la marca **RASPBERRY** utilizado comúnmente para la industria. Debido a su amplia funcionalidad y alto rendimiento, se puede usar también como emulador de otras máquinas, como máquinas recreativas. Debido a la cantidad de pines de salida y entrada, también se puede utilizar para proyectos de robótica como este, permitiendo su programación con lenguajes de código abierto como Python. 

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/49ec07126332aed8dc67e34f8fffe2502fea2f30/images/raspb.jpg)

## Bateria 18650 Li-Ion,2400mAh 3,7V
Para la alimentación del SP1D3R,al buscarse que sea un robot autónomo, es necesario que esté incorporada dentro del robot. Además, los servomotores necesitan una alimentación externa, puesto que el amperaje que requieren en total es muy superior al que la **Raspberry Pi 3B+** puede proporcionar. Estas baterías pueden llegar a proporcionar 4,2 Voltios cada una.

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/main/images/bateria-37v-2400ma-li-ion-sin-cto-de-control.jpg)

## Módulo de Carga 10A 2 baterías Litio 18650 8,4V
Módulo para evitar que las baterías de litio se vacíen al completo y se carguen demasiado, lo que provocaría un mal funcionamiento de las mismas. 

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/49ec07126332aed8dc67e34f8fffe2502fea2f30/images/modulo-de-carga-10a-2-baterias-litio-18650-84v.jpg)

## Módulo DC-DC LM2596S STEP-DOWN Ajustable 1.5V-30VD
Módulo para regular la cantidad de potencial eléctrico que circula por el circuito. Tiene integrado un potenciómetro físico para regular el voltaje.

![Módulo dc-dc](https://github.com/avilleira/Mecatronica-SP1D3R/blob/main/images/modulo-dc-dc-lm2596s-step-down-ajustable-15v-30vd.jpg)

## Servo Motores Tower-Pro SG-90
Para el movimiento del robot se utilizan servo motores, los cuales pueden llegar a levantar más de 1kg. Estos servo motores sólo realizan rotaciones de 180º, suficiente movimiento para este proyecto puesto que para desplazar el SP1D3R, no necesitarán una rotación mayor a este rango. Además, al no tener que moverse 360º, el precio de éstos disminuía considerablemente.

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/49ec07126332aed8dc67e34f8fffe2502fea2f30/images/Servos.JPG)

## Esquema de conexiones

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/30cd2142628d0f136a5d36d3441f3769d00270af/images/Esquema.png)