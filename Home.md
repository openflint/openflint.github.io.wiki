## Overview

**[Flint](https://github.com/openflint) is an open source technology that enables discovery, launching and communication between multi-screen devices.** [DIAL](http://www.dial-multiscreen.org/) protocol is implemented in Flint to provide the sender app on mobile devices (Phone, Tablet, Laptop etc.) to discover and launch the receiver app on big screen. Multiple communication mechanisms (WebSocket, SockIO, WebRTC etc.) can be introduced into Flint between sender apps and receiver apps. You can integrate [Flint SDK](API Libraries) into your mobile or web app to fling your content across multiple platforms (Android, iOS, HTML5 etc.) onto the big screen. [Matchstick](Matchstick) dongle is the first reference product based on Flint technology, and it is also an open source project to allow developers to build up their own Matchstick dongle. 

**Fling Daemon** is the core service of Matchstick. Currently a CoffeeScript based [flingd-coffee](https://github.com/openflint/flingd-coffee) is ready for development and test. The Fling Daemon is ready to use if you already have a Matchstick dongle connected to your Wifi network. Or if you do not have a Matchstick dongle, you can download it on your laptop. Right now Fling Daemon can work on Mac OS and Ubuntu with Firefox or Chrome browser installed.

For laptop users, please install [Nodejs](http://nodejs.org) and [CoffeeScript](http://coffeescript.org) at first, and then get Fling Daemon source code and run:
``` bash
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

## Sample Apps
* [Audio Visualizer in HTML5](https://github.com/openflint/audio-visualizer-sample)
    * Run (http://openflint.github.io/audio-visualizer-sample/sender_app/index.html) in Firefox or Chrome browser
* [Web Media Player in HTML5](https://github.com/openflint/web-media-player-sample)
    * Run (http://openflint.github.io/web-media-player-sample/index.html) in Firefox or Chrome browser
    * [Flint Player](https://github.com/openflint/flint-player) is the receiver app for the Web Media Player sender app
* [Face Mask Game in HTML5](https://github.com/openflint/web-face-mask-game-demo)
    * Run (http://openflint.github.io/web-face-mask-game-demo/sender.html) in Firefox or Chrome browser
    * Can be run from Firefox OS phone as a Firefox OS Web App
* [Screen Sharing in HTML5](https://github.com/openflint/screen-sharing-sample)
    * Using WebRTC to do media sharing, now available on Mac OS
    * Support Firefox Browser and Chrome Browser to share screen or webcam to Matchstick dongle
    * Install: Follow (https://github.com/openflint/screen-sharing-sample/blob/gh-pages/README.md) to install
    * Run:
        * Camera: (https://openflint.github.io/screen-sharing-sample/camera.html)
        * Screen: (https://openflint.github.io/screen-sharing-sample/index.html)
* [FlintXBMC](https://github.com/wudongyang/flintxbmc)
    * FlintXBMC is base on XBMC ( Now named Kodi ). It integrates the Flint SDK, so you can enjoy videos on your TV by any device which has Flint protocol inside, such as Matchstick. 
    * Right now, only Android is supported.
* [Video Streaming from Firefox OS App] (https://github.com/fabricedesre/matchstick)
* [Dice Game in Android](https://github.com/openflint/dice-game-demo)
    * Download [Dice Game APK](http://openflint.github.io/dice-game-demo/dice-game-demo.apk) and install to your Android phone or tablet
* [Simple Player in Android](https://github.com/openflint/simple-player-demo)
    * Download [Simple Player APK](http://openflint.github.io/simple-player-demo/simple-player-demo.apk) and install to your Android phone or tablet
* [Fling Video in Android](https://github.com/openflint/fling_videos_sender_android)
    * Download [Fling Video APK](http://openflint.github.io/fling_videos_sender_android/fling_videos_sender_android.apk) and install to your Android phone or tablet

## To Develop Your Flint App
* [Developer's Guide](Developer Guide for Flint)
    * Sender Apps
        * [Web Sender](Web Sender App Development) - Ongoing
        * [Android Sender](Android Sender App Development) - Ongoing
        * [iOS Sender](iOS Sender App Development) - Ongoing
    * [Receiver Apps](Receiver Apps Development) - Ongoing
* [API Libraries](API Libraries)
    * [Download API Libraries](https://github.com/openflint/openflint.github.io/wiki/API-Libraries#download-api-libraries)
    * [API Reference](https://github.com/openflint/openflint.github.io/wiki/API-Libraries#api-reference)
    * [Sample Apps](https://github.com/openflint/openflint.github.io/wiki/API-Libraries#sample-apps)
* [Flint Protocol Docs](Flint Protocol Docs)
    * Developers Customized SDK Guide - Ongoing