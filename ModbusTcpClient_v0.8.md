### Class: ModbusTcpClient v0.8 Documentation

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
* [**ModbusTcpClient.slaveList**](#sl)
* [**ModbusTcpClient.AddSlave**](#addSlave)
* [**ModbusTcpClient.ForceMultipleCoils**](#forcem)
* [**ModbusTcpClient.ForceSingleCoil**](#forces)
* [**ModbusTcpClient.MaskHoldingRegister**](#mask)
* [**ModbusTcpClient.PresetMultipleRegisters**](#presetm)
* [**ModbusTcpClient.PresetSingleRegister**](#presets)
* [**ModbusTcpClient.ReadCoilStatus**](#rcoils)
* [**ModbusTcpClient.ReadHoldingRegisters**](#rholr)
* [**ModbusTcpClient.ReadInputRegisters**](#rinpr)
* [**ModbusTcpClient.ReadInputStatus**](#rinp)
* [**ModbusTcpClient.RemoveSlave**](#remove)
* [**ModbusTcpClient.Start**](#start)
* [**ModbusTcpServer.Stop**](#stop)


##### <div name="const"></div> Constructor:

ModbusTcpClient()

Create a modbus tcp client.

Example:

	const nodbus = require('nodbus-plus');
	var client = new nodbus.ModbusTcpClient();

 One client instance can connect to multiple slaves.

nodbus.ModbusTcpClient is an EventEmitter with the following events:

##### <div name="connect"></div> Event: 'connect'
{string} id: The id of slave who is succesfuly connected.

Emitted when a socket connection is successfully established.

See: https://nodejs.org/api/net.html#net_event_connect

##### <div name="data"></div> Event: 'data'

{string} id: The id of slave.

{map} data: map whit register:value pairs.

Emitted when a valid response is received from slave. The argument data is a map object whit pairs register:value.

Example:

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

##### <div name="disconn"></div> Event:'disconnect'

{string} id: The id of slave.

{boolean} had_error

Emitted once the socket is fully closed. The argument had_error is a boolean which says if the socket was closed due to a transmission error.

See: https://nodejs.org/api/net.html#net_event_close_1

##### <div name="error"></div> Event:'error'

{string} id: The id of slave.
{object} error

Emitted when an error occurs.

##### <div name="idle"></div> Event:'idle'

{string} id: The id of slave.

Emitted when a response is received from slave or timeout event is fired. Indicate that the client is free to send other indication.

##### <div name="ind"></div> Event:'indication'

{string} id: The id of slave.

{Buffer} indication

Emitted when a indication buffer is writen on socket.

##### <div name="mod-ex"></div> Event:'modbus_exeption'

{string} id: The id of slave.
{string} description

Emitted when a modbus exeption is received from server.

#### <div name="raw"></div> Event: 'raw_data'

{string} id: The id of slave.

{Buffer} response

Emitted when a data is received from server. The argument response is the buffer received.

#### <div name="ready"></div> Event: 'ready'

{string} id: The id of slave.
Similar to 'connect' but with arguments id only.

#### <div name="timeout"></div> Event: 'timeout'

{string} id: The id of slave.
Emitted when a interval of time passed without a server's response for a modbus's indication.

Note: The timeout event is emitted affter the maxRetries number is reached.


#### <div name="sl"></div> Atribute: slaveList

Type: {object} Map object with id:slaveObject as key:value pairs.

To add or remove slave to slave list use the functions AddSlave or RemoveSlave. For mor details about slave object see AddSlave function.

The object slave has the following properties:

        {
            id {string}

            modbusAddress {number}: 1 ... 247

            timeout {number}: default 1000 // timeout in ms

            serialMode {string}: ascii or rtu. default rtu  //necesary if slave is modbus serial

            ipAddress {string}: slave's ip address // necesary is slave is modbus tcp or serial over tcp.

            port {number} : slaves's tcp port. Default 502 // idem to ip address property    

            maxRetries {number} : max retries attemps after a timeout. Default 1.

            isReady {boolean}
        }

#### <div name="addSlave"></div> Method: AddSlave(id, slave)

* id {String}: id of slave.
* slave {Object}: Object slave whit the following properties:

        {
            modbusAddress {number}: 1 ... 247

            timeout {number}: default 1000 // timeout in ms

            serialMode {string}: ascii or rtu. default rtu  //necesary if slave is modbus serial

            ipAddress {string}: slave's ip address // necesary is slave is modbus tcp or serial over tcp.

            port {number} : slaves's tcp port. Default 502 // idem to ip address property    

            maxRetries {number} : max retries attemps after a timeout. Default 1.
        }

This method create a new slave device into the master stack.

Example:

    //add a tcp slave with timeout  50 ms     
    client.AddSlave('plc1', {modbusAddress:1, timeout:50, ipAddress:'192.168.1.25', maxRetries:2})

#### <div name="forcem"></div> Method: ForceMultipleCoils(id, forceData [, startCoil])

* id: slave's id.
* forceData: array of boleans with the values to force with.
* startRegister: number with the register to force. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to force multiples coils on the slave.

Example:

    //forcing coils 3 to 10 to 1 0 0 0 1 1 1 0
    client.ForceMultipleCoils('plc1', [1 0 0 0 1 1 1 0], 2);

#### <div name="forces"></div> Method: ForceSingleCoil(id, value [, startCoil])

* id: slave's id.
* value: boolean with the value to force.
* startCoil: number with the coil to force. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to mask register on the slave.

#### <div name="mask"></div> Method: MaskHoldingRegister(id, value [, startRegister])

* id: slave's id.
* value: array with values to mask in littel endian, 0 to mask 0, 1 to mask 1 and -1 to keep the original value.
* startRegister: number with the register to mask. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read coils from the slave, function 22 of modbus protocol.

Example:

        //mask register 3 with original value of  0x9E36 [0 1 1 0   1 1 0 0    0 1 1 1   1 0 0 1]
        //desired values are [1 0 0 1  -1 0 1 -1  -1 -1 0 0  1 1 -1 0]
        let values = [1, 0, 0, 1, -1, 0, 1, -1, -1, -1, 0, 0, 1, 1, -1, 0];
        client.MaskHoldingRegister('plc1', value, 3);

        //result 0x3259 [1 0 0 1   1 0 1 0    0 1 0 0   1 1 0 0]

#### <div name="presetm"></div> Method: PresetMultipleRegisters(id, forceData [, startCoil])

* id: slave's id.
* forceData: array of number with the values to force with.
* startRegister: number with the register to force. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to force multiples registers on the slave.

Example:

    //forcing 3 to 3.14, 5 = -254, 6 to 70589
    client.ForceMultipleRegisters('plc1', [3.14 -254 70589], 3);

#### <div name="presets"></div> Method: PresetSingleRegister(id, value [, startRegister])

* id: slave's id.
* value: number with the value to force. the values should be in range of  -32767 to 65535.
* startRegister: number with the register to force. Default 0.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to force single coil on the slave.

#### <div name="rcoils"></div> Method: ReadCoilStatus(id [, startCoil [, coilQuantity]])

* id: slave's id.
* startCoil: number with the first coil to read. Start at 0.
* coilQuantity: number of coils to read. Default value is 1.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read coils from the slave.

#### <div name="rholr"></div> Method: ReadHoldingRegisters(id [, startRegister[, RegisterQuantity]])

* id: slave's id.
* startRegister: number with the first register to read. Start at 0.
* RegisterQuantity: number of holdings registers to read. Default value is 1.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read holding registers from the slave.

#### <div name="rinpr"></div> Method: ReadInputRegisters(id [,startRegister[, RegisterQuantity]])

* id: slave's id.
* startRegister: number with the first register to read. Start at 0.
* RegisterQuantity: number of holdings registers to read. Default value is 1.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read inputs registers from the slave.

#### <div name="rinp"></div> Method: ReadInputStatus(id [, startInput [, inputQuantity]])

* id: slave's id.
* startInput: number with the first input to read. Start at 0.
* inputQuantity: number of inputs to read. Default value is 1.
* return: bool. True if succes, false if conection problem, or not idle.

This method send the modbus indication to read inputs from the slave.

<!---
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
-->

#### <div name="remove"></div> Method: RemoveSlave(id)

* id {String}: id of slave.

This method delete the slave object from slave list.

#### <div name="start"></div> Method: Start(id)

* id: slave's id.
* return {object} Promise. The Start method return a promise resolved when the client succesfuly connect to a slave device, or if id is undefined the promise resolve when all client are succesfully connected.

Connect the modbus tcp client to slave. If id is undefined the Start method will try to connect with every slaves in slave list.

#### <div name="stop"></div> Method: Stop(id)

* id: slave's id.
* return {object} Promise. The Stop method return a promise resolved when the client succesfuly close the slave device, or if id is undefined the promise resolve when all client are closed.
