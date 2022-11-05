### By: Timm Bogner
## Data: SOIL_T, TEMP_T
#### timmbogner@gmail.com
### Hardware Overview
| Device Role | Device Hardware |
| ------------- | ------------- |
| Front-end  | Node-RED on Windows 10 |
| UART Gateway  | ESP32-DevKitC-32D |
| #21 Capacitive Soil v2.0 | Wemos D1 Mini 8266 and LiPo Battery |
| #22 Capacitive Soil v1.2 | Wemos D1 Mini 8266 and LiPo Battery  |
| #23 Gypsum | Wemos D1 Mini 32 with Kisssys 555 module and LiPo Battery  |
| #24 SHT20 | Wemos D1 Mini 8266 and LiPo Battery  |


### Description:
Soil moisture levels in remote areas are one of the most valuable metrics that a farmer can have. There are a few options available for DIY, but nothing that would be considered simple, reliable, AND inexpensive. I put this experiment together to test out the [handmade Gypsum-based soil sensor](https://www.printables.com/model/176752-gypson-water-sensor) setup that user Kisssys developed and sent to me. This sensor, along with a simple 555 module could be a great option for those who need it.
As for the other sensors, I coated CapSoil v2.0's circuit in hot glue (and blasted with hot air) and coated the entirety of v1.2 with conformal coating. The SHT20 sensor is a module I found with a temp and humidity sensor protected by a metal-mesh case intended for soil. I'm not sure whether it is really giving me useful data, as the humidity readings always come in between 101 and 105 when underground. The readings from the gypsum sensor seem very solid and reliable, so I'm hoping I can use them to learn what the heck is up with the CapSoil and SHT sensors.
![IMG_20221011_072730736](https://user-images.githubusercontent.com/64260873/195216066-768cab17-ac72-44ce-bd36-4337323cbb7c.jpg)
![IMG_20221011_072913866](https://user-images.githubusercontent.com/64260873/195215978-056c060c-f832-4f8d-b46e-1533cf58ba1e.jpg)
![IMG_20221011_073138972](https://user-images.githubusercontent.com/64260873/195215790-0a50b8e3-647e-4989-aaf9-c99609bdcc6b.jpg)
![IMG_20221011_073643784](https://user-images.githubusercontent.com/64260873/195215592-edf8cc9a-9d89-4762-8bb8-53f4c62bc48c.jpg)
![IMG_20221011_074425848](https://user-images.githubusercontent.com/64260873/195215390-92e33402-79a8-4d24-80b1-c97f875faade.jpg)
![IMG_20221011_074638889](https://user-images.githubusercontent.com/64260873/195215101-20a84f96-65ed-403e-90a5-a2b786a73be4.jpg)
