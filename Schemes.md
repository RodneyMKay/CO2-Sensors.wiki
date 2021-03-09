# Objects

## User
Represents one person with access to the webiterface.

Field | Type | Description
--- | --- | ---
id | INT | Numeric unique identifier for the user
username | STRING | Username of the user used for the login
password | STRING | Password of the user  
permissions | INT | Bitmask with different permissions, explained [here](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#permissions)

**Note:** For security reasons, the server never returns the password.

## Client
Represents one arduino microcontroller.

Field | Type | Description
--- | --- | ---
id | INT | Numeric unique identifier for the client
mqttId | INT | Identifier, which is used to transmit the data through the mqtt channel
name | STRING | Name of the sensor in the webinterface (usually the physical location of the sensor, like "A205" or "A205 (front)")

## Sensor
Represents a value producing sensor. Note that one physical device, like a BME280 can have multiple sensors integrated into it, measuring in different things, like humidity, temperature, etc.

Field | Type | Description
--- | --- | ---
id | INT | Numeric unique identifier for the sensor
clientId | INT | Id of the client this sensor is attached to
sensorType | INT | Type of sensor this is, can be one of the values specified [here](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#sensor-types)
valueType | INT | Type of value recorded by this sensor, can be one of the values specified [here](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes#value-types)

# Values

## Permissions
Permissions are represented as an integer value, with the different bits in the permissions, indicating which values are detailed.

Bitmask | Name
--- | ---
0x01 | Manage clients
0x02 | Manage sensors
0x04 | Manage users
0x08 | Global settings

## Sensor Types
The currently supported sensor types and their ids are:

Id | Sensor
--- | ---
1 | CCS811
2 | BME280
3 | BME680
4 | MH-z19

## Value types
The currently supported value types are:

Id | Name | Unit | Description
--- | --- | --- | ---
1 | eCO2 | ppm | **e**stimated CO2
2 | TVOC | none | **T**otal **V**olatile **O**rganic **C**ompounds (or air quality)
3 | iaq | none | **I**ndoor **A**ir **Q**uality
4 | temp | °C | a temperature
5 | hum | % | air humidity
6 | pressure | hPa | current airpressure (aka mBar)
7 | gas | none | actually it's Ω but ¯\\_(ツ)_/¯
8 | CO2 | ppm | 'real' CO2
