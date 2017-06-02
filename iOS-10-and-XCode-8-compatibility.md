## Deployment
RoboVM currently fully supports deploying Apps to iOS 10.3 devices and simulators.

## Installation
To get XCode 8.3 and iOS 10.3 compatibility install the stable release 2.3.1 for Eclipse or IntelliJ:

* [Eclipse plugin update URL](http://robovm.mobidevelop.com/downloads/releases/eclipse)
* [IntelliJ IDEA plugin builds](http://robovm.mobidevelop.com/downloads/releases/idea)

_Please note that for installation in Eclipse you need to enter the update site for the specific version, f.ex. http://robovm.mobidevelop.com/downloads/releases/eclipse/2.3.1/site/_

## iOS 10 Libraries
Currently the CocoaTouch Foundation, UIKit, Gamekit and almost all other libraries are updated to the iOS 10 version.
You can use all not updated frameworks, but the added methods for iOS 10 aren't supported.
For details consult the [[Changelog]]

## How-To Help
Update the missing frameworks to iOS 10. This is done by updating the YAML mapping config for the framework, for details please consult the article [[How are bindings to existing native frameworks generated?]] 