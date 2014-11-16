# Overview
Flint Service includes Discovery Service, Rest Service and WebSocket Service. DIAL protocol is implemented in Flint to provide the 2nd screen application also called sender application to discover and launch the 1st screen application also called receiver application. The sender application is playing the role of DIAL client, and the Discovery Service and Rest Service are playing the role of DIAL server.

## Flint Discovery Service
Flint Discovery Service supports SSDP protocol which is defined in DIAL protocol, and also implements mDNS discovery protocol.
* SSDP: Details for SSDP please refer to Reference [1] Section 5.
* mDNS: mDNS will respond to the request with search name as `openflint` and return the URL address and port of DIAL Server. Details for mDNS please refer to Reference [2].

# Flint Rest Service
Flint Rest Service provide interfaces for a sender application to query, launch and stop a receiver application, which is defined in DIAL protocol spec, and Flint Rest Service provides more and flexible extension interfaces atop the standard DIAL protocol for sender application and receiver application.

## API
* `/apps/<appid>`: Standard DIAL HTTP interface; requested by the sender application
* `/apps/<appid>/dial_data`: Standard DIAL HTTP Interface for receiver application to send additional data to DIAL server; requested by receiver application
* `/apps/~<appid>`: Extension HTTP interface; requested by the sender application
* `/system/control`: Extension HTTP interface for system control, currently only support volume control; requested the sender application
* `/receiver/~<appid>`: Extension WebSocket interface for receiver application to establish Message Channel to sender application ; requested by receiver application

> Flint Rest Service will check `appid` from URL and apply different treatment:
- `~<appid>`: Follow the extension of DIAL protocol in Flint Rest Service, all **extension** related descriptions in following paragraphs are only target to `~<appid>` applications.
- `<appid>`: Follow the standard DIAL protocol and register application configuration information to Flint Rest Service.

## Get Receiver Application Status
* HTTP `GET` Request
    * Sender application sends `GET` request to `/apps/<appid>` or `/apps/~<appid>`
    * Details for this part please refer to References [1] Section 6.1
* HTTP Response
    * Rest Service sends response to sender application for the status of receiver application
    * Details for this part please refer to References [1] Section 6.1
* Extension
    * Currently Flint Reset service not support receiver application in `installable` status
    * Flint adds a `starting` status. If HTTP status code return is 200, it means that the receiver application is in `starting` phase, then sender application should repeat a query cycle (cycle time is 10 seconds) and wait for the receiver application to launch. Sender application should judge that receiver application launch failed if the status has not been changed to `running` status after several cycles.
    * If sender application wants to keep the connection with Rest Service after application launched, sender application needs to send `ping`/`pong` message. Because Flint Rest Service is based on HTTP stateless connection, sender application needs to send `GET` request to Flint service regularly (1-5 seconds) and fill Authorization field in HTTP request header, the value should be acquired from the Rest Service response to the HTTP 'POST' request of launching receiver application described in next section.

## Launching Receiver Application
* HTTP `POST` request
    * Sender application sends `POST` request to Rest Service to launch receiver application
    * Details for this part please refer to References [1] Section 6.2
* HTTP response
    * Details for this part please refer to References [1] Section 6.2
* Extension
    * POST request will send 3 different commands: launch, relaunch and join.
        * `launch`: If the receiver application status is `stopped`, the receiver application can be launched with this command, and the `POST` message body should contain the information about the receiver application to be launched
        * `relaunch`: If the receiver application status is `running` or `starting`, the receiver application can be stopped and then relaunched with this command, and message body should contain the information of the receiver application to be launched. The result of application relaunch depends on whether the implementation and configuration of each application support to relaunch. 
        * `join`: If the receiver application status is `running` or `starting`, the sender application will send `join` command to add itself to the session management of Rest Service, and will affect the running or starting receiver application.
        * Response will return some information related to session management.
	token: Fling server creates a session for the DIAL client who send request, and other request sent by this DIAL client need contain the token. In order to guarantee the token is always valid, DIAL client need send GET request with the token to Fling Server regularly.
	interval:  It defines the interval between the GET request sent from DIAL client, unit is millisecond.
	Please refer to [Annex B] for message format definition.

Stop Application

	request
Please refer to References [1](Section 6.4)
	response
Please refer to References [1](Section 6.4)
	extension

