# MQTT Protocol

## General
All Sensors have an unique ID. With its help the sensors can be identified in the MQTT-tree.

## First setup
When the Arduino is powered on for the first time, it will be in setup mode. In this mode it will send a temporary and random ID (over 1000) to the Server which will be used in the setup process.
The Arduino will reboot after the server sends, that it is finished. If some parameters are missing, the Arduino will let the server know and start the first setup again.
The needed Parameters are:
1. mqttId
2. which sensors are present
3. pinouts for the chosen sensors
4. interval of data transmission

## Setup parameters
| Who listens | MQTT adress | data type | Description |
|-------------|-------------|-----------|-------------|
| Server | **server/[registerId]** | INT | random ID (over 1000) |
| Server | **setup/[tempId]/setupStatus** | INT | will publish if an error occurred, can be triggered by /setup/[tempId]/getStatus |
| Arduino |**setup/[tempId]/setMQTTId** | INT | The server has to send a unique Id (This can happen automatically).|
| Arduino |**setup/[tempId]/activate** | INT | Sends the Arduino the [Sensortype IDs](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#sensor-types) one after the other to which it's connected to.|
| Arduino | **/setup/[tempId]/getStatus** | VOID | will send its setupStatusCode to setup/[tempId]/setupStatus |
| Arduino |**setup/[tempId]/reset** | BOOLEAN | Will reset all sent parameters.|
| Arduino |**setup/[tempId]/done** | BOOLEAN | The Arduino will reboot and start normal operation if true is sent.|

## Sensor MQTT endpoints
[value Types](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#units)
[sensor Types](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#sensor-types)

All sensors follow the structure `nodes/[mqttID]/[sensorType]/[valueType]` 
### CCS811
| MQTT adress | data type | unit | Description |
|-------------|-----------|------|-------------|
|**nodes/[mqttId]/1/1** | INT | ppm | calculated CO₂ (eCO₂) based on TVOC |
|**nodes/[mqttId]/1/2** | INT | none | air quality index |


### BME280
| MQTT adress | data type | unit | Description |
|-------------|-----------|------|-------------|
|**nodes/[mqttId]/2/4** | FLOAT | °C | temperature |
|**nodes/[mqttId]/2/5** | FLOAT | % | humidity |
|**nodes/[mqttId]/2/5** | FLOAT | hPa | air pressure |


### BME680
| MQTT adress | data type | unit | Description |
|-------------|-----------|------|-------------|
|**nodes/[mqttId]/3/4** | FLOAT | °C | temperature |
|**nodes/[mqttId]/3/5** | FLOAT | % | humidity |
|**nodes/[mqttId]/3/5** | FLOAT | hPa | air pressure |

### MH-z19
| MQTT adress | data type | unit | Description |
|-------------|-----------|------|-------------|
|**nodes/[mqttId]/4/1** | INT | ppm | 'real' CO₂ |

### Setup status codes

| Code | Description |
|------|-------------|
| 0 | invalid HMAC |
