### Class: SlaveEndPoint v0.10.0 Documentation

#### Table of Contents

* [**Usage**](#usage)
* [**Constructor**](#const)
* [**Event:'drain'**](#drain)
* [**Event: 'full'**](#full)
* [**SlaveEndPoint.address**](#address)
* [**SlaveEndPoint.id**](#id)
* [**SlaveEndPoint.ip**](#ip)
* [**SlaveEndPoint.isConnected**](#isconn)
* [**SlaveEndPoint.isMaxRequest**](#ismax)
* [**SlaveEndPoint.maxRequests**](#maxreq)
* [**SlaveEndPoint.maxRetries**](#maxret)
* [**SlaveEndPoint.port**](#port)
* [**SlaveEndPoint.requestStack**](#reqstack)
* [**SlaveEndPoint.timeout**](#timeout)
* [**SlaveEndPoint.type**](#type)
* [**SlaveEndPoint.AddRequest**](#adreq)
* [**SlaveEndPoint.RemoveRequest**](#remreq)
* [**SlaveEndPoint.SearchRequest**](#searchreq)

#### <div name="usage"></div> Usage

This is the base class for a slave enpoint on ModbusTcpClient and ModbusSerialClient on nodbus-plus library. This class is not exported for the nodbus-plus library, it has to be imported manualy.

To import this class on user application:

```javascript
const ModbusSlave = require('path_to_nodbus/src/protocol/slave_endpoint');
```

#### <div name="const"></div> Constructor:

SlaveEndPoint()

Create a SlaveEndPoint.

nodbus.ModbusSlave is an EventEmitter with the following events:

#### <div name="drain"></div> Event:'drain'

Emitted when a this requestStack get 0 length, indicate that there is no current pending request sended to this slave.

#### <div name="full"></div> Event:'full'

Emitted when a this requestStack  length has reach maxRequest value, indicate that are to many request pending for response.

#### <div name="address"></div> Atribute: address

Type: {number}

The device address acording to modbus serial specification, a number between 1 and 247. The setter throw a range error when value is out of valid range.

#### <div name="id"></div> Atribute: id

Type: {any}

The devices id that identify the slave on slaveList in [ModbusMaster](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10). It could be any data thats it's accepted s key for Map object, but a representative string name should be the best choice.

Example:
```javascript
const ModbusSlave = require('path_to_nodbus/src/protocol/slave_endpoint');
let slave1 = new ModbusSlave();
slave1.id = 'PCL0114';
```

#### <div name="ip"></div> Atribute: ip

Type: {string}

The ip address of the slave if aply. Default is null.

#### <div name="isconn"></div> Atribute: isConnected

Type: {bool}

Indicate were the slave is connected or not.

#### <div name="ismax"></div> Atribute: isMaxRequest

Type: {bool}

Getter that indicate is slave's request Stack has reach is maxRequest values.

#### <div name="maxreq"></div> Atribute: maxRequests

Type: {number}

Define the max length of the request Stack. Default value is 1. 

##### Remark: Serial slave must be have 1 always on this value.

#### <div name="maxret"></div> Atribute: maxRetries

Type: {number}

When a timout ocurs, the modbus master can make a retrie attemp and send againt the recuest or inform to user app. This atribute tells to master how many retries attemp has to do before fire the timeout event. Default value is 1.

#### <div name="port"></div> Atribute: port

Type: {number}

A number indicating the TCP port.

#### <div name="reqstack"></div> Atribute: requestStack

Type: {Map}

A map object whit all  the request pending for response.

#### <div name="timeout"></div> Atribute: timeout

Type: {Number}

Time in miliseconds to wait for a response.

#### <div name="type"></div> Atribute: type

Type: {'string'}

Indicate the modbus implementation of slave. Can take 3 values 'tcp', 'rtu' or ascii.

#### <div name="adreq"></div> Method: AddRequest(req)

* req {object} [Request](https://github.com/hsocarras/nodbus/wiki/Request)
* Return {bool}

**req** request object.

This function add a request object to the request stack, fire the full event if the request stack has is max length. Return true if succes otherwise false.

#### <div name="remreq"></div> Method: RemoveRequest(req)

* req {object} [Request](https://github.com/hsocarras/nodbus/wiki/Request)

**req** request object.

This function delete a request object from the request stack, fire the drain event if the request stack's length is 0 after the operacion.

#### <div name="searchreq"></div> Method: SearchRequest(id)

* id {any} 
* Return {object}

**id** any datatype accepted as key for Map object.

This function search for the request id into requestStack. If success return the request object, otherwise return undefined.
