# Placa Alhambra-Led

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-2.png)

## Repositorio

[Github repo](https://github.com/FPGAwars/alhambra-led)

## Introducción

  Placa **periférica** para la tarjeta [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki), con un **led**. Incluye un **transistor** para que el led luzca con mayor luminosidad. El PCB de la placa es **imprimible** con una impresora 3D, de manera que podemos tener todas las que queramos. Sólo hace falta comprar los componentes y soldarlos

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-3.jpg)

La **Alhambra-led** se enchufa a cualquiera de los **conectores macho de 3 pines** que tienen las 20 entradas/salidas de la Icezum Alhambra

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-07.png)

El PCB está diseñado con la herramienta libre [FreeCAD](http://www.freecadweb.org/), y las fuentes están disponibles para que se pueden realizar las modificaciones que se quieran

## Esquema

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-06.png)

Las señales **S**, **V**, **G** son las que se tienen acceso en los conectores macho de 3 pines de la Icezum Alhambra:
* **S**: Señal. Viene del pin de la FPGA
* **V**: VCC. Alimentación de 5V. Viene a través del switch de on/off de manera que lo usamos para "apagar" el periférico
* **G**: GND. Masa

## Listado de materiales

| Componente | Descripción |
|------------|--------------|
| [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/Alhambra-led-componente-1.png|width=300px]] | **Resistencia de 220ohm**, 1/4W, pasante |
| [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/Alhambra-led-componente-2.png|width=300px]] | **Resistencia de 2K2**, 1/4W, pasante
| [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/Alhambra-led-componente-3.png|width=300px]] | **Transistor BC635/BC637**, (o cualquiera compatible). NPN. Encapsulado TO-92
| [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/Alhambra-led-componente-4.png|width=300px]] | **Led de 3mm**, pasante
| [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/Alhambra-led-componente-5.png|width=300px]] | **Conector acodado de 3 pines**. Paso 2.54mm. Pasante

## Rasty: Probando los leds

Para probar la placa **Alhambra-led**, se han fabricado 8 (diferentes versiones, para probar) y se han conectado a la **Icezum Alhambra**. ¡Así ha nacido **Rasty**!

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-4.jpg)

Y aquí un **vídeo de Youtube** con **Rasty** en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/VZ_IasmPMYM/0.jpg)](https://www.youtube.com/watch?v=VZ_IasmPMYM))

Los leds de Rasty se hacen parpadear con este **circuito de Icestudio**:

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-05.png)

## Montaje de la Alhambra Led

El montaje es similar al del [PCB Imprimible Hola Mundo](https://github.com/Obijuan/3D-parts/wiki/PCB-Led-hola-mundo#instrucciones-de-montaje), pero con dos componentes más

### Paso 1: Materiales necesarios

Conseguir todos los materiales necesarios:

* PCB de la Alhambra-led, impreso en 3D
* Una chincheta
* Una resistencia de 220 ohmios y 1/4 Watios de potencia
* Una resistencia de 2K2 y 1/4 Watios
* Un transistor NPN BC635 (o compatible), en encapsulado TO-92
* Un conector acodado de 3 pines, de 2.54mm de paso

### Paso 2: Repasar los taladros con la chincheta

Para que el PCB se imprima bien, tiene una capa de 0.2mm de plástico cubriendo los talados. Con una chincheta realizamos la perforación completa

### Paso 3: Insertar los componentes

**¡Ojo con la polaridad del led!** La pata más larga (+) tiene que estar mirando hacia el conector acodado (en el lado donde hay un + impreso)

### Paso 4: Doblar y cortar las patas de los componentes

Doblar las patas de los componentes. Meterlas por las canaletas hasta que lleguen a al punto de contacto. Cortar el sobrante

### Paso 5: Dar puntos de soldadura

### Paso 6: Unir el emisor del transistor con G

El emisor del transitor se tiene que unir con el pin G del conector. Como la pata del transistor no llega, hay que utilizar el sobrante de las otras patas (cortado) para hacer una "cable" que una ambos componentes

La placa por detrás, una vez realizadas todas las soldaduras, debería quedar así:

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-08.jpg)

## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [pcb-alhambra-led.fcstd](https://github.com/FPGAwars/alhambra-led/raw/master/Printable-PCB/pcb-alhambra-led.fcstd) | PCB. Fichero fuente en **FreeCAD**  |
| [pcb-alhambra-led.stl](https://github.com/FPGAwars/alhambra-led/raw/master/Printable-PCB/pcb-alhambra-led.stl) | PCB. Fichero para imprimir. **STL** |
| [pcb-alhambra-led.step](https://github.com/FPGAwars/alhambra-led/raw/master/Printable-PCB/pcb-alhambra-led.step) |  PCB. Fichero en **STEP** |
| [alhambra-led-test1-button.ice](https://github.com/FPGAwars/alhambra-led/blob/master/test/alhambra-led-test1-button.ice) | Ejemplo de pruebas. Se encienden todos los leds conectados de D6 a D13 cuando se aprieta el pulsador SW1 |
| [alhambra-led-test2-blink.ice](https://github.com/FPGAwars/alhambra-led/blob/master/test/alhambra-led-test2-blink.ice) | Ejemplo de pruebas. Se hacen parpadear los leds de D6 a D13, en dos grupos (Rasty) |

## Fotos

| [Album de fotos en Google](https://goo.gl/photos/GkMBSjNA3ZM8TuF46)   |           |
|------------|----------|
| [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-09.jpg|width=300px]]     | [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-10.jpg|width=300px]] | 
| [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-11.jpg|width=300px]]     | [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-12.jpg|width=300px]] |
| [[https://github.com/FPGAwars/alhambra-led/raw/master/wiki/alhambra-led-13.jpg|width=300px]]     | [[|width=300px]] |



## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)
## Licencia

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Pieza en Youmagine](https://www.youmagine.com/designs/alhambra-led)
* [Freecad](http://www.freecadweb.org/)
* [PCB imprimible "hola mundo"](https://github.com/Obijuan/3D-parts/wiki/PCB-Led-hola-mundo)
* [Tarjeta Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Icestudio](https://github.com/FPGAwars/icestudio)
* [Scadboard](https://scadboard.wordpress.com/)

## Noticias
* **20/Oct/2016**: Añadida la pieza a esta wiki







