# Placa Icezum Alhambra-Led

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

TODO

## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [pcb-alhambra-led.fcstd](https://github.com/FPGAwars/alhambra-led/raw/master/Printable-PCB/pcb-alhambra-led.fcstd) | PCB. Fichero fuente en **FreeCAD**  |
| [pcb-alhambra-led.stl](https://github.com/FPGAwars/alhambra-led/raw/master/Printable-PCB/pcb-alhambra-led.stl) | PCB. Fichero para imprimir. **STL** |
| [pcb-alhambra-led.step](https://github.com/FPGAwars/alhambra-led/raw/master/Printable-PCB/pcb-alhambra-led.step) |  PCB. Fichero en **STEP** |
| []() |  |

## Fotos

| [Album de fotos en Google](https://goo.gl/photos/GkMBSjNA3ZM8TuF46)   |           |
|------------|----------|
| [[|width=300px]]     | [[|width=300px]] | 
| [[|width=300px]]     | [[|width=300px]] |


## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)
## Licencia

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Pieza en Youmagine](https://www.youmagine.com/designs/penrose-p2-tiles-boxes)
* [Freecad](http://www.freecadweb.org/)
* [PCB imprimible "hola mundo"](https://github.com/Obijuan/3D-parts/wiki/PCB-Led-hola-mundo)

## Noticias
* **20/Oct/2016**: Añadida la pieza a esta wiki







