# What it is

**iq-node** is an _node.js_ module that implements messaging protocol of _Axxonsoft Intellect_. And allows bi-directional communication between _Intellect_ server and _node.js_ application. For example, you can connect to integration interface (port 21030) of a server (one or more). Module doesn't have any dependencies apart from _node.js_ itself and can be used on any platform supported by _node.js_.
```
+-----------+    IIDK    +---------+
| Intellect | <--------> | node.js |
+-----------+            +---------+
                              ^
+-----------+    IIDK         |
| Intellect | <---------------'
+-----------+
```
## Installation
```
npm install --save insonifi/iq-node
```

## Example
Connecting to server
```javascript
var iq = require('iq-node');
iq.connect({ip: '192.168.123.45', iidk: '1', host: 'SERVER'});
```
* _ip_ -- ip address of server.
* _iidk_ -- IIDK object ID in the system, which we connect.

`iq.connect()` returns a promise, so you can handle connection asynchronously:
```javascript
iq.connect({ip: '192.168.123.45', iidk: '1', host: 'SERVER'})
.then(success, fail);
```
* _success_ -- function that handles successful connection.
* _fail_ -- same for failure.

# API
All messages are parsed to JSON and processed as such.
### Message
_message_ -- is JSON representation of an event:
```javascript
{  
type: 'OBJ_TYPE'  
id: 'OBJ_ID'  
action: 'ACTION'  
params: {param1: 'value1', param2: 'value2'...}
}
```
### Methods
module exports several functions:
#### listen(_port_)
starts listening on _port_
#### connect(_options_)
connects to server defined by _options_:  
{  
_ip_: address (default: `127.0.0.1`)  
_port_: one of {'iidk', 'slave', 'video', 'pos'} (default: `'iidk'`)  
_host_: hostname (default: hostname of current machine)  
_iidk_: IIDK object Id (no default)  
}

#### on(_message_, _callback_)
Subscribes to message (parameters are **not** processed), and calls _callback_ function when _message_ is received.
- _callback_'s **this** context refers to message that triggered the called the function.
- Any field in the message can be ommited for wider coverage. For example `{}` will process all messages.
```javascript
iq.on({}, callback); //subscribed to ANY message received
iq.on({type: 'MACRO'}, callback); //subscribed to ANY message from object type MACRO
iq.on({type: 'MACRO', id: '1', action: 'RUN'}, callback); //subscribed to MACRO 1 RUN message
```

#### sendEvent(_message_)
Sends message as _Event_.
```javascript
iq.sendEvent(msg);
```
#### sendReact(_message_)
Sends message as _Reaction_ (*doesn't* work over IIDK).
```javascript
iq.sendReact(msg);
```
#### sendCoreReact(_message_)
Converts message to event that generates reaction on server, and sends it.
```javascript
iq.sendCoreReact(msg);
```