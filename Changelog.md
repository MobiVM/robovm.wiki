## Current master
* Fixed parsing of URLs in OkHttp, see issue https://github.com/MobiVM/robovm/issues/215 @dkimitsa
* Fixed Xcode eclpse integration @dkimitsa
* Minor fix in CoreBluetooth bindings @dkimitsa
* Fixed bug in IDN.toAscii() method, updated bundled ICU @dkimitsa
* XCode Interface Builder fix for ObjectiveC Structs @dkimitsa
* Better Framework support @dkimitsa
* Debugger Bugfixes @dkimitsa
* Extensions suppport for iOS @dkimitsa
* Fix run button in IDEA @dkimitsa
* Sign embedded frameworks for simulator @dkimitsa
* Clear MobiVM cache on new snapshot @dkimitsa
* Gradle Updates, launch debugger from Gradle plugin @dkimitsa
* Signing fix for App-Extensions @dkimitsa


## 2.3.3, October 2017
* **iOS 11 & xCode 9** support (already published in Snapshot) @dkimitsa, @stickyd
* **Debugging support for eclipse** thanks to the great work of @dkimitsa
* Make manually installed simulator runtimes availabla @keesvandieren

## 2.3.2, August 2017
* **Debugging support for IDEA** thanks to the great work of @dkimitsa
* Debugging support for Eclipse, see https://github.com/MobiVM/robovm/issues/171 
* Thread.setPriority() implemented (@stickyd)
* Updated Gradle plugin for compatibility with Gradle 4.0
* Gradle: select multiple connected devices by UDID (@dthommes)
* Add Framework support back, can be built with target type "framework" in robovm.xml (@fwolff)
* Fix for [#140](https://github.com/MobiDevelop/robovm/issues/140), crashing of void/Runnable blocks that are called from background threads (@fwolff)
* Exclude some not allowed entitlement keys in iOS binary (@mattia)
* Fix for [#115](https://github.com/MobiDevelop/robovm/issues/115), RoboVM is now compatible with Android Studio 2.3 (@dkimitsa)
* Fix for [#121](https://github.com/MobiDevelop/robovm/issues/121), signatures for blocks are now correctly generated (@dkimitsa) 
* Updates for many 10.3 frameworks (@dkimitsa)
* Fix for [#158](https://github.com/MobiDevelop/robovm/issues/158), added AudioBuffer missing constructor (@dkimitsa)
* Fix for [#161](https://github.com/MobiDevelop/robovm/issues/161), added CGImageDestinationFinalize (@dkimitsa)
* AudioBufferList updated to pre-allocate required number of buffers (@dkimitsa)
* Fixed a stack overflow when compiling large projects. (@stickyd)
* Fixed freezing of IDEA when launching. (@dkimitsa)
* Updated shipped SSL certificates to Android 7 (@dkimitsa)

## 2.3.1, May 2017
* Fixes for XCode 8.3 / iOS 10.3 linking and simulator launching 
* Brand new XCode project generator + integration in IDEA. XCode Interface Builder support in RoboVM (@dkimitsa)
* Improved generation of linenumbers for stacktraces via LLVM Metadata (@dkimitsa)
* Improved iOS 10 bindings for almost all Framweorks (UIKit, Foundation, Core, Audio, etc.) (@dkimitsa)
* New Frameworks Messages and User Notifications (@dkimitsa)
* Support of the @Method annotation on constructors (@dkimitsa)
* Improved robovm-brogen bindings generator (@dkimitsa)
* Blacklist default simulator names for old 32bit devices
* Fixed stripArchives in robovm.xml configuration
* Added dumpIntermediates option to Gradle Plugin DSL

## 2.3.0, November 2016
* Update CocoaTouch Foundation classes to iOS 10 (@CoderBaron)
* Update UIKit classes to iOS 10 (@CoderBaron)
* Updated GameKit classes to iOS 10 (@piot-r)
* Support for launching simulators with XCode 8 and iOS 10 aswell as XCode 8.1 and iOS 10.1
* Initialize line numbers correctly to avoid garbage when useLineNumbers is not set
* Added strip-archives option to reduce size of bundled jars (@intrigus)
* RoboVM Maven plugin is again available (@samskivert)
* Fix console output (Foundation.log) for iOS 10 devices
* Fix launching of XCode toolset in some circumstances

## 2.2.0, August 2016
* Initial support for launching on iOS 10 devices via XCode 8 beta. (@CoderBaron)
* Updated libimobiledevice to latest version. (@CoderBaron)
* Added native methods for getFloat/putFloat, getBoolean/putBoolean of sun.misc.Unsafe (@lew487)

## 2.1.0, May 2016
* Linenumbering via shadow frames, see [[How-To enable linenumbers in stacktraces?]]

## 2.0.0
* Initial release, based on the last RoboVM OSS release 1.8.0