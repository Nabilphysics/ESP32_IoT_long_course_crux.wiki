## Class : 7 (3 Hours)<br>
* Discussion About Previous Class 
* EEPROM 
* OTA
* Motor Control Theory
<br>

## EEPROM <br>
EEPROM (also E2PROM) stands for Electrically Erasable Programmable Read-Only Memory and is a type of non-volatile memory used in computers, integrated in microcontrollers for smart cards and remote keyless system, and other electronic devices to store relatively small amounts of data but allowing individual bytes to be erased and reprogrammed.<br>
Suppose you wanna make a fan regulator which control fan by 10 steps where 10 is highest and 0 is lowest(here i is variable for fan speed). Now suppose you go to sleep and fan speed is 10 . If power failure happens your fan will automatically go to 0 speed as ESP32 restarts. To solve this problem we have to store the value of i to a non-volatile memory which is EEPROM. non-volatile memory will not erase during power failure. <br>
See the below code . We are increasing value of i by entering H or h in serial monitor. Than if you reset the esp32 value of i will persist. <br>

```
#include <EEPROM.h>
int i= 0; 
int eepromAddress = 0;
char state;

void setup() {
Serial.begin(9600);
EEPROM.begin(1);// 1 byte of EEPROM memory
i = EEPROM.read(eepromAddress);
}
void loop() {
 if (Serial.available() > 0) {
   state = Serial.read();
   if (state == 'H' || state == 'h') {
    
     i=i+1;
     EEPROM.write(eepromAddress,i);
     EEPROM.commit();
     delay(1);
   }
   if(i>10) {
   i=0;
   }
}
Serial.println(i);
}
```
<br>
To learn details about eeprom see below links. (Teacher will explain in class)<br>
[http://tinkerman.cat/eeprom-rotation-for-esp8266-and-esp32/](http://tinkerman.cat/eeprom-rotation-for-esp8266-and-esp32/)
<br>
[https://github.com/G6EJD/Using-ESP8266-EEPROM/blob/master/ESP8266_Reading_and_Writing_EEPROM.ino](https://github.com/G6EJD/Using-ESP8266-EEPROM/blob/master/ESP8266_Reading_and_Writing_EEPROM.ino)
<br>
## OTA  <br>
Workflow : [https://github.com/espressif/esp-idf/tree/master/examples/system/ota](https://github.com/espressif/esp-idf/tree/master/examples/system/ota)