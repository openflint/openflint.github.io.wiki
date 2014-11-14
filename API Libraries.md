# Download API Libraries
Here you can download the APIs that will enable your application to fling content to a large display connected to a flint receiver device. Flint provides developers both sender SDK and receiver SDK. Sender SDK will be provided on multiple platforms including HTML5, Android, iOS etc., and Receiver SDK is provided on Firefox OS in JavaScript. 

## Sender API libraries
* HTML5 Sender API - ongoing
* Android Sender API
    * Git Clone the [Flint Android Sender SDK project](https://github.com/openflint/flint-android-sender-sdk)
    * Add the **flint-android-sender-sdk**, **v7-appcompat** and **v7-mediarouter** library to your project. For setup instructions, read [Android Support Library Setup](http://developer.android.com/tools/support-library/setup.html) and be sure you follow the section about [Adding libraries with resources](http://developer.android.com/tools/support-library/setup.html#libs-with-res).
* iOS Sender API
    * To set up your iOS project, download the [iOS Sender API libraries](http://openflint.github.io/flint-ios-sender-sdk/Matchstick.framework.zip)
    * Unzip the API package, then add to your iOS project
    * Supports iOS version 7 and later

## Receiver API library
Flint Receiver API: include **//openflint.github.io/flint-receiver-sdk/receiver.js** in your receiver application.
```html
<script src="//openflint.github.io/flint-receiver-sdk/receiver.js"></script>
```

***

# API Reference
The reference provides API documentation for two types of applications:
* A sender application that manages the user interaction with the content.
* A receiver application that runs in the devices with Fling Daemon builtin.

## Sender App API Reference
For sender apps, Flint supports development for the Android, iOS and HTML5 with the following documentation.
* [Android API Reference](http://openflint.github.io/flint-android-sender-sdk/sdk_doc/index.html)
* [iOS API Reference](http://openflint.github.io/flint-ios-sender-sdk/doc/html/index.html)
* HTML5 API Reference - coming soon
* Other platforms coming soon

## Receiver App API Reference
The receiver app is an HTML5 application running on the receiver device. The API is documented here:
* Receiver API Reference - coming soon

***

# Sample apps
Some sample apps to help you get started are available on GitHub.