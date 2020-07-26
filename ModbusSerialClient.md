### Class: ModbusTcpClient v0.6.2 Documentation

#### Table of Contents
* [**Constructor**](#const)
* [**Event:'connect'**](#connect)
* [**Event:'data'**](#data)
* [**Event:'disconnect'**](#disconn)
* [**Event:'error'**](#error)
* [**Event:'idle'**](#idle)
* [**Event:'indication'**](#ind)
* [**Event:'modbus_exeption'**](#mod-ex)
* [**Event: 'raw_data'**](#raw)
* [**Event: 'ready'**](#ready)
* [**Event: 'timeout'**](#timeout)
* [**ModbusTcpClient.isConnected**](#status)
* [**ModbusTcpClient.isIdle**](#idle_status)
* [**ModbusTcpClient.mode**](#mode)
* [**ModbusTcpClient.slaveDevice**](#slave)
* [**ModbusTcpClient.ReadCoilStatus**](#rcoils)
* [**ModbusTcpClient.ReadInputStatus**](#rinp)
* [**ModbusTcpClient.ReadHoldingRegisters**](#rholr)
* [**ModbusTcpClient.ReadInputRegisters**](#rinpr)
* [**ModbusTcpClient.ForceSingleCoil**](#forces)
* [**ModbusTcpClient.PresetSingleRegister**](#presets)
* [**ModbusTcpClient.ForceMultipleCoils**](#forcem)
* [**ModbusTcpClient.PresetMultipleRegisters**](#presetm)
* [**ModbusTcpClient.Poll**](#poll)
* [**ModbusTcpClient.Start**](#start)
* [**ModbusTcpServer.Stop**](#stop)


##### <div name="const"></div> Constructor:

ModbusTcpClient(mode)

  * mode: String indicating the frame format of master. Default 'rtu' for rtu frame or 'ascii' for ascii frame.

Create a modbus serial master over tcp network.


Example:

	const nodbus = require('nodbus-plus');
	var client = new nodbus.ModbusSTcpClient('rtu');

 One client instance can connect to only one slave. You can create several instance for each modbus slave on the net.

nodbus.ModbusTcpClient is an EventEmitter with the following events:

##### <div name="connect"></div> Event: 'connect'
{net.socket} The connection object.

Emitted when a socket connection is successfully established.

See: https://nodejs.org/api/net.html#net_event_connect

##### <div name="data"></div> Event: 'data'

{map} map whit pair register:value pairs.

Emitted when a valid response is received from slave. The argument data is a map object whit pairs register:value.

Example:

    client.on('data', function(data){
        data.forEach(function(value, key){
             console.log(`register:${key} = ${value}`);
          })
      })
      client.ReadHoldingRegisters(1, 2);
      //Returns
      // register:4x1 = 10
      // register:4x2 = 2

##### <div name="disconn"></div> Event:'disconnect'

{boolean} had_error

Emitted once the socket is fully closed. The argument had_error is a boolean which says if the socket was closed due to a transmission error.

See: https://nodejs.org/api/net.html#net_event_close_1

##### <div name="error"></div> Event:'error'

{object} error

Emitted when an error occurs.

##### <div name="idle"></div> Event:'idle'

Emitted when a response is received from slave or timeout event is fired. Indicate that the client is free to send other indication.

##### <div name="ind"></div> Event:'idle'

Emitted when a response is received from slave. Indicate that the client is free to send other indication.

##### <div name="ind"></div> Event:'indication'

{Buffer} indication

Emitted when a indication buffer is writen on socket.

##### <div name="mod-ex"></div> Event:'modbus_exeption'

{string} description

Emitted when a modbus exeption is received from server.

#### <div name="raw"></div> Event: 'raw'

{Buffer} response

Emitted when a data is received from server. The argument response is the buffer received.

#### <div name="ready"></div> Event: 'ready'

Similar to 'connect' but with no arguments.

#### <div name="timeout"></div> Event: 'timeout'

Emitted when a interval of time passed without a server's response for a modbus's indication.

#### <div name="status"></div> Atribute: isConnected

Type: {bool}

A Boolean indicating whether or not the client is connected to a server.

#### <div name="idle_status"></div> Atribute: isIdle

Type: {bool}

A Boolean indicating whether or not the client is free to send a request to server.

#### <div name="mode"></div> Atribute: mode

Type: {String}

A String indicating the frame format of master indication. Can take two values 'rtu' for rtu frame or 'ascii' for ascii frame.

#### <div name="slave"></div> Atribute: slaveDevice

Type: {object}

Describe the modbus slave that client will poll.
* slaveDevice.ip: ip address of slave.
* slaveDevice.port: port to connect.
* slaveDevice.remoteAddress: modbus address (1 to 247)
* slaveDevice.timeout: timeout miliseconds with no response from server.

#### <div name="rcoils"></div> Method: ReadCoilStatus([address [, startCoil [, coilQuantity]]])

* address: Modbus address. Default 1.
* startCoil: number with the first coil to read. Start at 0.
* coilQuantity: number of coils to read. Default value is 1.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read coils from the slave.

#### <div name="rinp"></div> Method: ReadInputStatus([address [, startInput [, inputQuantity]]])

* address: Modbus address. Default 1.
* startInput: number with the first input to read. Start at 0.
* inputQuantity: number of inputs to read. Default value is 1.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read inputs from the slave.

#### <div name="rholr"></div> Method: ReadHoldingRegisters([address [, startRegister[, RegisterQuantity]]])

* address: Modbus address. Default 1.
* startRegister: number with the first register to read. Start at 0.
* RegisterQuantity: number of holdings registers to read. Default value is 1.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read holding registers from the slave.

#### <div name="rinpr"></div> Method: ReadInputRegisters([address [,startRegister[, RegisterQuantity]]])

* address: Modbus address. Default 1.
* startRegister: number with the first register to read. Start at 0.
* RegisterQuantity: number of holdings registers to read. Default value is 1.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read inputs registers from the slave.

#### <div name="forces"></div> Method: ForceSingleCoil(value [,address [, startCoil]])

* value: boolean with the value to force.
* address: Modbus address. Default 1.
* startCoil: number with the coil to force. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to force single coil on the slave.

#### <div name="presets"></div> Method: PresetSingleRegister(value [,address [, startRegister]])

* value: number with the value to force. the values should be in range of  -32767 to 65535.
* address: Modbus address. Default 1.
* startRegister: number with the register to force. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to force single coil on the slave.

#### <div name="forcem"></div> Method: ForceMultipleCoils(forceData [,address [, startCoil]])

* forceData: array of boleans with the values to force with.
* address: Modbus address. Default 1.
* startRegister: number with the register to force. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to force multiples coils on the slave.

Example:

    //forcing coils 3 to 10 to 1 0 0 0 1 1 1 0
    client.ForceMultipleCoils([1 0 0 0 1 1 1 0], 3);

#### <div name="presetm"></div> Method: PresetMultipleRegisters(forceData [,address [, startCoil]])

* forceData: array of number with the values to force with.
* address: Modbus address. Default 1.
* startRegister: number with the register to force. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to force multiples registers on the slave.

Example:

    //forcing 3 to 3.14, 5 = -254, 6 to 70589
    client.ForceMultipleRegisters([3.14 -254 70589], 3);

#### <div name="poll"></div> Method: Poll([address [,register [, startItem [,numberItems [,itemsValues]]]]])

* address: Modbus address. Default 1.
* register {string|number}
* startItem {number}
* numberItems {number}
* itemsValues {number[ ]|number}

**register** defines the reference of modbus memory address. The default value is 'holding-register'. Can take the following values:

* 4X references: 'holding-register', 'holding', 4.
* 3X references: 'inputs-registers', 3.
* 1x reference:  'inputs' , 1
* 0x references: 'coils', 0.

**startItem** First register to read or write. Default 0
**numberItem** number of register to read or write. Default 1
**itemsValues** data to write, see the forceData or value description above. Default = null. If itemsValues is null then a read indication will be created.

This method create a modbus indication from basic data.

Example:

    //forcing 3 to 3.14, 5 = -254, 6 to 70589
    client.Poll('holding-register', 3, 5, [3.14 -254 70589]);
    //Read input register 10 to 14
    client.Poll('inputs-register', 10, 5);

#### <div name="start"></div> Method: Start()

Connect the modbus tcp client to slave.

#### <div name="stop"></div> Method: Stop()

Disconnect the modbus tcp client. Send the fin packet to slave.
