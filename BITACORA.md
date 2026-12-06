Bitácora de Desarrollo — A3 Plotter CNC
Materia: Taller de Proyecto II
Integrantes: Graziani Martín, Reyes Manuel y Rodríguez Joaquín



Semana del 6/9

* Elección del proyecto plotter CNC
* Análisis general del proyecto
* Preparacion del primer informe
* Escritura del plan de proyecto
* Diseño de la presentación
* Video de la presentación
* Primer boceto de interfaz
* Relevamiento de requerimientos



Semana del 13/09

* Primer entrega





Semana del 22/09

* Solicitud de materiales principales y secundarios





Semana del 28/9

* Entrega de materiales
* Compra de componentes eléctricos
* Preparacion y terminacion de la estructura 3d
* Ensamblaje
* Primeras pruebas individuales
* Preparación del informe de avance







Semana del 5/10

* Entrega de materiales faltantes



Semana del 11/10

* Segunda entrega

Semana 19/10 
Análisis del código de GRBL de instructables: analizamos el codigo GRBL para el control del plotter

Descarte de GRBL de instructables: Determinamos que no nos servía porque está diseñado específicamente para la arquitectura AVR de Arduino. Al utilizar un ESP32, tendríamos que modificar prácticamente todo el código base.

Investigación de alternativas: Buscamos bibliotecas compatibles con el esp.

Selección de biblioteca: Optamos por la librería ESP GRBL, que está orientada a impresoras 3D y podemos reciclar funciones para el proyecto y ademas esta diseñada ya para el ESP32 sin cambiar nada https://github.com/bdring/Grbl_Esp32.

Semana del 26/10

- **Implementación de la nueva librería**: Comenzamos a trabajar con ESP GRBL como base.

- **Integración del sistema**: Primer boceto del codigo ya funcional, integramos la interfaz que teniamos con la biblioteca y fuimos probando con Claude hasta llegar a que ya dibuje la imagen.

- **Primera prueba funcional de trazado**: Llegamos a un programa que dibuja algo bastante similar a la imagen ingresada, usando figuras muy simples.

- Probamos dos alternativas para adaptar las dimensiones: hacer que el programa achique la imagen vs. limitar el tamaño máximo de la imagen que puede ingresar el usuario.

    Por ahora elegimos limitar el tamaño de entrada porque sino se tenia que achicar demasiado la imagen, se rompia mucho y nos parecio mejor limitar el tamaño de la imagen ingresada, así se adapta mejor con límites físicos del plotter.

-** Identificación de pendientes y optimizaciones**:
     Falta ajustar algunas cosas y calibrar porque todavía tiene poca precisión, necesitamos empezar a modificar el código para ir optimizándolo.

Semana del 2/11 
**Revisión de código
Muestra presencial del 5/11**

Semana del 9/11
- **Diseño y planificación del circuito perforado**

Se comenzó con la distribución de los componentes sobre el circuito perforado, evaluando las conexiones necesarias para integrar el ESP32 con los drivers de los motores. Durante esta etapa se realizaron las primeras soldaduras, correspondientes a las conexiones de alimentación de 5 V y GND, quedando pendiente completar las conexiones de comunicación con los drivers. 

- Además, se compraron los capacitores destinados a evaluar posibles soluciones a los problemas eléctricos del microcontrolador.

Semana del 16/11
- **Finalización y verificación del circuito perforado**

Se completaron las soldaduras de los zócalos y las conexiones con los drivers. Tuvimos que rediseñar y reorganizar la distribución de la alimentación. 
Se verificaron las soldaduras y las conexiones.

Queda pendiente realizar pruebas con los capacitores para intentar mitigar los brownouts del ESP32.

Semana del 23/11
- **Finalización del circuito y montaje en la base**

Se terminó de soldar el circuito, incorporando dos slots en paralelo entre VCC y GND para colocar los capacitores. Uno se ubicó cerca de la bornera de entrada  de la alimentación externa (correspondiente al electrolítico, donde probamos entre el de 1K y el de 470uF) y el otro cercano a la entrada de alimentación lógica del ESP32. Esta disposición permite el intercambio durante las pruebas entre los distintos valores de capacitancia.

Se desarrolló un código de prueba para exigir al máximo la alimentación, forzando el funcionamiento los tres motores simultáneamente, emulando el máximo de consumo eléctrico (en funcionamiento normal, sin atascos) del circuito, con el objetivo de evaluar la estabilización de la alimentación por los capacitores y evitar los reinicios del ESP32 ante estos picos de consumo. Además, se realizaron algunas revisiones del código general del proyecto.

Por otro lado, se realizó el montaje del conjunto sobre la base de madera. Queda pendiente fijar los drivers y terminar de organizar el cableado para evitar que los cables atasquen los mecanismos (resta definir cómo sujetar los cables a la base de manera que puedan retirarse fácilmente, sin dañarlos).

Finalmente, quedan pendientes algunos ajustes y la documentación del código, así como terminar de calibrar la precisión del dibujo y definir qué nivel de detalle conviene utilizar para las imágenes.

Semana del 30/11
-**Montaje final, ajustes y pruebas de funcionamiento**

Se completó el montaje del conjunto sobre la base de madera, incluyendo los ajustes de posicionamiento de los componentes y la ubicación de la hoja de dibujo. También se terminó de organizar el cableado, buscando evitar interferencias con los mecanismos durante el movimiento.

Se realizaron distintas pruebas de dibujo, incluyendo imágenes más complejas, para evaluar la precisión del sistema y el nivel de detalle que puede reproducir. A partir de estas pruebas se realizaron ajustes en el posicionamiento y funcionamiento general del equipo.

El jueves 3 se realizó la última muestra del proyecto en funcionamiento con el objetivo de despejar las dudas restantes y verificar los aspectos finales del trabajo.

Por último, se trabajó en la documentación del proyecto y en la elaboración del informe final, integrando los detalles del montaje, las pruebas realizadas y los resultados obtenidos.
