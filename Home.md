OpenFlint wiki will stop to update, all stuffs have been moved to http://openflint.org. 

## Overview

**[Flint](https://github.com/openflint) is an open source technology which enables discovery, launching and communication between multi-screen devices.** [DIAL](http://www.dial-multiscreen.org/) protocol is implemented in Flint to provide the sender app on mobile devices (Phone, Tablet, Laptop etc.) to discover and launch the receiver app on big screen. Multiple communication mechanisms (WebSocket, Sockt.IO, WebRTC etc.) can be introduced into Flint between sender apps and receiver apps. You can integrate [Flint SDK](API Libraries) into your mobile or web app to fling your content across multiple platforms (Android, iOS, HTML5 etc.) onto the big screen. [Matchstick](Matchstick) dongle is the first reference product based on Flint technology, and it is also an open source project to allow developers to build up their own Matchstick dongle. 

**Fling Daemon** is the core service of Matchstick. Currently a CoffeeScript based [flingd-coffee](https://github.com/openflint/flingd-coffee) is ready for development and test. The Fling Daemon is ready to use if you already have a Matchstick dongle connected to your Wifi network. Or if you do not have a Matchstick dongle, you can download it on your laptop. Right now Fling Daemon can work on Mac OS and Ubuntu with Firefox or Chrome browser installed.

For laptop users, please install [Nodejs](http://nodejs.org) and [CoffeeScript](http://coffeescript.org) at first, and then get Fling Daemon source code and run:
``` bash
# Install nodejs and coffee-script before running fling daemon
wget http://nodejs.org/dist/v0.10.30/node-v0.10.30-linux-x64.tar.gz
sudo tar xf node-v0.10.30-linux-x64.tar.gz -C /opt/
echo "export PATH=/opt/node-v0.10.30-linux-x64/bin:\$PATH" >> ~/bash.rc
source ~/.bashrc
sudo npm install -g coffee-script

git clone git://github.com/openflint/flingd-coffee.git
cd flingd-coffee; npm install
# export RECEIVER_CONTAINER=firefox if you want to use Firefox as receiver app browser
./bin/flingd
```

**Hello World** app is only **one** line:
``` bash
# Launch the Hello World, and stop in 30s
curl -X POST -H "Content-Type: application/json" \
-d '{"type": "launch", "app_info": {"url": "http://openflint.github.io/hello-world-sample/index.html", "useIpc": false, "maxInactive": 30000}}' \
http://localhost:9431/apps/~HelloWorld
```

## Architecture
![Flint Architecture Chart](http://openflint.github.io/assets/images/flint-arch.png)
* Sender app can discover and launch apps on receiver devices with DIAL server. 
* After receiver app launched, we provide a reference WebSocket based communication mechanism between receiver app and sender app
* 3rd party can also use their preferred real time communication protocol  

## To Develop Your Flint App
* [Developer's Guide](Developer Guide for Flint)
    * [Web Sender](Web Sender App Development)
    * [Android Sender](Android Sender App Development)
    * [iOS Sender](iOS Sender App Development)
    * [Receiver Apps](Receiver Apps Development)
* [API Libraries](API Libraries)
    * [Download API Libraries](https://github.com/openflint/openflint.github.io/wiki/API-Libraries#download-api-libraries)
    * [API Reference](https://github.com/openflint/openflint.github.io/wiki/API-Libraries#api-reference)
    * [Sample Apps](https://github.com/openflint/openflint.github.io/wiki/API-Libraries#sample-apps)
* [Flint Protocol Docs](Flint Protocol Docs)