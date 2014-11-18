# Overview
Flint Service includes Discovery Service, Rest Service and WebSocket Service. DIAL protocol is implemented in Flint to provide the 2nd screen application also called sender application to discover and launch the 1st screen application also called receiver application. The sender application is playing the role of DIAL client, and the Discovery Service and Rest Service are playing the role of DIAL server.

# Flint Discovery Service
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
        * token: Flint service creates a session for the sender application who send request, and other request from the sender application needs contain the token. In order to guarantee the token is always valid, the sender application need send `GET` request with the token to Flint Service regularly.
        * interval:  It defines the interval between the `GET` request sent from sender application, unit is millisecond.
    * Please refer to [Annex B] for message format definition.

## Stop Receiver Application
* request: Please refer to References [1] Section 6.4
* response: Please refer to References [1] Section 6.4
* extension: Flint Rest Service provides 2 interfaces to handle DELTE message:
    * `/apps/~<appId>`: http request header need contain token and request to disconnect the session with Flint Service. Since that, Flint service will not manage the session related to this token.
    * `/apps/~<appId>/<instance>`: http request header need contain token and request to stop this application. If the session related to this token is valid, the application can be stopped.
    * Message format can refer to [Annex C]

* System Control Interface
Flint Rest Service provides this interface to support sender application can do system control, now supports volume adjustment. Message format can refer to [Annex D]

## Standard Handle POST request from receiver application
* Details for the `POST` request please refer to Reference [1] Section 6.3.1

## Extension: Communication with receiver application

Flint Service communicates with receiver application via WebSocket. Rest Service provides a WebSocket serve for receiver application to connect this WebSocket server as a client. Please refer to [Annex E] for the specified message format.
    * `register`: After receiver application connects to the WebSocket server, it need send `register` message to Fling Service to indicate the receiver application launched successfully.
    * `registerok`: After Flint Service gets `register` message, it will return `registerok` to notify receiver application that register is successful and return some information of Flint Service to the receiver application.
    * `startHearbeat`: After register process is completed, Flint Service will notify the receiver application to start heart beat. Then Flint Service will send `ping` message to receiver application regularly and receiver application need send response `pong` message. If receiver application need monitor the heart beat status initiatively, it can send `ping` message to Flint Service and Flint Service will send `pong` message accordingly.
    * `senderconnected`: After a sender application creates a session via `POST` request, Flint Service will send a `senderconnected` message to receiver application and transfer the sender application’s token together. Receiver application can manage the sender application session Id through this message.
    * `senderdisconnected`: After sender application’s session is disconnected, Flint service will send a `senderdisconnected` message to receiver application and transfer the sender application’s token together. Receiver application can manage the sender application session Id through this message.
    * `additionaldata`: 
    * `unregister`: When receiver application can send `unregister` message to disconnect the WebSocket connection.

======

# Build-in WebSocket Communication Facility

Flint Service provides WebSocket Server as internal communication facility to sender and receiver. Application developers can use it conveniently to transfer data between the receiver application and sender application.

* WebSocket Server
    * The receiver application can create one or more communication channels via WebSocket Server with Sender application.
    * After all these communication channels are created by the receiver application successfully, these information will be sent to Flint Service via `additionaldata` and Flint service then forwards to sender application. After sender application receives the channel address and add its token, it could communicate with the receiver application.
    * Multiple sender applications can connect to one communication channel in the same time.
    * Please refer to [Annex F] for Websocket Server API. 

