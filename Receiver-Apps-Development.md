# Overview

# How to use receiver SDK

### how to use base receiver SDK
<pre><code>
//instantiation
var receiverManager = new ReceiverManager("your appid");

//establish a message channel
var messageChannel = receiverManager.createMessageChannel("your channel name");

/**
 * message listener
 * senderId: sender identifier
 * message: a string in JSON format
 */
messageChannel.on("message", function(senderId, message){
    console.log("received message: ", message, "from ", senderId);
    //todo: code here
});

/**
 * sender connected
 * senderId: sender identifier
 */
messageChannel.on("senderConnected", function (senderId) {
    //todo: code here
});

/**
 * sender disconnected
 * senderId: sender identifier
 */
messageChannel.on("senderDisonnected", function (senderId) {
    //todo: code here
});

//start event listener
receiverManager.open();
</code></pre> 


### how to use receiver SDK wrapper
If the sender's platform is Android or iOS, please integrate the SDK wrapper in your application.
<pre><code>
//instantiation
var receiverManager = new ReceiverManagerWrapper("your appid");

//create a MessageBus
var messageBus = receiverManager.createMessageBus("your namespace");

/**
 * message listener
 * senderId: sender identifier
 * message: a string in JSON format
 */
messageBus.on("message", function(senderId, message){
    console.log("received message: ", message, "from ", senderId);
    //todo: code here
});

/**
 * sender connected
 * senderId: sender identifier
 */
messageBus.on("senderConnected", function (senderId) {
    //todo: code here
});

/**
 * sender disconnected
 * senderId: sender identifier
 */
messageBus.on("senderDisonnected", function (senderId) {
    //todo: code here
});

//start event listener
receiverManager.open();
</code></pre>