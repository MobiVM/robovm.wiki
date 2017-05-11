## Deployment
RoboVM currently fully supports deploying Apps to iOS 10.3 devices and simulators.

## Installation
To get XCode 8.3 and iOS 10.3 compatibility install the stable release 2.3.1 for Eclipse or IntelliJ:

* [Eclipse plugin snapshot update URL](http://robovm.mobidevelop.com/downloads/release/eclipse)
* [IntelliJ IDEA plugin snapshot builds](http://robovm.mobidevelop.com/downloads/release/idea)

## iOS 10 Libraries
Currently the CocoaTouch Foundation, UIKit and GameKit libraries are updated to the iOS 10 version.
You can use all other frameworks, but the added methods for iOS 10 aren't supported.
For details consult the [[Changelog]]

## How-To Help
Update the missing frameworks to iOS 10. This is done by updating the YAML mapping config for the framework, for details please consult the article [[How are bindings to existing native frameworks generated?]] 