# MQTT Protocol

## General
All Sensors have an unique ID. With its help the sensors can be identified in the MQTT-tree.

## First setup
When the Arduino is powered on for the first time, it will be in setup mode. In this mode it will send a temporary and random ID over 1000 to [server/registerID] which will be used in the setup process.
The Arduino will reboot after the server sends, that it is finished. If some parameters are missing, the Arduino will let the server know and start the first setup again.
The needed Parameters are:
1. mqttID
2. which sensors are present
3. pinouts for the chosen sensors
4. interval of data transmission

## Setup parameters
| MQTT adress | data type | Description |
|-------------|-----------|-------------|
|**setup/[tempID]/setMqttID** | int | The server has to send a unique ID (This can happen automatically).|
|**setup/[tempID]/activate** | int | Sends the Arduino the [SensorIDs](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#sensor-types) to which it's connected to.|
|**setup/[tempID]/reset** | boolean | Will reset all sent parameters.|
|**setup/[tempID]/done** | boolean | The Arduino will reboot and start normal operation if true is sent.|

## Sensor pinouts
### CCS811
| MQTT adress | data type | Description |
|-------------|-----------|-------------|
|**nodes/[mqttID]/CCS811/TVOC** | INT | Air quality index|
|**nodes/[mqttID]/CCS811/eCO2** | ppm | calculated CO2 based on TVOC in ppm

### BME280
| MQTT adress | data type | Description |
|-------------|-----------|-------------|
|**nodes/[mqttID]/bme680/**

### BME680
| MQTT adress | data type | Description |
|-------------|-----------|-------------|

### MH-z19
| MQTT adress | data type | Description |
|-------------|-----------|-------------|