Fling Rest Service provides 2 interfaces to handle DELTE message:
	/apps/~<appId>: http request header need contain token and request to disconnect the session with Fling Server. Since that, Fling server will not manage the session related to this token.
	/apps/~<appId>/<instance>: http request header need contain token and request to stop this application. If the session related to this token is valid, the application can be stopped.
	Message format can refer to [Annex C]

System Control Interface

Fling Rest Service provides this interface to support DIAL client can control the system integrated with Fling Rest Service, currently only supports volume adjustment. Message format can refer to [Annex D]

Handle POST request from First-Screen application

Please refer to Reference [1](Section 6.3.1)

Communication with First-Screen application

This interface is the extension of DIAL protocol.

Fling Server communicates with First-Screen application via websocket. Fling Server will create a websocket server, First-Screen application will connect this websocket server as a client.

Please refer to [Annex E] for the specified message format.

	register
After First-Screen application connects to the websocket server, it need send register message to Fling Server to indicate the First-Screen application startup successfully.
	registerok
After Fling Server gets register message, it will return registerok to tell First-Screen application that register is successful and return some information of Fling Server to the First-Screen application.
	startHearbeat
After register process is completed, Fling server will notice First-Screen application to start heart beat. Then Fling server will send ping message to First-Screen application regularly and First-Screen application need respond pong message. If First-Screen application need monitor the heart beat status initiatively, it can send ping message to Fling Server and Fling Server will respond pong message accordingly.
	senderconnected
After one DIAL client creates a session via POST request, Fling Server will send a senderconnected message to First-Screen application and transfer the DIAL client’s token together. First-Screen application can manage the DIAL client through this message.
	senderdisconnected
After one DIAL client’s session is broken, Fling server will send a senderdisconnected message to First-Screen application and transfer the DIAL client’s token together. First-Screen application can manage the DIAL client through this message.
	additionaldata
First-Screen application can send data to all DIAL clients in connecting status via Fling Server and these data will be stored at Fling Server. Fling Server will forward all these data when DIAL client send GET request to it.
	unregister
When First-screen application can send unregister message to disconnect the websocket connection.

Build-in Communication basic module

Fling Server provides several general internal communication facilities to application, such as: websocket and socket.io. Application developers can use these communication facilities conveniently to transfer data between the First-Screen application and sender application.

WebSocket Server
	The First-Screen Application can create one or more communication channels via WebSocket Server with Sender application.
	After all these communication channels are created by the First-Screen Application successfully, these information will be sent to Fling Server via additionaldata and Fling server then forwards to sender application. After sender application receives the channel address and add it’s token, it could communicate with the First-Screen Application.
	Multiple sender applications can connect to one communication channel in the same time.
	Please refer to [AnnexF] for Websocket Server API. 

Socket.io Server

Peerjs Server

