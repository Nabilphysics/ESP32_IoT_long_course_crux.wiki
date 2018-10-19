## Class : 6 (3 Hours)<br>
* Discussion About Previous Class 
* ESP32 Classical Bluetooth Communication 
* Control GPIO using Bluetooth 
* BLE (Bluetooth Low Energy)
<br>

### ESP32 Bluetooth Example with Simple Project : 
Built-in bluetooth is a great feature of ESP32. ESP32 support both Classic and BLE (Bluetooth Low Energy)<br>
From ESP32 Datasheet we can see : <br>
**Bluetooth Link Controller** <br>
The link controller operates in three major states: standby, connection and sniff. It enables multiple connections,
and other operations, such as inquiry, page, and secure simple-pairing, and therefore enables Piconet and Scatternet. Below are the features: <br>

**• Classic Bluetooth**<br>
– Device Discovery (inquiry, and inquiry scan)<br>
– Connection establishment (page, and page scan)<br>
– Multi-connections<br>
– Asynchronous data reception and transmission<br>
– Synchronous links (SCO/eSCO)<br>
– Master/Slave Switch<br>
– Adaptive Frequency Hopping and Channel assessment<br>
– Broadcast encryption<br>
– Authentication and encryption<br>
– Secure Simple-Pairing<br>
– Multi-point and scatternet management<br>
– Sniff mode<br>
– Connectionless Slave Broadcast (transmitter and receiver)<br>
– Enhanced power control<br>
– Ping
<br>


Example Code : From Arduino IDE Open and Upload > File > Examples > BluetoothSerial > SerialToSerialBT<br>
Teacher will explain code and above stuff. 
```
//This example code is in the Public Domain (or CC0 licensed, at your option.)
//By Evandro Copercini - 2018
//
//This example creates a bridge between Serial and Classical Bluetooth (SPP)
//and also demonstrate that SerialBT have the same functionalities of a normal Serial

#include "BluetoothSerial.h"

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32test"); //Bluetooth device name
  Serial.println("The device started, now you can pair it with bluetooth!");
}

void loop() {
  if (Serial.available()) {
    SerialBT.write(Serial.read());
  }
  if (SerialBT.available()) {
    Serial.write(SerialBT.read());
  }
  delay(20);
}
```

## Bluetooth Project : Bluetooth Serial LED Control  <br>
**Step 1 :** Upload this code to ESP32
```
//This example code is in the Public Domain (or CC0 licensed, at your option.)
//By Evandro Copercini - 2018
//
//This example creates a bridge between Serial and Classical Bluetooth (SPP)
//and also demonstrate that SerialBT have the same functionalities of a normal Serial
// Edited for LED Control by Syed Razwanul Haque Nabil
// Founder & CEO, www.cruxbd.com , nabilcrux@gmail.com
#include "BluetoothSerial.h"

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

BluetoothSerial SerialBT;
uint8_t ledPin = 2; //GPIO 2
char state;
void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32test by CRUX"); //Bluetooth device name
  Serial.println("The device started, now you can pair it with bluetooth!");
  pinMode(ledPin, OUTPUT);
}

void loop() {
 if (SerialBT.available() > 0) {
   state = SerialBT.read();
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
**Step 2:** Download Android App [Bluetooth Terminal Android App](https://play.google.com/store/apps/details?id=project.bluetoothterminal) <br>
**Step 3:** Open App than Scan and Connect with ESP32 . Now Send H or h for LED HIGH and l or L for LED LOW.<br>
**Step 4:** Make some cool project like ESP32 Bluetooth Controlled Car/Robot<br>
**• Bluetooth Low Energy**

– Advertising<br>
– Scanning<br>
– Simultaneous advertising and scanning<br>
– Multiple connections<br>
– Asynchronous data reception and transmission<br>
– Adaptive Frequency Hopping and Channel assessment<br>
– Connection parameter update<br>
– Data Length Extension<br>
– Link Layer Encryption<br>
– LE Ping<br>

[https://www.instructables.com/id/ESP32-BLE-Android-App-Arduino-IDE-AWESOME/](https://www.instructables.com/id/ESP32-BLE-Android-App-Arduino-IDE-AWESOME/)
[https://randomnerdtutorials.com/esp32-bluetooth-low-energy-ble-arduino-ide/](https://randomnerdtutorials.com/esp32-bluetooth-low-energy-ble-arduino-ide/)