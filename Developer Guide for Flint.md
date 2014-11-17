**Flint** is a technology built in [Matchstick](Matchstick) that enables multi-screen experiences and lets a user send and control video from tablets, phones or laptops to the large screen. There are two types of Flint apps: Sender App and Receiver App. The sender app may be running on a web browser, Android or iOS. It uses the Flint Sender APIs to discover, launch and communicate with a receiver app running on the large screen. These receiver apps are straightforward HTML5/CSS web apps, enabled with Flint's Receiver JavaScript API, allowing arbitrary application-specific messages between the sender device and the large screen.

![Flint SDK Chart](http://openflint.github.io/assets/images/flint-sdk-arch.png)

Here's what you need to build a Matchstick Flint app.
* Sender App: written for the Web HTML5, Android or iOS platform which uses respective API:
    * [Web Sender App](Web Sender App Development): Using Web Sender API to enable a web app to fling contents to receiver device
    * [Android Sender App](Android Sender App Development): Using Android sender API to enable an Android app to fling contents to receiver device
    * [iOS Sender App](iOS Sender App Development): Using iOS sender API to enable an iOS app to fling contents to receiver device
* [Receiver App](Receiver Apps Development): Using Receiver JavaScript API to handle the communication messages from the sender app