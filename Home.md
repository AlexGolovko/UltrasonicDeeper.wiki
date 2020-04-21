# Ultrasonic Deeper 
## Idea
Ping depth with the device and get a result on the phone in real-time.
## Implementation
The controller uses the ultrasonic sensor for ping depth and sends data by wifi to the phone.
### Notes
* link = http://192.168.4.1/
* ssid = microsonar
* API {
   "status":"%s",
   "depth":"%s"
}
### Requirments
* Germetic body
* Weight is less than seventeen grams
* Turns on when touching the water
## Parts
* Controller [ESP32-WROOM-32D](https://www.espressif.com/en/products/hardware/esp32/overview)
* Ultrasonic sensor [JSN-SR04T-2.0](https://www.makerguides.com/jsn-sr04t-arduino-tutorial/)
* Battery [18650 type](https://en.wikipedia.org/?title=18650&redirect=no)
* Battery management system [TP4056](https://dlnmh9ip6v2uc.cloudfront.net/datasheets/Prototyping/TP4056.pdf)

