# Soil Moisture Sensor Experiment
## Data: SOIL_T, TEMP_T
### By: Timm Bogner
#### timmbogner@gmail.com
### Hardware Overview
| Device Role | Device Hardware |
| ------------- | ------------- |
| Front-end  | Node-RED |
| UART Gateway  | ESP32-DevKitC-32D |
| #21 Capacitive Soil v2.0 | Wemos D1 Mini 8266 |
| #22 Capacitive Soil v1.2 | Wemos D1 Mini 8266 |
| #23 Gypsum | Wemos D1 Mini 32 with Kisssys 555 module |
| #24 SHT20 | Wemos D1 Mini 8266 |


### Description:
Soil moisture is one of the most valuable metrics that a farmer can have. I've never been able to get reliable and repeatable data from the capacitive sensors that are on the market, so I put this experiment together to test out the handmade Gypsum-based soil sensor setup that user Kisssys developed and sent to me. I also coated #21's circuit in hot glue (and blasted with hot air ), while I coated the entirety of #22 with conformal coating. The SHT20 sensor is a module I found with a temp and humidity sensor protected by a metal case. I'm not sure whether it is really giving me useful data, as the humidity readings always come in between 101 and 105 when underground. The readings from the gypsum sensor seem very solid and reliable, so I'm hoping I can use them to learn what the heck is up with the CapSoil and SHT sensors.