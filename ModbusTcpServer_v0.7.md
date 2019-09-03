### Class: ModbusTcpServer v0.7.1 Documentation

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
* [**Event: 'values'**](#val)
* [**ModbusTcpServer.coils**](#coils)
* [**ModbusTcpServer.inputs**](#inputs)
* [**ModbusTcpServer.inputRegisters**](#input-reg)
* [**ModbusTcpServer.isListening**](#islistening)
* [**ModbusTcpServer.holdingRegisters**](#holding)
* [**ModbusTcpServer.maxConnections**](#maxconn)
* [**ModbusTcpServer.modbusAddress**](#modbusAddress)
* [**ModbusTcpServer.port**](#port)
* [**ModbusTcpServer.supportedModbusFunctions**](#functions)
* [**ModbusTcpServer.ProcessModbusIndication**](#process)
* [**ModbusTcpServer.GetData**](#get)
* [**ModbusTcpServer.SetData**](#set)
* [**ModbusTcpServer.Start**](#start)
* [**ModbusTcpServer.Stop**](#stop)


##### <div name="const"></div> Constructor:

ModbusTcpServer(port)

Create a modbus tcp server.

The default value for port is 502

Example:

	const nodbus = require('nodbus-plus');
	var localServer = new nodbus.ModbusTcpServer();

nodbus.ModbusTcpServer is an EventEmitter with the following events:

##### <div name="acces"></div> Event: 'access-denied'
{net.socket} The connection object.

Emited when a incoming conection is refused by server.

##### <div name="client"></div> Event:'client-disconnect'

Emitted when the client sends a FIN packet.

##### <div name="closed"></div> Event:'closed'

Emitted when the server closes. Note that if connections exist, this event is not emitted until all connections are ended.

##### <div name="connect"></div> Event:'connection'

{net.socket} The connection object.

See https://nodejs.org/dist/latest-v6.x/docs/api/net.html#net_event_connection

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

See https://nodejs.org/dist/latest-v6.x/docs/api/net.html#net_event_listening

##### <div name="mod-ex"></div> Event:'modbus_exeption'

Emitted when a modbus exeption is detected. See modbus protocol documentation. The server respond whit a exeption response to client.

#### <div name="resp"></div> Event: 'response'

{Buffer} response

Emitted when a response buffer is writen on socket.

#### <div name="val"></div> Event: 'values'
>add in v0.5.0

* {string} reference
* {object} values

**referece**: String indicating the reference address write. '0x' for coils or '4x' for holding register.

**values** A map object whit address as keys and values write as values. In '4x' reference de value are represented by uint.

Emitted when values are write on the server.

#### <div name="coils"></div> Atribute: coils

Type: {Object}

Represent the coils 0x reference address of a modbus slave. By default are 1024 coils. User app can extend or reduce the coils quantity calling the function ReSize() with the new size. To access directly to coils values use functions ReadData and WriteData.

Note: It's better the hight level api SetData() or GetData() from ModbusSlave instance to perform this acction.

Example:

		//Extending coils.
		// Warning ReSize function create a new Buffer filled with 0.
		localServer.coils.ReSize(2048);
		//set true coils 0, 1
		localServer.coils.WriteData(true, 0);
		localServer.coils.WriteData(true, 1);
		//Getting the value of coil 12
		localServer.coils.ReadData(12);

#### <div name="inputs"></div> Atribute: inputs

Type: {Object}

Represent the inputs 1x reference address of a modbus slave. By default are 1024 inputs. User app can extend or reduce the inputs quantity calling the function ReSize() with the new size. To access directly to inputs values use functions ReadData and WriteData. See example from coils section.

Note: It's better the hight level api SetData() or GetData() from ModbusSlave instance to perform this acction.

#### <div name="input-reg"></div> Atribute: inputRegisters

Type: {Object}

Represent the inputs registers 3x reference address of a modbus slave. By default are 1024 inputs registers.  User app can extend or reduce the input sregisters length calling the function ReSize() with the new size. To access directly to a register value use functions GetData() or SetData() of ModbusSlave.

Example:

		//Extending Registers
		localServer.inputsRegisters.ReSize(2048).
		

#### <div name="islistening"></div> Atribute: islistening

Type {bool}

A Boolean indicating whether or not the server is listening for connections.

See https://nodejs.org/dist/latest-v6.x/docs/api/net.html#net_server_listening

#### <div name="holding"></div> Atribute: holdingRegisters

Type: {Object}

Represent the holding registers 4x reference address of a modbus slave. By default are 1024 holding registers. User app can extend or reduce the registers length calling the function ReSize() with the new size. To access directly to a register value use functions GetData() or SetData() of ModbusSlave.

#### <div name="maxconn"></div> Atribute: maxConnections

Set the max number of connection allowed by server.

See https://nodejs.org/dist/latest-v6.x/docs/api/net.html#net_server_maxconnections

#### <div name="modbusAddress"></div> Atribute: modbusAddress

Type: {Buffer}

The device address acording to modbus serial specification, a number between 1 and 247. The setter throw a range error when value is invalid.

#### <div name="port"></div> Atribute: port

type {number}

Port of service. Default 502

#### <div name="functions"></div> Atribute: supportedModbusFunctions

type {number[]}

Array with server's suported modbus funcions.

#### <div name="process"></div> Method: ProcessModbusIndication(aduBuffer)

* aduBuffer {Buffer} Modbus request frame.
* return {Buffer} Modbus response frame

This function receive the modbus reques, procesing and return the modbu response.

#### <div name="read"></div> Method: readData([register[, offset [, dataType]]])

* register {number | string}
* offset {number}
* datatype {string}

**register** defines the reference of modbus memory address. The default value is 'holding-register'. Can take the following values:

* 4X references: 'holding-register', 'holding', 4.
* 3X references: 'inputs-registers', 3.
* 1x reference:  'inputs' , 1
* 0x references: 'coils', 0.

**offset** defines the number of register. Default 0;

**datatype** define the format that the data is read. Defult value is 'uint'. Can take the following values.

* 'bool' for boolean.
* 'uint' 16 bits big endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readuint16be_offset_noassert
* 'uintLE' 16 bits litle endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readuint16le_offset_noassert
* 'uint32' 32 bits big endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readuint32be_offset_noassert
* 'uint32LE' 32 bits big endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readuint32le_offset_noassert
* 'int' 16 bits big endian integer. See https://nodejs.org/api/buffer.html#buffer_buf_readint16be_offset_noassert
* 'intLE' 16 bits litle endian unsigned integer. See
https://nodejs.org/api/buffer.html#buffer_buf_readint16le_offset_noassert
* 'int32' 32 bits big endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readint32be_offset_noassert
* 'int32LE' 32 bits litle endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readint32le_offset_noassert
* 'float' 32 bits big endian float. See https://nodejs.org/api/buffer.html#buffer_buf_readfloatbe_offset_noassert
* 'floatLE' 32 bits litle endian float. See
https://nodejs.org/api/buffer.html#buffer_buf_readfloatle_offset_noassert
* 'double' 64 bits big endian double. See https://nodejs.org/api/buffer.html#buffer_buf_readdoublebe_offset_noassert
* doubleLE: 64 bits litle endian double. See https://nodejs.org/api/buffer.html#buffer_buf_readdoublele_offset_noassert

This method is used for user app to read data from the server address space.

Example:

		//set true coils 0, 1, 3, 4;
		localServer.coils[0] = 0x1B;
		localServer.inputsRegister[0] = 0x2B;
		localServer.inputsRegister[1] = 0x05;
		//return true
		localServer.readData('coils', 3, 'bool');
		//return 1323
		localServer.readData(3, 0, 'int');

#### <div name="set"></div> Method: setData(value[ ,area[, offset[, dataType])

* value
* register {number | string}
* offset {number}
* datatype {string}

**value** value to be write.

**register** defines the reference of modbus memory address. The default value is 'holding-register'. Can take the following values:

* 4X references: 'holding-register', 'holding', 4.
* 3X references: 'inputs-registers', 3.
* 1x reference:  'inputs' , 1
* 0x references: 'coils', 0.

**offset** defines the number of register. Default 0;

**datatype** define the format that the data is read. Defult value is 'uint'. Can take the following values.

* 'bool' for boolean.
* 'uint' 16 bits big endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readuint16be_offset_noassert
* 'uintLE' 16 bits litle endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readuint16le_offset_noassert
* 'uint32' 32 bits big endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readuint32be_offset_noassert
* 'uint32LE' 32 bits big endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readuint32le_offset_noassert
* 'int' 16 bits big endian integer. See https://nodejs.org/api/buffer.html#buffer_buf_readint16be_offset_noassert
* 'intLE' 16 bits litle endian unsigned integer. See
https://nodejs.org/api/buffer.html#buffer_buf_readint16le_offset_noassert
* 'int32' 32 bits big endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readint32be_offset_noassert
* 'int32LE' 32 bits litle endian unsigned integer. See https://nodejs.org/api/buffer.html#buffer_buf_readint32le_offset_noassert
* 'float' 32 bits big endian float. See https://nodejs.org/api/buffer.html#buffer_buf_readfloatbe_offset_noassert
* 'floatLE' 32 bits litle endian float. See
https://nodejs.org/api/buffer.html#buffer_buf_readfloatle_offset_noassert
* 'double' 64 bits big endian double. See https://nodejs.org/api/buffer.html#buffer_buf_readdoublebe_offset_noassert
* doubleLE: 64 bits litle endian double. See https://nodejs.org/api/buffer.html#buffer_buf_readdoublele_offset_noassert

This method is used for user app to write data on the server address space.

Example:

		//set true coil  3. It's not necesary especify datatype
		localServer.setData(true, 'coils', 3);
		//Set holding register 22 to 3.14
		localServer.setData(3.14, 'holding', 22, 'float');

#### <div name="start"></div> Method: Start()

Start the modbus tcp server.

#### <div name="stop"></div> Method: Stop()

Stop the modbus tcp server. All client's socket will be destroy after calling this function.
