**JSON-TS** is a protocol for communication between server and agent. It uses JSON for message representation, and runs over raw TCP (no HTTP is needed).

### Message format

Each message is obviously represented in JSON format, and has one mandatory field: _id_. For commands it is sequence number of invoked command.  

There are three types of messages:
* Commands:  
``` 
{   
   "id": ...  
   "cmd": name of the command  
   "msg": { "arg1": { value of arg1 },  
            "arg2": { value of arg2 } ... }  
  } 
```
* Responses:   
``` 
{   
   "id": ...   
   "response": { "arg1": { value of arg1 },   
                "arg2": { value of arg2 } ... }   
} 
```
* Errors:  
```
{ 
   "id": ...
   "error": "Error message"
   "code": ERROR_CODE (integer)
} 
```

Error codes:
<table>
<tr>
	<th>code</th>
	<th>agent_errcode</th>
	<th>TSClient exception</th>
	<th>comment</th>
</tr>
<tr>
	<td>100</td>
	<td>AE_COMMAND_NOT_FOUND</td>
	<td>TSClientCommandNotFound</td>
	<td>Name of command in "cmd" is invalid</td>
</tr>
<tr>
	<td>101</td>
	<td>AE_MESSAGE_FORMAT</td>
	<td>TSClientMessageFormatError</td>
	<td>Invalid format of "msg" field</td>
</tr>
<tr>
	<td>102</td>
	<td>AE_INVALID_DATA</td>
	<td>TSClientInvalidData</td>
	<td>Invalid data provided in message (internal checks)</td>
</tr>
<tr>
	<td>103</td>
	<td>AE_INVALID_STATE</td>
	<td>TSClientInvalidState</td>
	<td>Invalid state of object that used in agent operation</td>
</tr>
<tr>
	<td>200</td>
	<td>AE_INTERNAL_ERROR</td>
	<td>TSClientError</td>
	<td>Internal error occured while processing message </td>
</tr>
</table>

**All messages are null-terminated!**

### Structure of clients

Because of nature of multi-agent environment of vPerfGenerator, traditional RPC protocols are not fit, because they can send requests only in one direction. In JSON-TS, every node may send requests and respond to them, but there is small difference in server and agent behaviour: server listens on socket and accepts connection from everybody, while agent only connects to one dedicated server.

Here is dataflow diagram for JSON-TS client/server/agent:
![JSON-TS](http://funkyimg.com/u2/2711/662/475282vpg-json-ts.png)

Command invocation is synchronious, so it will block invoking thread until response or error message arrive, while incoming commands, response and error to invoked commands are processed in separate threads - receiver (that reads it from socket) and processor (that notifies invoking thread or executes incoming command). Also, processor on server will spawn separate actor for each processing message to avoid deadlock between agent and server.

### Loader protocol 

