# General

In general all requests made to the api should be made using json. 
The api will also return the results in a json format. 
Currently the api also supports urlencoded requests though.
Current api version is ``v1``.
This version is included in every request url to ensure that when api changes happen, users actually have to update and encorperate the changes and don't run into issues. 
Support for old api versions might also be supported through this in future versions.

Information on the objects used by this database can be found [here](https://github.com/RodneyMKay/CO2-Sensors/wiki/Schemes).

# Error handling

If an operation fails, the api will return an appropriate html status code and a json object detailing that what went wrong.
This json object will look like the following example:
```JSON
{
  "error": {
    "status": 401,
    "message": "You must be logged in to access this resource!"
  }
}
```

# Endpoints

## Auth

Authentication for this library is handled through session cookies.
The session cookie will be automatically set on the client through http response headers when connecting to the login endpoint.
The user password is generally not sent back in any auth responses.

```
GET /api/v1/auth/currentUser/
```
Returns the ``User`` object representing the user that's currently logged in.

```
POST /api/v1/auth/login/
```
Request body should be an object containing ``username`` and ``password``.
When the user is logged in successfully, the ``User`` object of that user is returned.
If username or password are wrong, a ``404`` error is sent back.

```
POST /api/v1/auth/logout/
```
Logs out the user that is currently logged in. 
If no user is logged in, a ``401`` error is sent back.

## Clients

```
GET /api/v1/clients/
```
Lists all clients as an array of ``Client`` objects.

```
POST /api/v1/clients/
```
Adds a new client object. 
The request body should be a ``Client`` object. 
The ``id`` of the specified object will be ignored if it's specified.
Returns the an object with a success message and the newly created id, if the operation is successful.
Example: ``{"status":"OK","id":1}``

```
GET /api/v1/clients/:clientId/
```
Returns the ``Client`` object with the specified client id.

```
PUT /api/v1/clients/:clientId/
```
Changes the ``Client`` object with the specified client id.
Request body should be an object containing all properties for the ``Client`` except ``id`` since that cannot be changed.
Returns ``{"status":"OK"}`` if the action is successfully performed.

```
DELETE /api/v1/clients/:clientId/
```
Deletes the client with the specified client identified by its ``id``.
Returns ``{"status":"OK"}`` if the action is successfully performed.

## Sensors

```
GET /api/v1/clients/:clientId/sensors/
```
Returns a list of ``ClientSensor`` objects.

```
POST /api/v1/sensors/
```
Adds a new sensor object. 
The request body should be a ``Sensor`` object. 
The ``id`` of the specified object will be ignored if it's specified.
Returns the an object with a success message and the newly created id, if the operation is successful.
Example: ``{"status":"OK","id":1}``

```
GET /api/v1/sensors/:sensorId/
```
Request body should be an object containing all properties for the ``Client`` except ``id`` since that cannot be changed.
Returns the ``Sensor`` object with the specified sensor id.

```
PUT /api/v1/sensors/:sensorId/
```
Changes the ``Sensor`` object with the specified sensor id.
Request body should be an object containing all properties for the ``Sensor`` except ``id`` since that cannot be changed.
Returns ``{"status":"OK"}`` if the action is successfully performed.

```
DELETE /api/v1/sensors/:sensorId/
```
Deletes the sensor with the specified client identified by its ``id``.
Returns ``{"status":"OK"}`` if the action is successfully performed.

## Data

```
GET /api/v1/sensors/:sensorId/data/
```
Gets the data for the specified period of time.
Returns the data as an array of objects.
Each object represents a datapoint and has the following strucutre: ``{"time":<timestamp>,"value":<value>}``.
Here, ``<timestamp>`` is a unix timestamp including milliseconds and ``<value>`` is a floating point number indicating the value of the sensor at that time.

#### Query string parameters

Name | Type | Description
--- | --- | ---
from | LONG | Unix timestamp with milliseconds, representing the minimum time of a returned datapoint
to | LONG | Unix timestamp with milliseconds, representing the maximum time of a returned datapoint
