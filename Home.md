### Welcome to the nodbus-plus wiki!

#### Table of Contents
* [**Install**](#install)
* [**API**](#api)
  * [CreateSlave](#CSlave)
  * [CreateMaster](#CMaster)  
  * [ModbusTcpServer](https://github.com/hsocarras/nodbus/wiki/ModbusTcpServer_v0.10)
  * [ModbusSerialServer](https://github.com/hsocarras/nodbus/wiki/ModbusSerialServer_v0.10)
  * [ModbusTcpClient](https://github.com/hsocarras/nodbus/wiki/ModbusTcpClient_v0.10)
  * [ModbusSerialClient](https://github.com/hsocarras/nodbus/wiki/ModbusSerialClient_v0.10)
  * [ModbusMaster](https://github.com/hsocarras/nodbus/wiki/ModbusMaster_v0.10)
  * [ModbusSlave](https://github.com/hsocarras/nodbus/wiki/ModbusSlave_v0.10)
* [**Tutorials**](#tutorials)

##### <div name="install"></div> Install:

    npm install nodbus-plus

##### <div name="api"></div> API:

###### <div name="CSlave"></div> Function:CreateSlave([port],[ tp],[ modbusAddress],[ mode])

This function return a instance for a modbus tcp server, or modbus slave (rtu|ascii) over tcp, modbus slave over serial line are not suported yet.

Parameters:
* **port** {number|string} Define the port that server will listen, defaul 502, use a number for set a tcp port, or a string for a serial port ('com1'). Serial line are not suported yet.
* **tp** Transport layer, can take 2 values 'tcp' (default) or 'udp'.
* **modbusAddress** {number}. Define the address off device acording with modbus specification. A number between 1 or 247. Default 1
* **mode** {string} Define the frame format for modbus message. Can take the folowing values 'rtu', 'asccii', 'auto' or 'tcp'.  Default 'tcp'. If one of the serial format is especified then the createSlave function return a Serial slave.
* **Return** A modbus slave instance

Example.
```javascript
const nodbus = require('nodbus-plus');

//Creating a Tcp Server
var ModbusSlave1 = nodbus.CreateSlave(502); // return new ModbusTcpServer(502)
//Creating a modbus slave serial over tcp
var ModbusSlave2 = nodbus.CreateSlave(505, 'tcp', 2); // Serial server with address 2
```
###### <div name="CMaster"></div> Function:CreateMaster([tp], [mode])

This function return a instance for a modbus tcp client, or modbus master (rtu|ascii) over tcp, modbus master over serial line are not suported yet.

Parameters:
* **tp** Transport layer, can take 2 values 'tcp' (default) or 'udp'.
* **mode** {string} Define the frame format for modbus message. Default 'tcp' for modbus tcp frame, or 'serial' for a modbus serial master.  

Example.
```javascript
const nodbus = require('nodbus-plus');

//Creating a Tcp client
var ModbusClient1 = nodbus.CreateMaster(); // return new ModbusTcpClient()
//Creating a modbus master serial over tcp
var ModbusMaster2 = nodbus.CreateMaster('tcp', 'serial'); // return new ModbusSerialClient('tcp');
```

##### <div name="tutorials"></div> Tutorials:
