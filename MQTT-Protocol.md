# MQTT Protocol

## General
All Sensors have an unique ID. With its help the sensors can be identified in the MQTT-tree.

## First setup
When the Arduino is first powered on, it will be in setup mode. In this mode it will send a temporary and random ID over 1000 to [server/registerID] which will be used while the first setup process.
The Arduino will reboot after the server sends that it is finished. If some parameters are missing, the Arduino will let the server know and start the first setup again.
The needed Parameters are:
1. sensorID
2. which sensors are present
3. pinouts for the chosen sensors
4. interval of data transmission

## Setup parameters
**setup/[tempID]/setID** {int}

The server has to send a unique ID (This can happen automatically).


**setup/[tempID]/[CCS811 / BME680 / MH-z19]/activate** {boolean}

Tells the Arduino which Sensors it is connected to.


**setup/[tempID]/reset** {boolean}

Will reset all sent parameters.


**setup/[tempID]/done** {boolean}

The Arduino will reboot and start normal operation if true is sent.


## Sensor pinouts
### CCS811
**nodes/[ID]/CCS811/TVOC**

Air quality index

**nodes/[ID]/CCS811/eCO2**

calculated CO2 based on TVOC in ppm

### BME280
asdf

### BME680
asdf

### MH-z19
asdf