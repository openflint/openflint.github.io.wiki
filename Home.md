## Introduction
**Flint is an open source and easy-to-use technology that enables discovery, launching and communication between apps of multi-screen devices.**
* [DIAL](http://www.dial-multiscreen.org/) protocol is implemented in Flint to provide the sender app on mobile devices (Phone, Tablet, Laptop etc.) to discover and launch the receiver app on big screen.
* Multiple communication mechanisms (WebSocket, SockIO, WebRTC etc.) are introduced into Flint between sender apps and receiver apps.
* Integrate Flint SDK into your mobile or web app to fling your content across multiple platforms (Android, iOS, HTML5 etc.) onto the big screen.

## Overview
Fling Daemon is the core service of Flint. Currently a CoffeeScript based project is ready for development and test.
``` bash
git clone git://github.com/openflint/flingd-coffee.git
cd flingd-coffee; npm install
./bin/flingd
```
Sample App: Flint says Hello World:
``` bash
# Launch the Hello World, and stop in 30s
curl -X POST -H "Content-Type: application/json" \
-d '{"type": "launch", "app_info": {"url": "http://openflint.org/hello-world-sample/index.html", "useIpc": false, "maxInactive": 30000}}' \
http://localhost:9431/apps/~HelloWorld
```

## Architecture
![Flint Architecture Chart](http://openflint.org/assets/images/flint-arch.png)
* Sender app can discover and launch apps on receiver devices with DIAL server. 
* After receiver app launched, we provide a reference WebSocket based communication mechanism between receiver app and sender app
* 3rd party can also use their preferred real time communication protocol