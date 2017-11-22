

### Tutorials and Examples.

#### Table of Contents
* [**Modbus TCP Server**](#tcpServer)
* [**Modbus TCP Client**](#tcpClient)

##### <div name="tcpServer"></div> Runing a Modbus TCP Server

```javascript
var nodbus = require('nodbus-plus');

var modbusTCPServer = new nodbus.ModbusTcpServer(502);


modbusTCPServer.on('listening', function(port){
    console.log('Server listening on: ' + port);
});

modbusTCPServer.on('connection', function(socket){
    console.log('New connection form: ' + socket.remoteAddress);
});

modbusTCPServer.on('error', function(err){
    console.log(err)
});

modbusTCPServer.on('closed', function(){
    console.log('server closed');
});

modbusTCPServer.on('client-disconnect', function(socket){
    console.log('Client ' + socket.remoteAddress + ' disconnected');
});

modbusTCPServer.on('indication', function(adubuffer){
    console.log('Indication Recieved');
    console.log(adubuffer);
});

modbusTCPServer.on('response', function(resp){
    console.log('Response:');
    console.log(resp);
});

modbusTCPServer.SetData(1, 'inputs', 2);
modbusTCPServer.SetData(1, 'inputs', 3);
modbusTCPServer.SetData(1, 'inputs', 7);
modbusTCPServer.SetData(1, 'inputs', 11);


modbusTCPServer.SetData(1, 'coils', 1);
modbusTCPServer.SetData(1, 'coils', 6);
modbusTCPServer.SetData(1, 'coils', 9);
modbusTCPServer.SetData(1, 'coils', 15);

modbusTCPServer.SetData(59, 'holding', 0, 'uint');
modbusTCPServer.SetData(-358, 'holding', 2, 'int');
modbusTCPServer.SetData(3.14, 'holding', 3, 'float');
modbusTCPServer.SetData(3598.59, 'holding', 9, 'double');

modbusTCPServer.SetData(-27, 'inputs-registers', 1, 'int');
modbusTCPServer.SetData(-34752648, 'inputs-registers', 2, 'int32');
modbusTCPServer.SetData(123456789, 'inputs-registers', 5, 'uint32');

modbusTCPServer.Start();
```
##### <div name="tcpClient"></div> Runing a Modbus TCP Client

```javascript
var nodbus = require('../nodbus-git/nodbus');

var modbusTCPClient = new nodbus.ModbusTcpClient();

var value;

class ModbusQuery {
  constructor(){
    //start register o input to be read
    this.startItem = '40000';

    //modbus function
    this.ModbusFunction = -1;

    //Items qantity to be read
    this.numberItems = 1;

    //valores
    this.itemsValues = null;
  }
}

modbusTCPClient.slaveDevice = {port:502, ip:'127.0.0.1', remoteAddress:'10', timeout:50};


//Configurando todos los listeners

modbusTCPClient.on('data', function(data){
    console.log(data)
})

modbusTCPClient.on('timeout', function(){
    console.log('timeout');
});

modbusTCPClient.on('error', function(err){
    console.log('error')
    console.log(err)
});

modbusTCPClient.on('modbus_exception', function(modbusError){
    console.log(modbusError);
});

modbusTCPClient.on('connect', function(sock){
    console.log(sock.remoteAddress);
});

modbusTCPClient.on('indication', function(data){
	console.log(data)
});

modbusTCPClient.on('disconnect', function(err){
  console.log('client disconnected');
  console.log(err)
});

modbusTCPClient.on('raw_data', function(data){
	console.log(data);
})

function Test(){
  console.log('starting test')


  setTimeout(function(){    
    modbusTCPClient.ReadCoilStatus(1, 8);    
  }, 100);


  setTimeout(function(){  
    modbusTCPClient.ReadInputStatus(3, 6);
  }, 150);

  setTimeout(function(){  
    modbusTCPClient.ReadHoldingRegisters(0, 4);
  }, 200);


  setTimeout(function(){  
    modbusTCPClient.ReadInputRegisters(1, 5);    
  }, 250);


  setTimeout(function(){
    modbusTCPClient.ForceSingleCoil(true, 5);
  }, 300)


  setTimeout(function(){  
    modbusTCPClient.PresetSingleRegister(12536, 14);
  }, 350)

  setTimeout(function(){  
    values = [1, 0, 1, 1, 0, 0, 1, 0, 1, 0];
    modbusTCPClient.ForceMultipleCoils(values, 3);
  }, 400)

  setTimeout(function(){  
    values = [3.14, -54, 0, 7852689];
    modbusTCPClient.PresetMultipleRegisters(values , 16);
  }, 450)

}

modbusTCPClient.once('ready', Test);

modbusTCPClient.Start();
```
