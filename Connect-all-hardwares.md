## 1. Connect every parts together
Put in every parts as in the following picture.
* Put in 5v power adapter
* Put in RJ45 ethernet cable. When the gateway obtains an IP, it will sound 3 beeps.
* Put in RJ45 UART USB for uploading sketch and debugging. 

Don't misplace the Internet cable and UART Console cable. They are not compatible with each other.
![Easy LoRa v2 1 - bottom - zoom in](https://user-images.githubusercontent.com/29994971/63233987-4fea1a00-c25d-11e9-939d-ea960ee7ef6e.JPG)

## 2. Attach everything together
### 2.1 Ra02 and RFM95W version
![Easy LoRa v2 1 - Interfaces](https://user-images.githubusercontent.com/29994971/63233909-ee29b000-c25c-11e9-8c4d-acd5c8c58e43.JPG)

### 2.2 RFM95W version
For RFM95 version, you can upload your code via UART USB (besides UART RJ45)
* Put in 5v power adapter
* Connect DTR/RST, GND, RXD, TXD and RTS of UART USB to DTR, GND, TXD, RXD and RTS of gateway.

UART USB

![UART USB](https://user-images.githubusercontent.com/29994971/104919345-ae727500-59c8-11eb-8547-270d74aa400c.jpg)

Attach UART USB into Easy LoRa gateway v2.1 RFM95

![UART USB for RFM95 version](https://user-images.githubusercontent.com/29994971/104919313-a1558600-59c8-11eb-9bc7-00ff4e3afb73.jpg)