# Reference
1. DIAL: (http://www.dial-multiscreen.org/dial-protocol-specification/DIAL-2ndScreenProtocol-1.7.pdf)  
1. MDNS: (http://www.multicastdns.org)  
1. DIAL Registry: (http://www.dial-multiscreen.org/dial-registry/namespace-database)

# Annex
## **A. appid**
* `~<appid>`：Developers need add ~ as prefix for their applicaitons if they need the support from Flint Service
* `<appid>`：Please refer to References [3]

#### **B. Launch application**
* request
```http
POST http://192.168.1.1:9431/apps/~appid
Content-Type: application/json
{
    "type":"launch/relaunch/join",
    "app_info":{
        "url":"http://www.youtube.com",
        "useIpc":true or false, # Whether need receiver application to connect the WebSocket server of Flint Service
        "maxInactive":n # Depend on useIpc, if useIpc is false, set maxInactive in ms to set the receiver alive time, if -1
    }
}

* response
    * 启动了一个新应用

    <pre><code>
    201 CREATE
    Content-Type: application/json

    {
        "token":"EE2287DB-D10D-FECD-667B-8342AD095C33"
        "interval":3 #ping/pong interval
    }
    </code></pre>

    * 已经有同一个应用在运行

    <pre><code>
    200 OK

    Content-Type: application/json
    {
        "token":"EE2287DB-D10D-FECD-667B-8342AD095C33"
        "interval":3 #ping/pong interval
    }
    </code></pre>

#### **C. stop application**
* request
    <pre><code>
    DELETE http://ip:port/apps/~appid
    Authorization: EE2287DB-D10D-FECD-667B-8342AD095C33
    </code></pre>
    <pre><code>
    DELETE http://ip:port/apps/~appid/{instance}
    Authorization: EE2287DB-D10D-FECD-667B-8342AD095C33
    </code></pre>

* response
    * 成功
    <pre><code>
    200 OK
    </code></pre>

    * 失败
        * token失效
        <pre><code>
        400 Bad Request
        </code></pre>
        * appid非法
        <pre><code>
        404 Not Found
        </code></pre>

#### **D. system control**
* request
    `level`依赖于`SET_VOLUME`，`muted`依赖于`SET_MUTED`。
    `GET_VOLUME`与`GET_MUTED`不需要参数`level`和`muted`。

    <pre><code>
    POST http://ip:port/system/control
    Content-Type: application/json

    {
        "type":"GET_VOLUME | SET_VOLUME | GET_MUTED | SET_MUTED",
        "level": 0.5,
        "muted": false
    }
    </code></pre>
* response

    <pre>
    200 OK
    Content-Type: application/json

    {
        "success": true, #bool，表示结果
        "type":"GET_VOLUME | SET_VOLUME | GET_MUTED | SET_MUTED", #与之前request中的type相同
        "level": 0.5, #float，音量
        "muted": false #boolean，是否静音
    }
    </pre>

#### **E. 与First-Screen application通信**
First-Screen application连接Fling Server的websocket地址为：
> **`ws:127.0.0.1:9431/receiver/~<appid>`**

* `register`：App -> Fling Server
<pre>
    {
        "type":"register",
        "appid":"~appid"
    }
</pre>
* `unregister`：App -> Fling Server
<pre>
    {
        "type":"unregister",
        "appid":"~appid"
    }
</pre>
* `additionaldata`：App -> Fling Server
<pre>
    {
        "type":"additionaldata",
        "appid":"~browser",
        "additionaldata":{
            "key1":"value1"
        }
    }
</pre>
* `startHeartbeat`：Fling Server -> App
<pre>
    {
        "type":"startHeartbeat",
        "appid":"~appid",
        "interval":3*1000 # ping/pong间隔
    }
</pre>
* `senderconnected`：FlingService -> App
<pre>
    {
        "type":"senderconnected",
        "appid":"~appid",
        "token":"EE2287DB-D10D-FECD-667B-8342AD095C33"
    }
</pre>
* `senderdisconnected`：FlingService -> App
<pre>
    {
        "type":"senderdisconnected",
        "appid":"~appid",
        "token":"EE2287DB-D10D-FECD-667B-8342AD095C33"
    }
</pre>
* `ping/pong`：FlingService <-> App
<pre>
    {
        "type":"heartbeat",
        "appid":"~appid",
        "heartbeat":"ping/pong"
    }
</pre>

#### **F. WebSocket Server API**
* First-Screen Application创建channel。WebSocket Server地址为：`ws://localhost:9439`。
<pre><code>
var ws_A = new WebSocket("ws://127.0.0.1:9439/channels/" + channelNameA);
ws_A.onmessage = function (event) {
    var msg = JSON.parse(event.data);
    // Handle new sender connected event
    if (msg.type === 'senderConnected') {
        console.log('senderId:', msg.senderId);
    // Handle sender lost event
    } else if (msg.type === 'senderDisconnected') {
        console.log('senderId:', msg.senderId);
    // Handle other message
    } else if (msg.type === 'message') {
        console.log('senderId:', msg.senderId);
        console.log('data:', msg.data);
    }
};
ws_A.send(
    {
        "senderId": "xxx", #如果senderId为*:*，表示广播给所有sender，否则要填充为具体的senderId
        "data": "string" # string
    }
);

var ws_B = new WebSocket("ws://127.0.0.1:9439/channels/" + channelNameB);
...(同ws_A)
</code></pre>
* First-Screen Application向Fling Server发送additionaldata
<pre><code>
ws.send(
    {
        "channelNameA": "ws://127.0.0.1:9439/channels/channelNameA",
        "channelNameB": "ws://127.0.0.1:9439/channels/channelNameB"
    }
);
</code></pre>
* Fling Server向sender应用发送additionaldata
<pre><code>
    &lt;additionaldata>
        &lt;channelNameA>ws://127.0.0.1:9439/channels/channelNameA&lt;/>
        &lt;channelNameB>ws://127.0.0.1:9439/channels/channelNameB&lt;/>
    &lt;/additionaldata>
</code></pre>
* sender连接channel
    sender应用拿到每条链路的地址，访问这个地址前首先要拼接为一个带有某个sender自己唯一标示的地址。比如：
<pre><code>
接收到：ws://127.0.0.1:9439/channels/channelName
拼接为：ws://127.0.0.1:9439/channels/channelName/senders/senderToken
</code></pre>
    sender就可以连接`ws://127.0.0.1:9439/channels/channelName/senders/senderToken`进行数据收发了。