## Deployment
RoboVM currently fully supports deploying Apps to iOS 12, iOS 13 devices and simulators.

## Installation
To get latest XCode version iOS version compatibility install the latest snapshot release for Eclipse or IntelliJ:

* [Eclipse plugin update URL](http://robovm.mobidevelop.com/downloads/snapshots/eclipse)
* [IntelliJ IDEA plugin builds](http://robovm.mobidevelop.com/downloads/snapshots/idea)

## iOS 11 Libraries
For an overview of all bindings, take a look at this commit: https://github.com/MobiVM/robovm/commit/307093d4776c544e84b3e6bd014b703c914332dc

You can use all not updated frameworks, but the added methods for iOS 11 aren't supported.
For details consult the [[Changelog]]

## Additional Info
[[Howto Create an Asset Catalog for XCode 9 Appstore Submission?]]

## How-To Help
Update the missing frameworks to iOS 11. This is done by updating the YAML mapping config for the framework, for details please consult the article [[How are bindings to existing native frameworks generated?]] 

_Please note that for installation in Eclipse you need to enter the update site for the specific version, f.ex. http://robovm.mobidevelop.com/downloads/releases/eclipse/2.3.3/site/_