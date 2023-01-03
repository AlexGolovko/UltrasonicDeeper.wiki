# Ultrasonic Deeper 
## Idea
Ping depth with the device and get a result on the phone in real-time.
## Implementation
The controller uses the ultrasonic sensor for ping depth and sends data by wifi to the phone.
### Requirments
* Germetic body
* Weight is less than seventeen grams
* Turns on when touching the water
## Parts
* Controller [ESP8266-ESP-12E-WeMos-MINI](https://docs.wemos.cc/en/latest/d1/d1_mini.html)
* Ultrasonic sensor [JSN-SR04T-2.0](https://www.makerguides.com/jsn-sr04t-arduino-tutorial/)
* Battery [18650 type](https://en.wikipedia.org/?title=18650&redirect=no)
* Battery management system [TP4056](https://dlnmh9ip6v2uc.cloudfront.net/datasheets/Prototyping/TP4056.pdf)
### Notes of v. 0.1
* link = http://192.168.4.1/
* ssid = microsonar
* API {
   "status":"%s",
   "depth":"%s"
}
![schema of version 0.1](https://github.com/AlexGolovko/UltrasonicDeeper/blob/master/esp8266/Sonar_v_0_1.png)
### Result of testing version "Sad John" 0.1
* Ultrasonic module works in water, tested on the depth of 1.3 m.
* Wifi range should be tested more precisely, connection lost on the short distance.
* Module should be tested in the depth water.
* Wireless charger should be added in next version
* Find the solution of waking up the deeper when water connects with it.

Flash:
* python -m esptool --port COM4 erase_flash
* python -m esptool  --chip esp32c3 --port COM4 --baud 460800 write_flash -z 0x0 esp32c3-usb-20220618-v1.19.1.bin

## Use case simplified during marshal law
* Turn on the sonar
* Connect a phone to sonar's wifi server 
* Open SonarApp
> Navigate to the sonar page:
 >>  The depth and map are shown
###
> Navigate to map page:
>>  The map with saved data is shown
* Turn off the sonar

EasyEDA  
 * for PCB prototype  

Fritzing  
 * for visual prototype  


Notes of 0.2  
try Seeed Studio XIAO ESP32C3 and DYP-A19 Device Ultrasonic

