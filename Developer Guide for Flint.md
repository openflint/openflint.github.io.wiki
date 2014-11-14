**Flint** is a technology built in [Matchstick](Matchstick) that enables multi-screen experiences and lets a user send and control video from tablets, phones or laptops to the large screen. There are two types of Flint apps: Sender App and Receiver App. The sender app may be running on a web browser, Android or iOS. It uses the Flint Sender APIs to discover, launch and communicate with a receiver app running on the large screen. These receiver apps are straightforward HTML5/CSS web apps, enabled with Flint's Receiver JavaScript API, allowing arbitrary application-specific messages between the sender device and the large screen.

![Flint SDK Chart](http://openflint.github.io/assets/images/flint-sdk-arch.png)

Here's what you need to build a Matchstick Flint app.
* A sender application: written for the HTML5, Android or iOS platform which uses the following Flint APIs:
    * HTML5 API: Enable a web application to fling contents to receiver device
    * Android API: Enable an Android application to fling contents to receiver device
    * iOS API: Enable an iOS application to fling contents to receiver device
* A receiver application which use receiver API to handle the communication messages from the sender application.
* Download [API libraries](Download API Libraries) and [sample apps](), then setup development environment on your PC.