### Welcome to the nodbus-plus wiki!

#### Table of Contents
* [**Install**](#install)
* [**API**](#api)
  * [CreateSlave](#CSlave)
  * [CreateMaster](#CMaster)  
  * [ModbusTcpServer](https://github.com/hsocarras/nodbus/wiki/ModbusTcpServer_v0.7)
  * [ModbusSerialServer](https://github.com/hsocarras/nodbus/wiki/ModbusSerialServer)
  * [ModbusTcpClient](https://github.com/hsocarras/nodbus/wiki/ModbusTcpClient_v0.8)
  * [ModbusSerialClient](https://github.com/hsocarras/nodbus/wiki/ModbusSerialClient_v0.8)
  * [ModbusMaster](https://github.com/hsocarras/nodbus/wiki/ModbusMaster)
  * [ModbusSlave](https://github.com/hsocarras/nodbus/wiki/ModbusSlave)
* [**Tutorials**](#tutorials)

##### <div name="install"></div> Install:

    npm install nodbus-plus

##### <div name="api"></div> API:

###### <div name="CSlave"></div> Function:CreateSlave

This function return a instance for a modbus tcp server, or modbus slave (rtu|ascii) over tcp, modbus slave over serial line are not suported yet.

Parameters:
* port {number|string} Define the port that server will listen, defaul 502, use a number for set a tcp port, or a string for a serial port ('com1'). Serial line are not suported yet.
* modbusAddress {number|string}. Define the address off device acording with modbus specification. Default 'tcp'. A number between 1 or 247 make a serial slave over tcp if tcp network are selected on port parameter, to return a modbus tcp server use 'tcp' string instead.
* mode {string} Define the frame format for modbus message. Default 'auto'. For' rtu frame only set 'rtu', for ascii frame only set 'ascii'. In 'auto' option the slave will check all modbus indication and identifies the frame format dinamically and can work with the two format.  

Example.

    const nodbus = require('nodbus-plus');

    //Creating a Tcp Server
    var ModbusSlave1 = nodbus.CreateSlave(502); // return new ModbusTcpServer(502)
    //Creating a modbus slave serial over tcp
    var ModbusSlave2 = nodbus.CreateSlave(505, 1); // return new ModbusSTcpServer(502, 1)

###### <div name="CMaster"></div> Function:CreateMaster

This function return a instance for a modbus tcp client, or modbus master (rtu|ascii) over tcp, modbus master over serial line are not suported yet.

Parameters:
* port {string} Define the port that server will listen, defaul 'eth' for tcp port, or a serial port ('com1'). Serial line are not suported yet.
* mode {string} Define the frame format for modbus message. Default 'tcp' for modbus tcp frame,  'rtu' for rtu, or 'ascii' for ascii frame.   

Example.

    const nodbus = require('nodbus-plus');

    //Creating a Tcp client
    var ModbusClient1 = nodbus.CreateMaster(); // return new ModbusTcpClient()
    //Creating a modbus master serial over tcp
    var ModbusMaster2 = nodbus.CreateMaster('eth', 'rtu'); // return new ModbusSTcpClient('rtu');


##### <div name="tutorials"></div> Tutorials:
