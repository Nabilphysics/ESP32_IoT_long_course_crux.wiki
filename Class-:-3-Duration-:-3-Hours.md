## Class : 3 (3 Hours)<br>
* Discussion About Previous Class
* Serial Communication Practical
* Button Debounce
* ESP32 Touch 
* Timer , Time
* Hardware Interrupt(GPIO & Touch Interrupt) 
* Watchdog Timer Basic

## Serial Communication Practical : <br>
**BAUD Rate :** <br>
The baud rate is the rate at which information is transferred in a communication channel. In the serial port context, "9600 baud" means that the serial port is capable of transferring a maximum of 9600 bits per second. <br>

**LED Output and Button Input with Serial communication:**  <br>
Push Button 1 is attached with GPIO 4 and GND.
Input Pullup is activated that means Input pin is connected with HIGH internally.
When we press push button ESP32 will detect press as LOW
One Led is connected with GPIO 2 or If your ESP32 module contains Builtn in LED you dont need to connect externally.
(Teacher will explain what is Serial Communication and its baud rate)
[https://www.arduino.cc/reference/en/language/functions/communication/serial/](https://www.arduino.cc/reference/en/language/functions/communication/serial/) <br>
[Difference Between Serial.Write() and Serial.Print()](https://arduino.stackexchange.com/questions/10088/what-is-the-difference-between-serial-write-and-serial-print-and-when-are-they)

```
/*
Push Button 1 is attached with GPIO 4 and GND.
Input Pullup is activated that means Input pin is connected with HIGH internally.
When we press push button ESP32 will detect press as LOW
One Led is connected with GPIO 2 or If your ESP32 module contains Builtn in LED   
*/

int pushButton1 = 4;
int ledPin1 = 2;
// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // make the pushbutton's pin an input:
  pinMode(pushButton1, INPUT_PULLUP);
  pinMode(ledPin1, OUTPUT);
  
}
void loop() {
  // read the input pin:
  int buttonState1 = digitalRead(pushButton1);
  // print out the state of the button:
  Serial.println(buttonState1);
  delay(100);        // delay in between reads for stability
  if(buttonState1 == 0)
  {
    digitalWrite(ledPin1, HIGH);
  }
  else{
    digitalWrite(ledPin1, LOW);
  }
  
}
```
<br>
**Control LED with Serial: **
Now we ll control LED with serial monitor. When we will enter H or h led will HIGH and when we will enter L or l led will be LOW. <br> 
(Teacher Will Explain)<br>

```
uint8_t ledPin = 2; //GPIO 2
char state;
void setup() {
 pinMode(ledPin, OUTPUT);
 Serial.begin(9600);
}
void loop() {
 if (Serial.available() > 0) {
   state = Serial.read();
   if (state == 'H' || state == 'h') {
     digitalWrite(ledPin, HIGH);
   }
   if (state == 'L' || state == 'l') {
     digitalWrite(ledPin, LOW);
   }
 }
 Serial.println(state);
 delay(50);
}
```
<br>
## Button Debounce: <br>
[http://www.labbookpages.co.uk/electronics/debounce.html](http://www.labbookpages.co.uk/electronics/debounce.html) <br>
Switch debouncing is one of those things you generally have to live with when playing with switches and digital circuits. If you want to input a manual switch signal into a digital circuit you'll need to debounce the signal so a single press doesn't appear like multiple presses.
<br>
![](https://github.com/Nabilphysics/esp32_IoT_short_course_CRUX/blob/master/image/bounce.png)  <br>

