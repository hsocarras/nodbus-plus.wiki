### Class: Requests v0.10.0 Documentation

#### Table of Contents

* [**Usage**](#usage)
* [**Constructor**](#const)
* [**Request.adu**](#adu)
* [**Request.id**](#id)
* [**Request.onTimeout**](#ontime)
* [**Request.timeout**](#timeout)
* [**Request.type**](#type)
* [**Request.slaveID**](#sid)
* [**Request.StartTimer**](#star)
* [**Request.StopTimer**](#stop)


#### <div name="usage"></div> Usage

This is the class for the request object use in ModbusTcpClient and ModbusSerialClient on nodbus-plus library. 

#### <div name="const"></div> Constructor:

Request(type)

* type {string}. indicate the type of request. Can be 'tcp', 'rtu' or 'asscii'.

Create a Request.

#### <div name="adu"></div> Atribute: adu

Type: {object} [ADU](https://github.com/hsocarras/nodbus/wiki/ADU)

The adu object of modbus frame.

#### <div name="id"></div> Atribute: id

Type: {number}

In modbus tcp is the transaction counter, in modbus serial is the reqCounter. The modbus tcp have also a reqCounter and the value match with the request counter but the transaction counter is restricted to 2 bytes uint and te reqCounter not.

#### <div name="ontime"></div> Atribute: onTimeout

Type: {function}

This property is the callback function to call when the internal timer has reach the timeout value.

Example:
```javascript
    Request.onTimeout = Master.EmitTimeout.bind(Master);
```

#### <div name="type"></div> Atribute: type

Type: {'string'}

Indicate the modbus implementation of slave. Can take 3 values 'tcp', 'rtu' or ascii.

#### <div name="sid"></div> Atribute: slaveID

Type: {any}

The devices id that identify the slave on slaveList in [ModbusMaster](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10). It could be any data thats it's accepted s key for Map object, but a representative string name should be the best choice.


#### <div name="start"></div> Method: StartTimer()

This function start the internal timer, when the timer reach the timeout value the function onTimeout is executed.

#### <div name="stop"></div> Method: StopTimer()

This function stop the internal timer.