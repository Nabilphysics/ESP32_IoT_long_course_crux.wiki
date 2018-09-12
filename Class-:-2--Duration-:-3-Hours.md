## Class : 2 (3 Hours)<br>
* Discussion About Previous Class
* Basic Knowledge about Circuit,PCB,Resistor, Capacitor, Inductor, Transistor, MOSFET, Diode, Relay,LED, etc
* ESP32 Board(Electronics) Analysis 
* USB to Serial Converter , Voltage Level Conversion
* Voltage regulator (Linear and Switch Mode)
* Serial Communication with PC (Details. e.g. various event output and log)
<br>

**What is Circuit:** <br>
[https://www.allaboutcircuits.com/textbook/direct-current/chpt-1/electric-circuits/](https://www.allaboutcircuits.com/textbook/direct-current/chpt-1/electric-circuits/)   <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/circuitpng.png)
<br>


**Printed Circuit Board(PCB) :** <br>
[https://en.wikipedia.org/wiki/Resistor](https://en.wikipedia.org/wiki/Resistor)  <br>
[http://www.resistorguide.com/what-is-a-resistor/](http://www.resistorguide.com/what-is-a-resistor/) <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/pcb_crossteh_printed_circuit_board.jpg)
<br>
[https://en.wikipedia.org/wiki/Printed_circuit_board](https://en.wikipedia.org/wiki/Printed_circuit_board) <br>

**Resistor :**  <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/resistor_symbol.jpg)
<br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/resistors_var.png)
<br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/various_resistors.jpg)
<br>


**Capacitor :**    <br>
[https://www.explainthatstuff.com/capacitors.html](https://www.explainthatstuff.com/capacitors.html) <br>
[https://en.wikipedia.org/wiki/Capacitor](https://en.wikipedia.org/wiki/Capacitor) <br>
[https://www.electronics-tutorials.ws/capacitor/cap_1.html](https://www.electronics-tutorials.ws/capacitor/cap_1.html) <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/capacitors_various.jpg)
<br>
**Inductor :**  <br>
[https://www.youtube.com/watch?v=NgwXkUt3XxQ](https://www.youtube.com/watch?v=NgwXkUt3XxQ) <br>
[https://www.electronics-tutorials.ws/inductor/inductor.html](https://www.electronics-tutorials.ws/inductor/inductor.html) <br>
[https://en.wikipedia.org/wiki/Inductor](https://en.wikipedia.org/wiki/Inductor) <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/Inductors.gif)
<br>
**Diode:**  <br>
[https://www.fluke.com/en/learn/best-practices/measurement-basics/electricity/what-is-a-diode](https://www.fluke.com/en/learn/best-practices/measurement-basics/electricity/what-is-a-diode)  <br>
[https://learn.sparkfun.com/tutorials/diodes](https://learn.sparkfun.com/tutorials/diodes) <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/dioda.jpg)
<br>
**LED :** <br>
[https://www.ledsmagazine.com/articles/2004/01/what-is-an-led.html](https://www.ledsmagazine.com/articles/2004/01/what-is-an-led.html)  <br>

**Transistor:**  <br>
[https://learn.sparkfun.com/tutorials/transistors/introduction](https://learn.sparkfun.com/tutorials/transistors/introduction) <br>
[https://learn.sparkfun.com/tutorials/transistors](https://learn.sparkfun.com/tutorials/transistors) <br>
[NPN](https://www.electronics-tutorials.ws/transistor/tran_2.html) <br>
[PNP Transistor](https://www.electronics-tutorials.ws/transistor/tran_3.html) <br>
[https://www.tutorialspoint.com/transistor/index.asp](https://www.tutorialspoint.com/transistor/index.asp) <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/TransistorSymbol.gif)
<br>
**Relay:**  <br>
[https://circuitdigest.com/article/relay-working-types-operation-applications](https://circuitdigest.com/article/relay-working-types-operation-applications) <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/relay.png)
<br>
**MOSFET :** <br>
[https://www.elprocus.com/mosfet-as-a-switch-circuit-diagram-free-circuits/](https://www.elprocus.com/mosfet-as-a-switch-circuit-diagram-free-circuits/) <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/mosfet.png)
<br>
**Schematic of ESP32 based Module :**  <br>
[https://www.tindie.com/products/microwavemont/esp32-monster-board-ether-can-oled-all-in-one/](https://www.tindie.com/products/microwavemont/esp32-monster-board-ether-can-oled-all-in-one/) <br>

## USB to Serial Converter , Voltage Level Conversion : <br>
[https://www.teachmemicro.com/arduino-usb-serial-converter/](https://www.teachmemicro.com/arduino-usb-serial-converter/)
<br>
Voltage level conversion means convert a voltage level to another voltage level to establish safe communication or give a circuit desired power. If we want to establish a communication between 3.3V ESP32 with Arduino UNO which is 5V compatible we have use a voltage level converter. <br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/voltagelevelconverter.jpg)
<br>
## Voltage regulator (Linear and Switch Mode):   <br>
[https://en.wikipedia.org/wiki/Linear_regulator](https://en.wikipedia.org/wiki/Linear_regulator) <br>
**Linear Voltage Regulator :** <br>
In electronics, a linear regulator is a system used to maintain a steady voltage. The resistance of the regulator varies in accordance with the load resulting in a constant output voltage. The regulating device is made to act like a variable resistor, continuously adjusting a voltage divider network to maintain a constant output voltage and continually dissipating the difference between the input and regulated voltages as waste heat. <br>

**Switch Mode Voltage Regulator :** <br>
a switching regulator uses an active device that switches on and off to maintain an average value of output. Because the regulated voltage of a linear regulator must always be lower than input voltage, efficiency is limited and the input voltage must be high enough to always allow the active device to drop some voltage.<br>

## Serial Communication with PC: <br>
Teacher will show practically. 