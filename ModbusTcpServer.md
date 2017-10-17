### Class: ModbusTcpServer v0.4.0 Documentation

#### Table of Contents
* [**Constructor**](#const)
* [**Event:'access-denied'**](#acces)
* [**Event:'client-disconnect'**](#client)
* [**Event:'closed'**](#closed)
* [**Event:'connection'**](#connect)
* [**Event:'connection-closed'**](#conn-closed)
* [**Event:'error'**](#error)
* [**Event: 'listening'**](#listening)
* [**Event:'modbus_exeption'**](#mod-ex)
* [**Event: 'response'**](#resp)
* [**ModbusTcpServer.coils**](#coils)
* [**ModbusTcpServer.inputs**](#inputs)
* [ModbusTcpServer.inputRegisters](#input-reg)
* [ModbusTcpServer.isListening](#islistening)
* [ModbusTcpServer.holdingRegisters](#holding)
* [ModbusTcpServer.maxConnections](#maxconn)
* [ModbusTcpServer.port](#port)
* [ModbusTcpServer.ProcessModbusIndication](#process)
* [ModbusTcpServer.readData](#read)
* [ModbusTcpServer.SetData](#set)
* [ModbusTcpServer.Start](#start)
* [ModbusTcpServer.Stop](#stop)
* [ModbusTcpServer.supportedModbusFunctions](#functions)

##### <div name="const"></div> Constructor:

ModbusTcpServer(port)

Create a modbus tcp server.

The default value for port is 502

Example:

	const nodbus = require('nodbus');
	var localServer = new nodbus.ModbusTcpServer();

net.Server is an EventEmitter with the following events:

##### <div name="acces"></div> Event: 'access-denied'
{net.socket} The connection object.

Emited when a incoming conection is refused by server.

##### <div name="client"></div> Event:'client-disconnect'

Emitted when the client sends a FIN packet.

##### <div name="closed"></div> Event:'closed'

Emitted when the server closes. Note that if connections exist, this event is not emitted until all connections are ended.

##### <div name="connect"></div> Event:'connection'

{net.socket} The connection object.

See https://nodejs.org/api/net.html

Emitted when a new connection is made.

##### <div name="conn-closed"></div> Event: 'connection-closed'

{net.socket} The connection object.

Emitted when a socket close.

##### <div name="error"></div> Event:'error'

{object} error

Emitted when an error occurs.

##### <div name="listening"></div> Event: 'listening'

{port} port which the server listen.

Emitted when the server has been bound after calling server.listen.

See https://nodejs.org/api/net.html

##### <div name="mod-ex"></div> Event:'modbus_exeption'

Emitted when a modbus exeption is detected. See modbus protocol documentation. The server respond whit a exeption response to client.

#### <div name="resp"></div> Event: 'response'

{Buffer} response

Emitted when a response buffer is writen on socket.

#### <div name="coils"></div> Atribute: 'coils'

Type: buffer

Represent the coils registers of a modbus slave. By default are 1024 coils. The coils 0-7 are in first coil buffer's Byte.

Example:

		//set true coils 0, 1, 3, 4;
		localServer.coils[0] = 0x1B

