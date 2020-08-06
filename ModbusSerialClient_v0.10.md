### Class: ModbusSerialClient v0.10 Documentation

#### Table of Contents
* [**Legacy**](#leg)
* [**Usage**](#usage)
* [**Constructor**](#const)
* [**Event:'connect'**](#connect)
* [**Event:'data'**](#data)
* [**Event:'disconnect'**](#disconn)
* [**Event:'error'**](#error)
* [**Event:'idle'**](#idle)
* [**Event:'inactive'**](#ina)
* [**Event:'indication'**](#ind)
* [**Event:'modbus_exeption'**](#mod-ex)
* [**Event: 'raw_data'**](#raw)
* [**Event: 'ready'**](#ready)
* [**Event: 'request'**](#req)
* [**Event: 'response'**](#res)
* [**Event: 'timeout'**](#timeout)
* [**ModbusSerialClient.isIdle**](#idle_status)
* [**ModbusSerialClient.reqCounter**](#req)
* [**ModbusSerialClient.resCounter**](#res)
* [**ModbusSerialClient.slaveList**](#slist)
* [**ModbusSerialClient.AddSlave**](#addSlave)
* [**ModbusSerialClient.CreatePDU**](#CPDU)
* [**ModbusSerialClient.CreateRequestPDU**](#createRPDU)
* [**ModbusSerialClient.ForceMultipleCoils**](#forcem)
* [**ModbusSerialClient.ForceSingleCoil**](#forces)
* [**ModbusSerialClient.isSlaveReady**](#isready)
* [**ModbusSerialClient.MaskHoldingRegister**](#mask)
* [**ModbusSerialClient.ParseResponsePDU**](#parse-respdu)
* [**ModbusSerialClient.PresetMultipleRegisters**](#presetm)
* [**ModbusSerialClient.PresetSingleRegister**](#presets)
* [**ModbusSerialClient.ReadCoilStatus**](#rcoils)
* [**ModbusSerialClient.ReadHoldingRegisters**](#rholr)
* [**ModbusSerialClient.ReadInputRegisters**](#rinpr)
* [**ModbusSerialClient.RemoveSlave**](#remove)
* [**ModbusSerialClient.ReadInputStatus**](#rinp)
* [**ModbusSerialClient.slaveDevice**](#slave)
* [**ModbusSerialClient.Start**](#start)
* [**ModbusTcpServer.Stop**](#stop)


#### <div name="leg"></div> Legacy

* [v0.6](https://github.com/hsocarras/nodbus/wiki/ModbusSerialClient)

#### <div name="usage"></div> Usage

This is the  class for Modbus Serial Client inplementation on nodbus-plus library. Implement a ready to use modbus serial master over TCP and UDP transport layer.

To import this class on user application:

```javascript
const ModbusSerialClient = require('nodbus-plus').ModbusSerialClient;
```

#### <div name="const"></div> Constructor:

ModbusSerialClient([ tp])

Create a modbus serial master.

  * **tp** Transport layer, can take 2 values 'tcp' (default) or 'udp'.

Example:
```javascript
const nodbus = require('nodbus-plus');
var Master1 = new nodbus.ModbusSerialClient(); //default values
var Master2 = new nodbus.ModbusSerialClient('udp') //modbus serial on udp transport layer
```

nodbus.ModbusSerialClient is an EventEmitter with the following events:

#### <div name="connect"></div> Event: 'connect'

{string} id: The id of slave who is succesfuly connected.Is recomended tha id should be a string with a slave representative tag name.

Emitted when a socket connection is successfully established.

#### <div name="data"></div> Event: 'data'

* **id** {string} The slave's id who emit the data.
* **data** {map} map whit register:value pairs.

Emitted when a valid response is received from slave. The argument data is a map object whit pairs register:value.

Example:
```javascript
client.on('data', function(id, data){
    console.log('Data from: ' + id);
    data.forEach(function(value, key){            
        console.log(`register:${key} = ${value}`);
        })
    })
    client.ReadHoldingRegisters('plc1', 1, 2);
    // Data from plc1
    // register:4x1 = 10
    // register:4x2 = 2
```
Note: use event [response](#res) instead

#### <div name="disconn"></div> Event:'disconnect'

* **id** {any} The id of slave.
* **had_error**  {boolean}

Emitted once the socket is fully closed. The argument had_error is a boolean which says if the socket was closed due to a transmission error.

#### <div name="error"></div> Event:'error'

* **id** {string} The id of slave.
* **error** {object} 

Emitted when an error occurs.

#### <div name="idle"></div> Event:'idle'

{string} id: For compatibility purpose. id has always the value of 'master' on serial client.

Emitted when a response is received from slave or timeout event is fired. Indicate that the client is free to send other indication.

#### <div name="ina"></div> Event:'inactive'

{string} id: The id of slave.

Emitted when no activity has happen for 1 minute on a  slave.

#### <div name="ind"></div> Event:'indication'

* **id** {string} The id of slave.
* **indication** {Buffer} indication buffer writes on socket

Emitted when a indication buffer is writen on socket.

Note: Use event request instead

#### <div name="mod-ex"></div> Event:'modbus_exeption'

* **id** {string} The id of slave.
* **descripcion** {string} Descripcion off exception.

Emitted when a modbus exeption is received from server.

#### <div name="raw"></div> Event: 'raw'

* **id** {string} id: The id of slave.
* **dataframe** {Buffer} Complete data frame received from socket.

Emitted when a data is received from server. The argument response is the buffer received.

#### <div name="ready"></div> Event: 'ready'

Emitted when the Start method has finished to conect with every slave.

#### <div name="req"></div> Event: 'request'

* **id** {string} Slave´s id
* **req** {object} [Request](https://github.com/hsocarras/nodbus/wiki/Request)

Emitted when a indication buffer is writen on socket.

#### <div name="res"></div> Event: 'response'

* **id** {string} Slave´s id
* **res** {object} [Request](https://github.com/hsocarras/nodbus/wiki/Response)

Emitted when a valid response buffer is received from a slave.

#### <div name="timeout"></div> Event: 'timeout'

* **id** {string} The id of slave.
* **req** {Object} The timeout request.

Emitted when a interval of time passed without a server's response for a modbus's request.

Note: The timeout event is emitted affter the maxRetries number is reached.

#### <div name="idle_status"></div> Atribute: isIdle

Type: {bool}

A Boolean indicating whether or not the client is free to send a request to server.

#### <div name="req"></div> Atribute: reqCounter

See [ModbusMaster.reqCounter](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10#req)

#### <div name="res"></div> Atribute: resCounter

See [ModbusMaster.resCounter](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10#res)

#### <div name="slist"></div> Atribute: slaveList

See [ModbusMaster.slaveList](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10#slist)

#### <div name="addSlave"></div> Method: AddSlave(id, slave)

* **id** {String}: Unique tag name for the slave.
* **slave** {Object}: Object slave whit the following properties:


{

* **address** {number} Modbus address. A mumber between 1 and 247. Defaul 247
* **ip** {string} slave's ip address. Necesary when slave is modbus tcp or serial over tcp. Default '127.0.0.1'
* **maxRequests** Max slave's request stack name. Default 16.
* **maxRetries** {number} : max retries attemps after a timeout event is emmitted. Default 1.
* **port** {number} slaves's port. Default 502
* **timeout** {number}: default 1000. Time in miliseconds to await for a slave response.
* **type** {string} Indicating the slave's type 'tcp', 'rtu' or 'ascii'. Default 'tcp'    

}

This method create a new slave device into the master stack.

Example:
```javascript
//add a tcp slave with timeout  50 ms     
client.AddSlave('plc1', {address:1, timeout:50, ip:'192.168.1.25', maxRetries:2})
```

#### <div name="CPDU"></div> Method: CreatePDU()

See [ModbusMaster.CreatePDU](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10#CPDU)

#### <div name="createRPDU"></div> Method: CreateRequestPDU([modbusFunction][, startAddress][, pointsQuantity] [, values])

See [ModbusMaster.CreateRequestPDU](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10#createRPDU)

#### <div name="forcem"></div> Method: ForceMultipleCoils(id, forceData [, startCoil])

* **id**: slave's id.
* **forceData**: array of boleans with the values to force with.
* **startRegister**: number with the register to force. Default 0.
* **return**: bool. True if succes, false otherwise.

This method send the modbus indication to force multiples coils on the slave.

Example:
```javascript
//forcing coils 3 to 10 to 1 0 0 0 1 1 1 0
client.ForceMultipleCoils('plc1', [1 0 0 0 1 1 1 0], 2);
```

#### <div name="forces"></div> Method: ForceSingleCoil(id, value [, startCoil])

* **id** slave's id.
* **value** boolean with the value to force.
* **startCoil** number with the coil to force. Default 0.
* **return** bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to mask register on the slave.

#### <div name="isready"></div> Method: isSlaveReady(id)

See [ModbusMaster.isSlaveReady](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10#isready)

#### <div name="mask"></div> Method: MaskHoldingRegister(id, value [, startRegister])

* **id** slave's id.
* **value** array with values to mask in littel endian, 0 to mask 0, 1 to mask 1 and -1 to keep the original value.
* **startRegister** number with the register to mask. Default 0.
* **return** bool. True if succes.

This method send the modbus indication to read coils from the slave, function 22 of modbus protocol.

Example:
```javascript
//mask register 3 with original value of  0x9E36 [0 1 1 0   1 1 0 0    0 1 1 1   1 0 0 1]
//desired values are [1 0 0 1  -1 0 1 -1  -1 -1 0 0  1 1 -1 0]
let values = [1, 0, 0, 1, -1, 0, 1, -1, -1, -1, 0, 0, 1, 1, -1, 0];
client.MaskHoldingRegister('plc1', value, 3);

//result 0x3259 [1 0 0 1   1 0 1 0    0 1 0 0   1 1 0 0]
```

#### <div name="parse-respdu"></div> Method: ParseResponsePDU(resPDU, reqPDU)

See [ModbusMaster.ParseResponsePDU](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10#parse-respdu)

#### <div name="presetm"></div> Method: PresetMultipleRegisters(id, forceData [, startCoil])

* **id** slave's id.
* **forceData** array of number with the values to force with.
* **startRegister** number with the register to force. Default 0.
* **return** bool. True if succes.

This method send the modbus indication to force multiples registers on the slave.

Example:
```javascript
//forcing 3 to 3.14, 5 = -254, 6 to 70589
client.ForceMultipleRegisters('plc1', [3.14 -254 70589], 3);
```

#### <div name="presets"></div> Method: PresetSingleRegister(id, value [, startRegister])

* **id** slave's id.
* **value** number with the value to force. the values should be in range of  -32767 to 65535.
* **startRegister** number with the register to force. Default 0.
* **return** bool. True if succes.

This method send the modbus indication to force single coil on the slave.

#### <div name="rcoils"></div> Method: ReadCoilStatus(id [, startCoil [, coilQuantity]])

* **id** slave's id.
* **startCoil** number with the first coil to read. Start at 0.
* **coilQuantity** number of coils to read. Default value is 1.
* **return** {bool}. True if succes.

This method send the modbus indication to read coils from the slave.

#### <div name="rholr"></div> Method: ReadHoldingRegisters(id [, startRegister[, RegisterQuantity]])

* **id** slave's id.
* **startRegister** number with the first register to read. Start at 0.
* **RegisterQuantity** number of holdings registers to read. Default value is 1.
* **return** {bool} True if succes.

This method send the modbus indication to read holding registers from the slave.

#### <div name="rinpr"></div> Method: ReadInputRegisters(id [,startRegister[, RegisterQuantity]])

* **id** slave's id.
* **startRegister** number with the first register to read. Start at 0.
* **RegisterQuantity** number of holdings registers to read. Default value is 1.
* **return** {bool] True if succes.

This method send the modbus indication to read inputs registers from the slave.

#### <div name="rinp"></div> Method: ReadInputStatus(id [, startInput [, inputQuantity]])

* **id** slave's id.
* **startInput** number with the first input to read. Start at 0.
* **inputQuantity** number of inputs to read. Default value is 1.
* **return** bool. True if succes.

This method send the modbus indication to read inputs from the slave.

#### <div name="remslave"></div> Method: RemoveSlave(id)

See [ModbusMaster.RemoveSlave](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10#remslave)

#### <div name="start"></div> Method: Start(id)

* **id** slave's id.
* **return** {object} Promise. The Start method return a promise resolved when the client succesfuly connect to a slave device, if Start is called wihtout parameters, the promise resolve when all client are succesfully connected.

Connect the modbus tcp client to slave selected or try to connect with every slaves in slave list if no slave is defined. The promise is resolve or rejected with slaves's id as parameter

Example:
```javascript
modbusSerialClient.AddSlave ('plc1', {port:502, ip:'127.0.0.1', timeout:50, address:10});

let promise = modbusSerialClient.Start();

promise.then(function(value){
  console.log('conected to:');
  console.log(value);  
}, function(value){
  console.log('fail to conect to');
  console.log(value);  
});
```

#### <div name="stop"></div> Method: Stop(id)

* **id** slave's id.
* **return** {object} Promise. The Stop method return a promise resolved when the client succesfuly close the slave device, or if id is undefined the promise resolve when all client are closed.
