# MQTT Protocol

## General
All Sensors have an unique ID. With its help the sensors can be identified in the MQTT-tree.

## First setup
When the Arduino is powered on for the first time, it will be in setup mode. In this mode it will send a temporary and random ID over 1000 to [server/registerID] which will be used in the setup process.
The Arduino will reboot after the server sends, that it is finished. If some parameters are missing, the Arduino will let the server know and start the first setup again.
The needed Parameters are:
1. sensorID
2. which sensors are present
3. pinouts for the chosen sensors
4. interval of data transmission

## Setup parameters
| MQTT adress | data type | Description |
|-------------|-----------|-------------|
|**setup/[tempID]/setID** | int | The server has to send a unique ID (This can happen automatically).|
|**setup/[tempID]/[CCS811 / BME680 / MH-z19]/activate** | boolean |Tells the Arduino which Sensors it is connected to.|
|**setup/[tempID]/reset** | boolean | Will reset all sent parameters.|
|**setup/[tempID]/done** | boolean | The Arduino will reboot and start normal operation if true is sent.|

## Sensor pinouts
### CCS811
| MQTT adress | data type | Description |
|-------------|-----------|-------------|
|**nodes/[ID]/CCS811/TVOC** | INT | Air quality index|
|**nodes/[ID]/CCS811/eCO2** | ppm | calculated CO2 based on TVOC in ppm

### BME280
| MQTT adress | data type | Description |
|-------------|-----------|-------------|

### BME680
| MQTT adress | data type | Description |
|-------------|-----------|-------------|

### MH-z19
| MQTT adress | data type | Description |
|-------------|-----------|-------------|
