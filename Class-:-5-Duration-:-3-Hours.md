## Class : 5 (3 Hours)<br>
* Discussion About Previous Class 
* Analog to Digital Converter(ADC) Read, Potentiometer Read, Temp Read
* Voltage Reading using ADC
* Reading ADC value using browser (Webserver , AJAX, HTML)
* Internal Hall Sensor Data Read
* Weather Data using Open Weather API
<br>

## Analog to Digital Converter (ADC) : <br>
**Useful Links :** <br>
[https://github.com/espressif/esp-idf/blob/v2.0/docs/api/peripherals/adc.rst](https://github.com/espressif/esp-idf/blob/v2.0/docs/api/peripherals/adc.rst)  <br>
[https://whatis.techtarget.com/definition/analog-to-digital-conversion-ADC](https://whatis.techtarget.com/definition/analog-to-digital-conversion-ADC) <br>
[https://learn.sparkfun.com/tutorials/analog-to-digital-conversion](https://learn.sparkfun.com/tutorials/analog-to-digital-conversion) <br>
[https://www.youtube.com/watch?v=RlKMJknsNpo](https://www.youtube.com/watch?v=RlKMJknsNpo) <br> 
[https://github.com/G6EJD/ESP32-ADC-Accuracy-Improvement-function](https://github.com/G6EJD/ESP32-ADC-Accuracy-Improvement-function)
Analog to Digital Converter (ADC) is a feature that converts an analog voltage on a pin to a digital number. By converting from the analog world to the digital world, we can begin to use electronics to interface to the analog world around us. ESP32 integrates two 12-bit SAR ("Successive Approximation Register") ADCs (Analog to Digital Converters) and supports measurements on 18 channels (analog enabled pins). Some of these pins can be used to build a programmable gain amplifier which is used for the measurement of small analog signals.  The ADC on the ESP32 is a 12-bit meaning it has the ability to detect 4096 (2^12) discrete analog levels. We can use voltage divider with ADC to read analog voltage within a range. Higher the resolution more precisely it can read analog signal or we can say more small change it can detect. 
The ADC driver API currently only supports ADC1 (9 channels, attached to GPIOs 32-39).
Taking an ADC reading involves configuring the ADC with the desired precision and attentuation settings, and then calling adc1_get_voltage() to read the channel. It is also possible to read the internal hall effect sensor via ADC1.<br>
But before you apply any voltage to your ADC pin, you need to make sure that you’re using a device that only outputs 3.3V. Otherwise you might need to use a voltage divider. <br>
Voltage Divider Equation is : <br>
![](https://github.com/Nabilphysics/esp32_IoT_Course_short/blob/master/image/voltage-divider-equation.png)
<br>
Some ADC functions for ESP32 
```
analogReadResolution(12);// Sets the sample bits and read resolution, default is 12-bit (0 - 4095), range is 9 - 12 bits
analogSetWidth(12);// Sets the sample bits and read resolution, default is 12-bit (0 - 4095), range is 9 - 12 bits
                                        //  9-bit gives an ADC range of 0-511
                                        // 10-bit gives an ADC range of 0-1023
                                        // 11-bit gives an ADC range of 0-2047
                                        // 12-bit gives an ADC range of 0-4095
analogSetCycles(8);// Set number of cycles per sample, default is 8 and provides an optimal result, range is 1 - 255
analogSetSamples(1);// Set number of samples in the range, default is 1, it has an effect on sensitivity has been multiplied
analogSetClockDiv(1);// Set the divider for the ADC clock, default is 1, range is 1 - 255
analogSetAttenuation(ADC_11db);// Sets the input attenuation for ALL ADC inputs, default is ADC_11db, range is ADC_0db, ADC_2_5db, ADC_6db, ADC_11db
analogSetPinAttenuation(VP,ADC_11db);// Sets the input attenuation, default is ADC_11db, range is ADC_0db, ADC_2_5db, ADC_6db, ADC_11db
                                        // ADC_0db provides no attenuation so IN/OUT = 1 / 1 an input of 3 volts remains at 3 volts before ADC measurement
                                        // ADC_2_5db provides an attenuation so that IN/OUT = 1 / 1.34 an input of 3 volts is reduced to 2.238 volts before ADC measurement
                                        // ADC_6db provides an attenuation so that IN/OUT = 1 / 2 an input of 3 volts is reduced to 1.500 volts before ADC measurement
                                        // ADC_11db provides an attenuation so that IN/OUT = 1 / 3.6 an input of 3 volts is reduced to 0.833 volts before ADC measurement
  adcAttachPin(VP);                     // Attach a pin to ADC (also clears any other analog mode that could be on), returns TRUE/FALSE result 
  adcStart(VP);                         // Starts an ADC conversion on attached pin's bus
  adcBusy(VP);                          // Check if conversion on the pin's ADC bus is currently running, returns TRUE/FALSE result 
  adcEnd(VP);                           // Get the result of the conversion (will wait if it have not finished), returns 16-bit integer result
  */
```
### Simple ADC read : 
```
// This code will read ADC value and also measure time taken for conversion. 
void setup() {
  Serial.begin(115200);
}
void loop() {
   int timer  = micros();
   Serial.print(analogRead(13)); //GPIO 13
   Serial.print("  ");
   Serial.println(micros() - timer);
}
```
### Read Voltage (Teacher will explain about code and Circuit):
```
/*
  
  ReadAnalogVoltage with ESP32
  Edited by Syed Razwanul Haque Nabil, www.github.com/Nabilphysics
  Original Code from Arduino Example
  Reads an analog input on pin 0, converts it to voltage, and prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +3.3V and ground.
  This example code is in the public domain.
 */

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 115200 bits per second:
  Serial.begin(115200);
}

// the loop routine runs over and over again forever:
void loop() {
  int sensorValue = analogRead(13); //GPIO 13
  // Convert the analog reading (which goes from 0 - 4095) to a voltage (0 - 3.3V):
  float voltage = sensorValue * (3.3 / 4095.0);
  // print out the value you read:
  Serial.println(voltage);
}
```
## Auto Page Refresh with AJAX, Read ADC and Control LED  : <br>
Now we ll read ADC and show in web browser but this this it will auto update. AJAX is Asynchronous JavaScript and XML.<br>
See this link for xhttp [https://www.w3schools.com/xml/ajax_xmlhttprequest_send.asp](https://www.w3schools.com/xml/ajax_xmlhttprequest_send.asp) <br>
main code:
```
#include <WiFi.h>
#include <WiFiClient.h>
#include <WiFiServer.h>
#include <WiFiUdp.h>

// ESP32 NodeMCU AJAX Demo
// Updates and Gets data from webpage without page refresh
// https://circuits4you.com
 

//#include "WiFiClient.h"
#include "WebServer.h"
 
#include "index.h" //Our HTML webpage contents with javascripts
 
#define LED 2  //On board LED
 
//SSID and Password of your WiFi router
const char* ssid = "yourSSID";
const char* password = "yourPassword";
 
WebServer server(80); //Server on port 80
 
//===============================================================
// This routine is executed when you open its IP in browser
//===============================================================
void handleRoot() {
 String s = MAIN_page; //Read HTML contents
 server.send(200, "text/html", s); //Send web page
}
 
void handleADC() {

  int a = analogRead(35);
 String adcValue = String(a);
 Serial.println(a);
 server.send(200, "text/plane", adcValue); //Send ADC value only to client ajax request
}
 
void handleLED() {
 String ledState = "OFF";
 String t_state = server.arg("LEDstate"); //Refer  xhttp.open("GET", "setLED?LEDstate="+led, true);
 Serial.println(t_state);
 if(t_state == "1")
 {
  digitalWrite(LED,LOW); //LED ON
  ledState = "ON"; //Feedback parameter
 }
 else
 {
  digitalWrite(LED,HIGH); //LED OFF
  ledState = "OFF"; //Feedback parameter  
 }
 
 server.send(200, "text/plane", ledState); //Send web page
}
//==============================================================
//                  SETUP
//==============================================================
void setup(void){
  Serial.begin(115200);
  
  WiFi.begin(ssid, password);     //Connect to your WiFi router
  Serial.println("");
 
  //Onboard LED port Direction output
  pinMode(LED,OUTPUT); 
  
  // Wait for connection
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
 
  //If connection successful show IP address in serial monitor
  Serial.println("");
  Serial.print("Connected to ");
  Serial.println(ssid);
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());  //IP address assigned to your ESP
 
  server.on("/", handleRoot);      //Which routine to handle at root location. This is display page
  server.on("/setLED", handleLED);
  server.on("/readADC", handleADC);
 
  server.begin();                  //Start server
  Serial.println("HTTP server started");
}
//==============================================================
//                     LOOP
//==============================================================
void loop(void){
  server.handleClient();          //Handle client requests
}
```
index.h file
```
const char MAIN_page[] PROGMEM = R"=====(
<!DOCTYPE html>
<html>
<body>

<div id="demo">
<h1>The ESP8266 NodeMCU Update web page without refresh</h1>
  <button type="button" onclick="sendData(1)">LED ON</button>
  <button type="button" onclick="sendData(0)">LED OFF</button><BR>
</div>

<div>
  ADC Value is : <span id="ADCValue">0</span><br>
    LED State is : <span id="LEDState">NA</span>
</div>
<script>
function sendData(led) {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("LEDState").innerHTML =
      this.responseText;
    }
  };
  xhttp.open("GET", "setLED?LEDstate="+led, true);
  xhttp.send();
}

setInterval(function() {
  // Call a function repetatively with 2 Second interval
  getData();
}, 2000); //2000mSeconds update rate

function getData() {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("ADCValue").innerHTML =
      this.responseText;
    }
  };
  xhttp.open("GET", "readADC", true);
  xhttp.send();
}
</script>
</body>
</html>
)=====";
```
## Reading Weather Info Using openweather API : <br>
API means Application Programming Interface. openweather provide its weather data using API call.<br>
(Course Teacher Will Explain)
See the instruction in this code<br>
[https://github.com/Nabilphysics/esp32_weather](https://github.com/Nabilphysics/esp32_weather) <br>
 