## Introducción
Se plantea como idea inicial, que SP1D3R sea capaz de moverse independiente, realizando el proceso de andar simulando el comportamiento de un hexápodo. Así mismo se busca comandarle acciones enviándoselas a un servidor y **SP1D3R** las recibe.

Este código se ha desarrollado en **Python**.

## Solución Actual: [spider_helloworld.py](https://github.com/avilleira/Mecatronica-SP1D3R/blob/main/code/spider_helloworld.py)
Debido a la complejidad que es el montaje y desarrollo de este proyecto, se ha conseguido el programa básico para que cualquier persona se sienta atraído para utilizar esta idea. **HELLO WORLD!**

## Inicio del Programa Automático

Una vez la Raspberry es encendida, el programa se ejecuta automáticamente. Esto se consigue realizando los siguientes pasos:

1. Acceder al contenido de **/etc/rc.local**. Este script se inicia al iniciarse el sistema.

```
sudo vi /etc/rc.local
```

2. Una vez hecho esto, antes del `exit 0`, se debe añadir la siguiente línea:

```sh
python3 /relative/path/of/the/program.py
```

Hecho esto, se ejecuta el programa una vez se vuelva a iniciar el sistema.


## Ejecución

En este GIF, se puede observar la ejecución de **spider_helloworld.py**:

![](https://github.com/avilleira/Mecatronica-SP1D3R/blob/main/images/video%20ara%C3%B1a.gif)