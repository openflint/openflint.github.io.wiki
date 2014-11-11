**[Flint](https://github.com/openflint) is an open source and easy-to-use technology that enables discovery, launching and communication between apps of multi-screen devices.** [DIAL](http://www.dial-multiscreen.org/) protocol is implemented in Flint to provide the sender app on mobile devices (Phone, Tablet, Laptop etc.) to discover and launch the receiver app on big screen. Multiple communication mechanisms (WebSocket, SockIO, WebRTC etc.) can be introduced into Flint between sender apps and receiver apps. You can integrate Flint SDK into your mobile or web app to fling your content across multiple platforms (Android, iOS, HTML5 etc.) onto the big screen. [Matchstick](http://matchstick.tv) dongle is the first reference product based on Flint technology, and it is also an open source project on [GitHub](https://github.com/flingone). 

## Overview
Fling Daemon is the core service of Flint. Currently a CoffeeScript based [flingd-coffee](https://github.com/openflint/flingd-coffee) is ready for development and test.
``` bash
git clone git://github.com/openflint/flingd-coffee.git
cd flingd-coffee; npm install
./bin/flingd
```
Sample App "Flint says Hello World" is only 1 line:
``` bash
# Launch the Hello World, and stop in 30s
curl -X POST -H "Content-Type: application/json" \
-d '{"type": "launch", "app_info": {"url": "http://openflint.github.io/hello-world-sample/index.html", "useIpc": false, "maxInactive": 30000}}' \
http://localhost:9431/apps/~HelloWorld
```
## Samples
* Music Visualizer (https://github.com/openflint/audio-visualizer-sample)
* Screen Sharing (https://github.com/openflint/screen-sharing-sample)
* Web Media Player (https://github.com/openflint/web-media-player-sample)
* HTML5 Game 
* XBMC

## Architecture
![Flint Architecture Chart](http://openflint.github.io/assets/images/flint-arch.png)
* Sender app can discover and launch apps on receiver devices with DIAL server. 
* After receiver app launched, we provide a reference WebSocket based communication mechanism between receiver app and sender app
* 3rd party can also use their preferred real time communication protocol

## Protocol Interface Documents
Please refer to Flint protocol documents at (https://github.com/openflint/flingd-coffee/tree/master/doc)

## SDK
Flint provides developers both sender SDK and receiver SDK. Sender SDK is provided on multiple platforms, and Receiver SDK is provided on Firefox OS in JavaScript. 

## Reference Product
### [Matchstick](http://matchstick.tv)
Matchstick is the first reference product of Flint technology, and also the product is the world's first open software and hardware HDMI streaming stick based on [Firefox OS](https://www.mozilla.org/en-US/firefox/os/). Flint chose Firefox OS as its first supported OS is because of the great HTML5 web app support on Firefox OS.
#### Matchstick Architecture
![Matchstick Architecture Chart](http://openflint.github.io/assets/images/matchstick-arch.png)
To get more details about how to play with Matchstick dongle, please refer to (https://github.com/flingone/B2G-FlingOne/wiki) 