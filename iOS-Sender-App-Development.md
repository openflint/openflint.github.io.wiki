This overview shows how to build MatchStick sender applications for iOS using the MatchStick SDK.
In this document, sender application refers to an iOS app running on a mobile device (the sender device), and receiver application refers to the receiver application running on the Fling device.

# Setup
The MatchStcik SDK supports iOS version 6 and later

## Download Library
Download the MatchStcik iOS Sender API library. See the MatchStcik iOS API Reference for descriptions of all classes and methods.

Xcode setup
In your Xcode project, set the Other Linker Flags to -ObjC .

![OtherLinkerFlags-ObjC](https://github.com/openflint/openflint.github.io/blob/master/assets/images/flint-iOS-sdk(OtherLinkerFlags-ObjC).png)

In your Xcode project, add the following framework libraries:

![framework libraries](https://github.com/openflint/openflint.github.io/blob/master/assets/images/flint-iOS-sdk(framework%26libraries).png)

* MatchStick framework
* MediaAccessibility.framework (for iOS 6 and later)
* CoreText.framework (for iOS 6 and later)
* libicucore.dylib (for iOS 6 and later)
* CFNetwork.framework (for iOS 6 and later)

