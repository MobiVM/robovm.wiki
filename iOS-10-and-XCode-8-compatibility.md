##Deployment
RoboVM currently fully supports deploying Apps to iOS 10 devices and simulators.

##Installation
To get XCode 8 and iOS 10 compatibility install the current Snapshot release 2.2.1 for Eclipse or IntelliJ:

* [Eclipse plugin snapshot update URL](http://robovm.mobidevelop.com/downloads/snapshots/eclipse)
* [IntelliJ IDEA plugin snapshot builds](http://robovm.mobidevelop.com/downloads/snapshots/idea)

**Attention: Launching a simulator with XCode 8.1 currently requires building from source!**

##iOS 10 Libraries
Currently the CocoaTouch Foundation and the UIKit libraries are updated to the iOS 10 version.
You can use all other frameworks, but the added methods for iOS 10 aren't supported.
For details consult the [[Changelog]]

##How-To Help
Update the missing frameworks to iOS 10. This is done by updating the YAML mapping config for the framework, for details please consult the article [[How are bindings to existing native frameworks generated?]] 