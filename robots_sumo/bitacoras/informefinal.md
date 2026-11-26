# PROYECTO FINAL – ROBOT SUMO

Nombre del robot: Demetrio
Grupo: Los Varela

### Integrantes:

- Sofía Torrado Varela
- Julián Percovich Giuliani
- Thiago Alejo Zangaro
- Julieta Villaverde

## ÍNDICE

1. Resumen e introducción
2. Objetivos
3. Desarrollo del proyecto
4. Funcionamiento y explicación del código
5. Problemas surgidos y soluciones
6. Conclusión

## 1.	RESUMEN E INTRODUCCIÓN

El proyecto consiste en el diseño, armado y programación de un robot para participar en una competencia de Sumo. Para su construcción se utilizó una estructura de un kit de automóvil , a la que se incorporaron componentes electrónicos y un sistema de control inalámbrico.

El robot utiliza una Raspberry Pi Pico W como controlador principal y un puente H L298N para manejar dos motores de corriente continua. Además, cuenta con una conexión Wi-Fi que permite enviar órdenes desde una página web y controlar sus movimientos.

El desarrollo incluyó la investigación de los componentes, el armado mecánico, las conexiones electrónicas y la programación del sistema. Las distintas etapas fueron registradas mediante bitácoras y versiones del firmware en GitHub.

## 2.	OBJETIVOS

#### Objetivo general:

Construir y programar un robot Sumo capaz de desplazarse mediante un sistema de control electrónico e inalámbrico.

#### Objetivos específicos:

- Construir la estructura mecánica del robot.
- Integrar los componentes electrónicos.
- Programar la Raspberry Pi Pico W utilizando lenguaje C.
- Controlar los motores mediante un puente H L298N.
- Establecer una comunicación Wi-Fi.
- Crear una interfaz web para enviar órdenes de movimiento.
- Realizar pruebas y solucionar los problemas durante el desarrollo.

## 3.	DESARROLLO DEL PROYECTO

El trabajo se realizó progresivamente, distribuyendo las tareas entre los integrantes y colaborando en las distintas etapas.

Durante el desarrollo se llevaron a cabo las siguientes actividades:

- 23 de junio: comenzó el armado de la estructura, utilizando las piezas del kit.
- 25 de agosto: se investigaron los componentes principales, la Raspberry Pi Pico W, el puente H, los motores y la comunicación Wi-Fi.
- 1 de septiembre: se avanzó con el armado, las soldaduras y las conexiones electrónicas. Se consiguió que ambos motores giraran correctamente.
- 8 de septiembre: se configuró la Raspberry Pi Pico W y se realizaron las primeras pruebas de comunicación y control mediante una página web.
- 3 de noviembre: se trabajó en la integración del control de los motores con la comunicación Wi-Fi. La bitácora de esta fecha registra resultados satisfactorios en las pruebas.

#### Componentes principales:

Componente| Función
Raspberry Pi Pico W| Procesa las órdenes y controla el sistema.
Puente H L298N| Controla el sentido de giro de los motores.
Dos motores amarillos| Proporcionan el movimiento.
Dos ruedas| Permiten el desplazamiento.
Portapilas de cuatro pilas| Alimenta el sistema.
Servo GN-90| Componente de movimiento adicional.
Carcasa de kit Arduino| Forma la estructura del robot.
Tuercas y tornillos| Fijan las diferentes piezas.

La Raspberry Pi Pico W recibe las órdenes enviadas desde una computadora o dispositivo conectado a la misma red Wi-Fi. Luego procesa esos comandos y modifica las señales de salida que llegan al puente H L298N. Este último permite controlar el sentido de giro de los motores.

## 4.	FUNCIONAMIENTO Y EXPLICACIÓN DEL CÓDIGO

El firmware fue desarrollado en lenguaje C para la Raspberry Pi Pico W. A lo largo del proyecto se crearon cuatro versiones que permitieron incorporar progresivamente las funciones del robot.

#### Evolución del firmware:

- WIFI 1.0: establece la conexión Wi-Fi y muestra la dirección IP del microcontrolador.
- WIFI 1.1: incorpora un servidor TCP y una página web para controlar el LED integrado.
- WIFI 1.2: agrega los comandos de movimiento mediante las teclas W, A, S y D.
- WIFI 1.3: integra los comandos recibidos por Wi-Fi con el control de los motores mediante el puente H.

#### Funcionamiento de la versión WIFI 1.3:

1. Se inicializa la Raspberry Pi Pico W y se configuran los pines GPIO.
2. Se establece la conexión con una red Wi-Fi.
3. Se inicia un servidor TCP en el puerto 80.
4. El usuario ingresa desde un navegador a la dirección IP del microcontrolador.
5. La página web permite enviar órdenes de movimiento.
6. La Raspberry Pi Pico W recibe e interpreta los comandos.
7. Se modifican las salidas GPIO para controlar los motores.

#### Comandos de movimiento:

Tecla| Función
W| Avanzar.
S| Retroceder.
A| Girar a la izquierda.
D| Girar a la derecha.
Barra espaciadora| Cambiar el estado del LED integrado.
Liberar una tecla de movimiento| Detener los motores.

#### Conexiones utilizadas en el código:

Pin de la Raspberry Pi Pico W| Señal del puente H
GPIO 2| MOTOR1_IN1
GPIO 3| MOTOR1_IN2
GPIO 4| MOTOR2_IN1
GPIO 5| MOTOR2_IN2

Los cuatro pines funcionan como salidas digitales. Mediante distintas combinaciones de niveles lógicos altos y bajos se controla el sentido de giro de cada motor.

La versión 1.3 utiliza señales digitales para controlar los movimientos. Aunque durante la investigación se estudió la modulación PWM, esta función no está implementada en dicha versión.

## 5.	PROBLEMAS SURGIDOS Y SOLUCIONES

Durante el proyecto aparecieron dificultades en el armado, las conexiones electrónicas y la programación.

En la parte mecánica, algunas piezas presentaban problemas de encastre y colocación de tuercas. Para solucionarlo, se revisó el montaje y se retiró el plástico protector que impedía ajustar correctamente determinadas partes.

En la parte electrónica, fue necesario revisar las conexiones entre los motores y el puente H L298N hasta conseguir que ambos funcionaran correctamente.

En la programación, aparecieron errores de escritura y configuración que se corrigieron mediante la revisión del código y distintas pruebas.

Por último, durante la configuración del Wi-Fi se realizaron ajustes en el programa hasta conseguir establecer la comunicación entre la Raspberry Pi Pico W y la interfaz web.

Estas dificultades permitieron mejorar progresivamente el funcionamiento e integrar los sistemas mecánico, electrónico y de programación.

## 6.	CONCLUSIÓN

El desarrollo del robot Demetrio permitió aplicar conocimientos de mecánica, electrónica y programación en un proyecto práctico. Se trabajó con una Raspberry Pi Pico W, un puente H L298N y dos motores, desarrollando un sistema de control mediante comunicación Wi-Fi.

Uno de los principales avances fue la integración de una interfaz web que permite enviar órdenes al microcontrolador y controlar los movimientos del robot.

A lo largo del proyecto se presentaron dificultades relacionadas con el armado, las conexiones y la programación, que fueron abordadas mediante pruebas y correcciones.

En conclusión, el trabajo permitió adquirir conocimientos técnicos, comprender la integración de distintos componentes y desarrollar habilidades de organización, resolución de problemas y trabajo en equipo.

