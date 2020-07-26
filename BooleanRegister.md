### Class: BooleanRegister v0.10.0 Documentation

#### Table of Contents
* [**Usage**](#usage)
* [**Constructor**](#const)
* [**BooleanRegister.registerBuffer**](#buff)
* [**BooleanRegister.size**](#size)
* [**BooleanRegister.EncodeRegister**](#encode)
* [**BooleanRegister.DecodeRegister**](#decode)
* [**BooleanRegister.GetValue**](#get)
* [**BooleanRegister.ReSize**](#rezise)
* [**BooleanRegister.SetValue**](#set)

#### <div name="usage"></div> Usage

This is the base class for bool register on nodbus-plus library. It can be use for users that want to create their own implementation of modbus protocol and provide functions of low level api to work with binary registers.


To import this class on user application:

```javascript
const BooleanRegister = require('path_to_nodbus/src/protocol/boolean_register');
```

#### <div name="const"></div> Constructor:

BooleanRegister([size])

Create a BooleanRegister.

* {number} size: The binary data amount on the register. For example a size of 100 indicates that are 100 binary data available. Default value is 1024.

#### <div name="buff"></div> Atribute: registerBuffer

Type: {Buffer}

The register data.

#### <div name="size"></div> Atribute: size

Type: {number}

The numbers of registers available. Not the registerBuffer length.

#### <div name="encode"></div> Method: EncodeRegister([dataAddress][, number_of_points])

* dataAddress {number}
* number_of_points {number}
* Returns {Buffer}

**dataAddress** offset of the register starting at 0. Defult value is 0.

**number_of_points** number of registers to encode. Defaut value is 1.

This function get the values of the selected registers and make a buffer according to modbus especifications with this values.

#### <div name="decode"></div> Method: DecodeRegister(frame, number_of_points[, dataAddress])

* frame {Buffer}
* number_of_points {number}
* dataAddress {number}

**frame** Buffer with values to write on register send in modbus pdu.

**number_of_points** number of registers to write.

**dataAddress** offset of the register starting at 0. Defult value is 0.

This function get the binary values in a modbus pdu and write the values sended in the apropiate register.

#### <div name="get"></div> Method: GetValue(dataAddress[, dataType])

* dataAddress {number}
* dataType {string}
* Return {bool}

**dataAddress** offset of the register starting at 0. Defult value is 0.

**dataType**  The format of data, has no use in this class because always return a boolean. Default value is 'bool'

This function return the values of the selected register on dataAddress. It's use for the user application to direct access to register.

#### <div name="resize"></div> Method: ReSize(newSize)

* newSize {number}
* Return {number}

**newSize** New size of register.

This function expand the register capacity to the new value set in newSize. If newSize is less than current
size nothing happen. This operation don't change the data on register. Return the current size of register 
after the operation.

#### <div name="set"></div> Method: SetValue(value[, dataAddress][, datatype])

* value {number | bool}
* dataAddress {number}
* dataType {string}

**value** Value to set in the register. If value is a number greater than 0 then write true.

**dataAddress** offset of the register starting at 0. Defult value is 0.

**dataType**  The format of data, has no use in this class because always return a boolean. Default value is 'bool'

This function write the value in the selected register on dataAddress. It's use for the user application to direct access to register.