# Reference
1. DIAL: (http://www.dial-multiscreen.org/dial-protocol-specification/DIAL-2ndScreenProtocol-1.7.pdf)  
1. MDNS: (http://www.multicastdns.org)  
1. DIAL Registry: (http://www.dial-multiscreen.org/dial-registry/namespace-database)

Annex
A. appid
•	~<appid>：Developer need add ~ as prefix for his app if he need the support from fling service. Please avoid the use of appId possibly repeat probability is high, if there is no special requirements, we can also use the UUID to generate a unique appid. 
•	<appid>：Please refer to References[3].

B. launch application
•	request
POST http://192.168.1.1:9431/apps/~appid
Content-Type: application/json

{
    "type":"launch/relaunch/join",
"app_info":{
		"url":"http://www.youtube.com",
	"useIpc":true or false, #Whether we need First-Screen Application to link the websocket of Fling Server。
	"maxInactive":n #depend on useIpc，if useIpc is false，we need maxInactive set an alive period for First-Screen Application, unit is millisecond。This parameter can be configured as negative number to indicate the application is always running.
}
}

•	response
Start up a new application.
201 CREATE
Content-Type: application/json

{
	"token":"EE2287DB-D10D-FECD-667B-8342AD095C33"
	"interval":3 #ping/pong interval
}

The same application is already running.
200 OK

Content-Type: application/json
{
    "token":"EE2287DB-D10D-FECD-667B-8342AD095C33"
    "interval":3 #ping/pong interval
}


C. stop application
•	request
DELETE http://ip:port/apps/~appid
Authorization: EE2287DB-D10D-FECD-667B-8342AD095C33

DELETE http://ip:port/apps/~appid/{instance}
Authorization: EE2287DB-D10D-FECD-667B-8342AD095C33

•	response
Success
200 OK

Failure
token invalid  400 Bad Request 
appid invalid  404 Not Found 


D. system control
•	request  
level depend on SET_VOLUME，muted rely on SET_MUTED。  GET_VOLUME&GET_MUTED does not need parameter level & muted。
POST http://ip:port/system/control
Content-Type: application/json

{
    "type":"GET_VOLUME | SET_VOLUME | GET_MUTED | SET_MUTED",
    "level": 0.5,
    "muted": false
}

•	response 
200 OK
Content-Type: application/json

{
    "success": true, #bool，result
    "type":"GET_VOLUME | SET_VOLUME | GET_MUTED | SET_MUTED", #Same as the type of prior request 
    "level": 0.5, #float，volume
    "muted": false #boolean，silent or not
}


E. Communicate with First-Screen application 
The websocket address of First-Screen application connected to Fling Server is as below：
ws:127.0.0.1:9431/receiver/~<appid>
•	register：App -> Fling Server
    {
        "type":"register",
        "appid":"~appid"
    }
•	unregister：App -> Fling Server
    {
        "type":"unregister",
        "appid":"~appid"
    }
•	additionaldata：App -> Fling Server
    {
        "type":"additionaldata",
        "appid":"~appid",
        "additionaldata":{
            "key1":"value1"
        }
    }
•	startheartbeat：Fling Server -> App
    {
        "type":"startheartbeat",
        "appid":"~appid",
        "interval":3*1000 # ping/pong interval
    }
•	senderconnected：FlingService -> App
    {
        "type":"senderconnected",
        "appid":"~appid",
        "token":"EE2287DB-D10D-FECD-667B-8342AD095C33"
    }
•	senderdisconnected：FlingService -> App
    {
        "type":"senderdisconnected",
        "appid":"~appid",
        "token":"EE2287DB-D10D-FECD-667B-8342AD095C33"
    }
•	ping/pong：FlingService <-> App
    {
        "type":"heartbeat",
        "appid":"~appid",
        "heartbeat":"ping/pong"
}


F. WebSocket Server API

•	First-Screen Application create the channel and the WebSocket Server address is: ws://localhost:9439.
var ws_A = new WebSocket("ws://127.0.0.1:9439/channels/" + channelNameA); 
ws_A.onmessage = function (event) {     
var msg = JSON.parse(event.data);     
// Handle new sender connected event     
if (msg.type === 'senderConnected') {         
console.log('senderId:', message.senderId);     
// Handle sender lost event     
} else if (msg.type === 'senderDisconnected'){   
console.log('senderId:', message.senderId);     
// Handle other message     
} else if (msg.type === 'message') {         
console.log('senderId:', message.senderId);         console.log('data:', message.data);     
} }; 

ws_A.send(
{         
"senderId": "xxx", #if SenderId is*:*, indicate broadcast to all senders, otherwise need fill the specified senderId         
"data": "string" # string     
} 
);  

var ws_B = new WebSocket("ws://127.0.0.1:9439/channels/" + channelNameB); ...(Same as ws_A)

•	First-Screen Application send additionaldata to Fling Server
ws.send(     
{         
"channelNameA": "ws://127.0.0.1:9439/channels/channelNameA",        
"channelNameB": "ws://127.0.0.1:9439/channels/channelNameB"    
} 
);

•	Fling Server send additional data to sender application
<additionaldata>  	      
<channelNameA>ws://127.0.0.1:9439/channels/channelNameA</>         <channelNameB>ws://127.0.0.1:9439/channels/channelNameB</>   
</additionaldata>

•	Sender connect to channel
Sender application can get the address of each channel and we need encapsulate 
the address with every sender own only identity. Such as:
	Received: ws://127.0.0.1:9439/channels/channelName 
Encapsulated to: ws://127.0.0.1:9439/channels/channelName/sender/senderToken
Then Sender can connect to ‘ws://127.0.0.1:9439/channels/channelName/sender/senderToken’ and receive/send data.