# Download API Libraries
Here you can download the APIs that will enable your application to fling content to a large display connected to a flint receiver device. Flint provides developers both sender SDK and receiver SDK. Sender SDK will be provided on multiple platforms including HTML5, Android, iOS etc., and Receiver SDK is provided on Firefox OS in JavaScript. 

## Sender API libraries
* Web Sender API: [Preview Web Sender SDK](https://github.com/openflint/flint-web-sender-sdk) is ongoing, and device discovery is not ready on Web Browser or Firefox OS. We are planing to provide Web Sender SDK as extension or addon for Web Browser, and since Firefox OS provides UDP Socket after B2G 2.1, we may provide JavaScript library for Firefox OS in short time. Now if you want to try the preview version, please include it in your web app:
```html
  <script src="//openflint.github.io/flint-web-sender-sdk/sender.js"></script>
``` 
* Android Sender API
    * Git Clone the [Flint Android Sender SDK project](https://github.com/openflint/flint-android-sender-sdk)
    * Add the **flint-android-sender-sdk**, **v7-appcompat** and **v7-mediarouter** library to your project. For setup instructions, read [Android Support Library Setup](http://developer.android.com/tools/support-library/setup.html) and be sure you follow the section about [Adding libraries with resources](http://developer.android.com/tools/support-library/setup.html#libs-with-res).
* iOS Sender API
    * To set up your iOS project, download the [iOS Sender API libraries](http://openflint.github.io/flint-ios-sender-sdk/Matchstick.framework.zip)
    * Unzip the API package, then add to your iOS project
    * Supports iOS version 7 and later

## Receiver API library
* Flint Receiver API
    * No need to download to your web server, just include the JavaScript libraries URL into your apps. 
    ```html
        <script src="//openflint.github.io/flint-receiver-sdk/v1/receiver.js"></script>
        <script src="//openflint.github.io/flint-receiver-sdk/v1/receiver_wrapper.js"></script>
    ```
    * The **receiver.js** library provides a ReceiverManager based on WebSocket to register your receiver app on Fling Daemon and a MessageChannel also based on WebSocket to communicate with senders without any data wrapper. 
    * The **receiver_wrapper.js** library provides ReceiverManagerWrapper and MessageBus to make a namespace data wrapper atop the MessageChannel interface; It is used to work with Android/iOS Flint SDK.

***

# API Reference
The reference provides API documentation for two types of applications:
* A sender application that manages the user interaction with the content.
* A receiver application that runs in the devices with Flint Service.

## Sender App API Reference
For sender apps, Flint supports development for the Android, iOS and HTML5 with the following documentation.
* [Android API Reference](http://openflint.github.io/flint-android-sender-sdk/sdk_doc/index.html)
* [iOS API Reference](http://openflint.github.io/flint-ios-sender-sdk/doc/html/index.html)
* Web API Reference - coming soon
* Other platforms - coming soon

## Receiver App API Reference
The receiver app is an web application running on the receiver device. The API is documented here:
* Receiver API Reference - coming soon

***

# Sample apps
* **Web Audio Visualizer**: To play selected audio on the Matchstick dongle with graphic visualizer
    * Author: [xianfengwang](https://github.com/xianfengwang)
    * Run: (http://openflint.github.io/audio-visualizer-sample/sender_app/index.html)
    * Project: (https://github.com/openflint/audio-visualizer-sample)
    * Sender app can work on Firefox and Chrome browsers, but need to input the receiver device IP address.
* **Web Face Mask Game**: To show how face detection working with Matchstick
    * Author: [tianye](https://github.com/tianye)
    * Run: (http://openflint.github.io/web-face-mask-game-demo/sender.html)
    * Project: (https://github.com/openflint/web-face-mask-game-demo)
    * Sender app can work on Firefox and Chrome browsers, but need to input the receiver device IP address.
* **Web Screen and Webcam Sharing**: To share your laptop screen or webcam to the Matchstick dongle
    * Author: [jianglu](https://github.com/jianglu)
    * Install: Follow (https://github.com/openflint/screen-sharing-sample/blob/gh-pages/README.md) to install
    * Run:
        * Camera: (https://openflint.github.io/screen-sharing-sample/camera.html)
        * Screen: (https://openflint.github.io/screen-sharing-sample/index.html)
    * Project: (https://github.com/openflint/screen-sharing-sample)
    * Sender app can work on Firefox and Chrome browser, Matchstick discovery in browser was implemented in this sample.
* **Web Media Player Sample**: To playback the selected video on the Matchstick dongle
    * Author: [tianye](https://github.com/tianye)
    * Run: (http://openflint.github.io/web-media-player-sample/index.html)
    * Project: (https://github.com/openflint/web-media-player-sample)
    * Sender app can work on Firefox and Chrome browser, but need to input the receiver device IP address.
* **Android Dice Game Demo**: Shaking your phone to roll the dice on the big screen
    * Author: [wangxianfeng](https://github.com/xianfengwang)
    * Run: Download and install (http://openflint.github.io/dice-game-demo/dice-game-demo.apk) on your Android phone
    * Project: (https://github.com/openflint/dice-game-demo)
* **Android Simple Play Demo**: The simplest video player using Flint SDK
    * Author: [weigesang](https://github.com/weigesang)
    * Run: Download and install (http://openflint.github.io/simple-player-demo/simple-player-demo.apk) on your Android phone
    * Project: (https://github.com/openflint/simple-player-demo)
* **Android Fling Video Sample**: A full function video player sample app
    * Author: [weigesang](https://github.com/weigesang)
    * Run: Download and install (http://openflint.github.io/fling_videos_sender_android/fling_videos_sender_android.apk) on your Android phone
    * Project: (http://github.com/openflint/fling_videos_sender_android)
* **iOS Fling Video Sample**: A full function video player sample app
    * Author: [tannyowen](https://github.com/tannyowen)
    * Run: Download source code and build with [iOS sender SDK](http://openflint.github.io/flint-ios-sender-sdk/Matchstick.framework.zip) to run in iOS simulator
    * Project: (http://github.com/openflint/fling_videos_sender_ios)