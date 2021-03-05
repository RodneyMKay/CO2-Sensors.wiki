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

## Sensor MQTT endpoints
[units](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#units)
[sensorTypes](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#sensor-types)

All sensors follow the structure `nodes/[mqttID]/[sensorId]/[unit]` 
### CCS811
| MQTT adress | data type | unit | Description |
|-------------|-----------|------|-------------|
|**nodes/[mqttID]/1/1** | INT | ppm | calculated CO2 based on TVOC in ppm|
|**nodes/[mqttID]/1/2** | INT | none | air quality index |


### BME280
| MQTT adress | data type | unit | Description |
|-------------|-----------|------|-------------|
|**nodes/[mqttID]/2/4** | FLOAT | °C | temperature |
|**nodes/[mqttID]/2/5** | FLOAT | % | humidity |
|**nodes/[mqttID]/2/5** | FLOAT | hPa | air pressure |


### BME680
| MQTT adress | data type | unit | Description |
|-------------|-----------|------|-------------|
|**nodes/[mqttID]/3/4** | FLOAT | °C | temperature |
|**nodes/[mqttID]/3/5** | FLOAT | % | humidity |
|**nodes/[mqttID]/3/5** | FLOAT | hPa | air pressure |

### MH-z19
| MQTT adress | data type | unit | Description |
|-------------|-----------|------|-------------|
