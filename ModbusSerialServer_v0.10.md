### Class: ModbusSerialServer v0.10 Documentation

#### Table of Contents
* [**Legacy**](#leg)
* [**Usage**](#usage)
* [**Constructor**](#const)
* [**Event:'client-disconnect'**](#client)
* [**Event:'closed'**](#closed)
* [**Event:'connection'**](#connect)
* [**Event:'connection-closed'**](#conn-closed)
* [**Event:'error'**](#error)
* [**Event: 'indication'**](#ind)
* [**Event: 'listening'**](#listening)
* [**Event:'modbus_exception'**](#mod-ex)
* [**Event: 'response'**](#resp)
* [**Event: 'request'**](#req)
* [**Event: 'values'**](#val)
* [**ModbusSerialServer.address**](#address)
* [**ModbusSerialServer.coils**](#coils)
* [**ModbusSerialServer.inputs**](#inputs)
* [**ModbusSerialServer.inputRegisters**](#input-reg)
* [**ModbusSerialServer.isListening**](#islistening)
* [**ModbusSerialServer.holdingRegisters**](#holding)
* [**ModbusSerialServer.maxConnections**](#maxconn)
* [**ModbusSerialServer.mode**](#mode)
* [**ModbusSerialServer.port**](#port)
* [**ModbusSerialServer.reqCounter**](#req)
* [**ModbusSerialServer.resCounter**](#res)
* [**ModbusSerialServer.supportedModbusFunctions**](#functions)
* [**ModbusSerialServer.AnalizeADU**](#analizeA)
* [**ModbusSerialServer.AnalizePDU**](#analizeP)
* [**ModbusSerialServer.BuildResponse**](#buildR)
* [**ModbusSerialServer.CreatePDU**](#CPDU)
* [**ModbusSerialServer.GetRegisterValue**](#get)
* [**ModbusSerialServer.ParseResponsePDU**](#parse)
* [**ModbusSerialServer.ProcessModbusIndication**](#process)
* [**ModbusSerialServer.SetRegisterValue**](#set)
* [**ModbusSerialServer.Start**](#start)
* [**ModbusSerialServer.Stop**](#stop)

#### <div name="leg"></div> Legacy

* [v0.6](https://github.com/hsocarras/nodbus/wiki/ModbusSerialServer)

#### <div name="usage"></div> Usage

This is the  class for Modbus serial slave inplementation on nodbus-plus library. Implement a ready to use modbus serial slave over TCP and UDP transport layer.

To import this class on user application:

```javascript
const ModbusSerialServer = require('nodbus-plus').ModbusSerialServer;
```
Note: In modbus serial indications with diferent modbus address will be ignored.

#### <div name="const"></div> Constructor:

ModbusSerialServer([port],[ tp],[ address], [mode])

Create a modbus tcp server.

* **port** The tcp or udp port to listen. Default value 502
* **tp** Transport layer, can take 2 values 'tcp' (default) or 'udp'.
* **address** Modbus address. Default value 1
* **mode** Modbus serial mode 'rtu', 'ascii'. Default 'auto'. In auto can handle both types of serial frame.

Example:
```javascript
const nodbus = require('nodbus-plus');
var localServer1 = new nodbus.ModbusSerialServer(); //default values
var localServer2 = new nodbus.ModbusSerialServer(503, 'udp') //modbus tcp on udp transport layer
```

nodbus.ModbusSerialServer is an EventEmitter with the following events:

#### <div name="client"></div> Event:'client-disconnect'

**socket** client socket that send Fin packet

Emitted when the client sends a FIN packet. The server close de connection.(On udp transport layer this event never get emitted).

#### <div name="closed"></div> Event:'closed'

Emitted when the server closes. Note that if connections exist, this event is not emitted until all connections are ended.

#### <div name="connect"></div> Event:'connection'

**socket** client socket

See https://nodejs.org/dist/latest-v6.x/docs/api/net.html#net_event_connection

Emitted when a new connection is made. (On udp transport layer this event never get emitted).

#### <div name="conn-closed"></div> Event: 'connection-closed'

**socket** The closing socket.

Emitted when a socket close.

#### <div name="error"></div> Event:'error'

**error** Object error.

Emitted when an error occurs.

#### <div name="ind"></div> Event: 'indication'

* **socket** {object}.
* **dataframe** {buffer}

Emitted when the server receive data from a client. The first argunet is a socket object in case of tcp layer or rinfo object extended with a remoteAddress and remotePort properties. See Node.js net module and UDP datagram model for more info.
The second argument is the complete dataframe received. 

#### <div name="listening"></div> Event: 'listening'

**port** {number} port which the server is listening.

Emitted when the server has been bound after calling server.listen.

See Node net module documentation

#### <div name="mod-ex"></div> Event:'modbus_exception'

**exc** {string}

Emitted when a modbus exeption is detected. See modbus protocol documentation. The server respond whit a exeption response to client. Ths event inform to user application for a modbus exception.

#### <div name="resp"></div> Event: 'response'

**resp** {object} [Response](https://github.com/hsocarras/nodbus/wiki/Response)

Emitted when a response is writen on socket.

#### <div name="req"></div> Event: 'request'

* socket {object}
* req {object} [Request](https://github.com/hsocarras/nodbus/wiki/Request)

Emitted when a request is received from a master.

#### <div name="val"></div> Event: 'values'
>add in v0.5.0

* {string} reference
* {object} values

**referece**: String indicating the reference address write. '0x' for coils or '4x' for holding register.

**values** A map object whit address as keys and values write as values. In '4x' reference de value are represented by uint.

Emitted when values are write on the server's register after a master write indication.

#### <div name="address"></div> Atribute: address

See [ModbusSlave.address](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#address)

#### <div name="coils"></div> Atribute: coils

See [ModbusSlave.coils](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#coils)

#### <div name="inputs"></div> Atribute: inputs

See [ModbusSlave.inputs](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#inputs)

#### <div name="input-reg"></div> Atribute: inputRegisters

See [ModbusSlave.inputRegisters](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#input-reg)	

#### <div name="islistening"></div> Atribute: islistening

Type {bool}

A Boolean indicating whether or not the server is listening for connections.

See https://nodejs.org/dist/latest-v6.x/docs/api/net.html#net_server_listening

#### <div name="holding"></div> Atribute: holdingRegisters

See [ModbusSlave.holdingRegisters](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#holding)

#### <div name="maxconn"></div> Atribute: maxConnections

Set the max number of connection allowed by server. On serial modbus slave only 1.

#### <div name="mode"></div> Atribute: mode

Type {string}

Slave's seria model. RTU or ASCII, if this property is set to 'auto' can wor with both kind of modbus's frame.

#### <div name="port"></div> Atribute: port

type {number}

Port of service. Default 502

#### <div name="req"></div> Atribute: reqCounter

See [ModbusSlave.reqCounter](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#req)

#### <div name="res"></div> Atribute: resCounter

See [ModbusSlave.resCounter](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#res)

#### <div name="functions"></div> Atribute: supportedModbusFunctions

See [ModbusSlave.supportedModbusFunctions](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#functions)

#### <div name="analizeA"></div> Method: AnalizeADU(adu)

* adu {Object} [ADU](https://github.com/hsocarras/nodbus/wiki/ADU)
* Return {Bool}

Cheks the adu for errors, if finds none return 0 else return 1.

#### <div name="analizeP"></div> Method: AnalizePDU(pdu)

See [ModbusSlave.AnalizePDU](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#analizeP)

#### <div name="buildR"></div> Method: BuildResponse(pdu)

See [ModbusSlave.BuildResponse](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#buildR)

#### <div name="CPDU"></div> Method: CreatePDU()

This function return a new PDU Object. See [PDU](https://github.com/hsocarras/nodbus/wiki/PDU)

#### <div name="get"></div> Method: GetRegisterValue([area][, dataAddress ][, dataType])

See [ModbusSlave.GetRegisterValue](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#get)

#### <div name="parse"></div> Method: ParseResponsePDU(resPDU, reqPDU)

See [ModbusSlave.ParseResponsePDU](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#parse)

#### <div name="process"></div> Method: ProcessModbusIndication(connectionID, dataframe)

* connectionID {number} Index of socket that send the data frame on server's connexions stack.
* dataframe {Buffer} Complete data frame received.

This function receive the indications request for master, procesing and return the modbus response. Can handle multiples modbus indications on the same data frame due to tcp coalesing.

#### <div name="set"></div> Method: SetRegisterValue(value[ ,area][, dataAddress][, dataType])

See [ModbusSlave.SetRegisterValue](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10#set)



#### <div name="start"></div> Method: Start()

Start the modbus tcp server.

#### <div name="stop"></div> Method: Stop()

Stop the modbus tcp server. All client's socket will be destroy after calling this function.
