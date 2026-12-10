## Current master (2.3.28-SNAPSHOT) -- work in progress
## Current dev/3.0.0 (3.1.x-SNAPSHOT) -- work in progress

## 3.0.2, December, 2026
* fixed: [#912](https://github.com/MobiVM/robovm/issues/912) socket accept produces non blocking socket - [#913](https://github.com/MobiVM/robovm/pull/913)
* idea plugin: maintenance and compatibility with 2026.3 - [#916](https://github.com/MobiVM/robovm/pull/916)

## 3.0.1, November, 2026
* fixed: [3.0.1] can't listen on mDNS port anymore [#911](https://github.com/MobiVM/robovm/pull/911)
* fixed: [3.0.1] crash in BufferMarshalers uses old (LC4.4) Buffer.effectiveDirectAddress [#908](https://github.com/MobiVM/robovm/pull/908)
* fixed: [3.0.1-SNAPSHOT] [#905](https://github.com/MobiVM/robovm/issues/905) Crash using FileChannel.transferTo
* fixed: [3.0.0] VM native build when using Xcode27 [#896](https://github.com/MobiVM/robovm/pull/896)
* fixed: #884 [3.0.0] StructTimespec: tv_nsec value -350912000 is not in [0, 999999999] on some old devices [#892](https://github.com/MobiVM/robovm/pull/892)
* fixed: #883 [3.0.0] File.createTempFile doesn't work on ios device [#893](https://github.com/MobiVM/robovm/pull/893)
* CocoaTouch: ios27 bindings [#878](https://github.com/MobiVM/robovm/pull/878)
* fixed: Executor losing process output after exit [#886](https://github.com/MobiVM/robovm/pull/886)
* fixed: XCFramework macOS slices being ignored [#887](https://github.com/MobiVM/robovm/pull/887)
* fixed: #882 libimobiledevice: crashes when DeviceSupport is missing [#885](https://github.com/MobiVM/robovm/pull/885)
* force-loading static libraries from XCFrameworks [#888](https://github.com/MobiVM/robovm/pull/888)
* fixed: NegativeArraySizeException when NewStringUTF invoked with 4-byte UTF (for ex. emoji) [#889](https://github.com/MobiVM/robovm/pull/889)
* fixed: #880 xcode27: bring simulator to front doesn't work when launching app [#890](https://github.com/MobiVM/robovm/pull/890)
* fixed: #881 xcode27: devicectl mix both simulators and device in the output [#891](https://github.com/MobiVM/robovm/pull/891)
* Proguard: Add ability to configure classpathEntries from gradle [#634](https://github.com/MobiVM/robovm/pull/634)


## 2.3.27, November, 2026
* idea plugin: deployment folder changed from idea to com.mobidevelop.robovm.intellij + fixes [#861](https://github.com/MobiVM/robovm/pull/861)
* iOS 26.2 bindings [#864](https://github.com/MobiVM/robovm/pull/864)
* ios launcher: depoyment over wifi and device mirroring [#873](https://github.com/MobiVM/robovm/pull/873)
* CocoaTouch: ios27 bindings [#878](https://github.com/MobiVM/robovm/pull/878)
* fixed: Executor losing process output after exit [#886](https://github.com/MobiVM/robovm/pull/886)
* fixed: XCFramework macOS slices being ignored [#887](https://github.com/MobiVM/robovm/pull/887)
* fixed: #882 libimobiledevice: crashes when DeviceSupport is missing [#885](https://github.com/MobiVM/robovm/pull/885)
* force-loading static libraries from XCFrameworks [#888](https://github.com/MobiVM/robovm/pull/888)
* fixed: NegativeArraySizeException when NewStringUTF invoked with 4-byte UTF (for ex. emoji) [#889](https://github.com/MobiVM/robovm/pull/889)
* fixed: #880 xcode27: bring simulator to front doesn't work when launching app [#890](https://github.com/MobiVM/robovm/pull/890)
* fixed: #881 xcode27: devicectl mix both simulators and device in the output [#891](https://github.com/MobiVM/robovm/pull/891)
* fixed: VM native build when using Xcode27 [#894](https://github.com/MobiVM/robovm/pull/894)
* Proguard: Add ability to configure classpathEntries from gradle [#634](https://github.com/MobiVM/robovm/pull/634)


## 3.0.0, September, 2026
Experimental [RoboVMx 10.2.2.5](https://github.com/robovmx/robovmx/releases/tag/x2-libcore12-v10.2.2.5-20260806) on top of MobiVM 2.3.26.
Completely new Runtime based on Libcore12 with Java10/11 support. 
Also includes following changes:
* ios launcher: deployment over wifi and device mirroring - #874
 [PR874](https://github.com/MobiVM/robovm/pull/874)
* Idea plugin: run configuration -- allows to select Auto in device UDID section [PR869](https://github.com/MobiVM/robovm/pull/869)
* iOS 26.2 bindings [#864](https://github.com/MobiVM/robovm/pull/864)
* idea plugin: deployment folder changed from idea to com.mobidevelop.robovm.intellij + fixes [#861](https://github.com/MobiVM/robovm/pull/861)

## 2.3.26, August, 2026
* fixed: robovm build fails if project uses configuration cache [#866](https://github.com/MobiVM/robovm/pull/866)
* iOS App Without Storyboard template replaced with App with UIScene life-cycle to meet today requirements
[#852](https://github.com/MobiVM/robovm/pull/852)
* support for os/log [#828](https://github.com/MobiVM/robovm/pull/828)
* reduced number of warnings in build flow [#856](https://github.com/MobiVM/robovm/pull/856)
* idea plugin: removing RoboVM facet leftovers from ios module, when adding to ios-main [#857](https://github.com/MobiVM/robovm/pull/857)
* reduced javadocs footprint 243M -> 180M [#853](https://github.com/MobiVM/robovm/pull/853)
* @CustomClass: allowing dots in custom name, full class file name by default [#851](https://github.com/MobiVM/robovm/pull/851)
* added support to preload @CustomClass [#846](https://github.com/MobiVM/robovm/pull/846)
* idea plugin: maintenance, migration to platform plugin v2, fixes for crashes/failures due SDK missing
[#849](https://github.com/MobiVM/robovm/pull/849)
* fix: mirror os_log and NSLog messages to stderr when launching from robovm plugins [#845](https://github.com/MobiVM/robovm/pull/845)
* fixed: ObjC -- concurrency issues in heavy-duty environment [#821](https://github.com/MobiVM/robovm/pull/821)
* fixed: GC wrongly marks classes if Struct is not included into the build [#818](https://github.com/MobiVM/robovm/pull/818)
* fixed: shared libraries (dylibs) were not copied into binary [#829](https://github.com/MobiVM/robovm/pull/829)
* CocoaTouch: iOS 26 bindings [#820](https://github.com/MobiVM/robovm/pull/820)
* refactored: launchers. deployment for both old and new iOS devices [#837](https://github.com/MobiVM/robovm/pull/837)
* fixed: debugger crash on ios26, "Too many root sets" [#838](https://github.com/MobiVM/robovm/pull/838)

## 2.3.25, June, 2026
* support for launching on ios17+ devices [#830](https://github.com/MobiVM/robovm/pull/830)
* support for recent Intellij Idea/AndroidStudio [#835](https://github.com/MobiVM/robovm/pull/835), [836](https://github.com/MobiVM/robovm/pull/836)
* improvement: IdeaPlugin -- excluding "robovm-build" from content root [#839](https://github.com/MobiVM/robovm/pull/839)

## 2.3.24, November, 2025
* migrated to Central Sonatype release deployment [#807](https://github.com/MobiVM/robovm/issues/807), [#824](https://github.com/MobiVM/robovm/pull/824/files)
* fixed: [Idea plugin] RoboVM should compile with Runtime class path [#817](https://github.com/MobiVM/robovm/pull/817)
* reverted [#754](https://github.com/MobiVM/robovm/pull/754): as it breaks NSObject initialisation in specific cases [815](https://github.com/MobiVM/robovm/pull/815)
* fixed: debugger crash Cannot read the array length because "interfaces" is null [#816](https://github.com/MobiVM/robovm/pull/816)
* fixed: a crash when running remove debug  [#812](https://github.com/MobiVM/robovm/pull/812)
* armv7/32bit support is removed ! [#809](https://github.com/MobiVM/robovm/pull/809)
* massive Idea Plugin maintenance (RoboVM facet) [#808](https://github.com/MobiVM/robovm/pull/808)
* Gradle plugin: propagating gradle properties to config.properties [#794](https://github.com/MobiVM/robovm/pull/794)
* Interface Builder: maintenance to make it working in 2025 [#788](https://github.com/MobiVM/robovm/pull/788)
* Gradle plugin: allows to pass arguments when launching app [#789](https://github.com/MobiVM/robovm/pull/789) 
* simctl launch: switched to --console-pty to workaround 16Kb PIPE buffer limitation [#811](https://github.com/MobiVM/robovm/pull/811), fixed [798 ](https://github.com/MobiVM/robovm/issues/798)
* GC: number of Java+Native threads boost to 1024 (was 256) [#810](https://github.com/MobiVM/robovm/pull/810), fixes [#583](https://github.com/MobiVM/robovm/issues/583)
* Intellij tool window icon colors were updated, fixed [#608](https://github.com/MobiVM/robovm/issues/806)

## 2.3.23, February 2025
* Xcode 16 support [#797](https://github.com/MobiVM/robovm/pull/797)

## 2.3.22, September 2024
* Implement static hashcode functions for scalar types [PR791](https://github.com/MobiVM/robovm/pull/791)
* fixed: compilation failed due swift lib not found (libswiftXPC.dylib is not found in swift paths) [#783](https://github.com/MobiVM/robovm/pull/783)
* fixed: SSL session caching/reusing disabled to prevent memory corruption [#785](https://github.com/MobiVM/robovm/pull/785)
* fixed: ObjCClassNotFoundException when marshaling protocols implemented in pure Swift classes [PR784](https://github.com/MobiVM/robovm/pull/784)
* fixed: idea -- manual adding of RoboVM SDK from File/Project structure [PR781](https://github.com/MobiVM/robovm/pull/781)
* fixed: broken VM compilation of old code with recent clang-1500.3.9.4 [PR773](https://github.com/MobiVM/robovm/pull/773)
* fixed: gradle plugin failed to be deployed [PR780](https://github.com/MobiVM/robovm/pull/780)
* fixed: [#778](https://github.com/MobiVM/robovm/issues/778) Idea run dialog was not saving Sim details if no device is attached and selected in preferred device udid [PR779](https://github.com/MobiVM/robovm/pull/779)
Beta
* Support publishing Gradle plugin marker artifact [PR766](https://github.com/MobiVM/robovm/pull/766)
* Transforms unknown dynamic invoke into NoSuchMethodError [PR764](https://github.com/MobiVM/robovm/pull/764)

## 2.3.21, February 2024
* idea plugin: maintenance - 2024.1 eap support [PR769](https://github.com/MobiVM/robovm/pull/769)
* fixed: idea run configuration -- preferred simulator type was not working [PR768](https://github.com/MobiVM/robovm/pull/768)
* iOS 17 bindings [PR758](https://github.com/MobiVM/robovm/pull/758)
* Run config enhancements - validation and error checks [PR761](https://github.com/MobiVM/robovm/pull/761)
* fixed: idea 2023.3 -- missing RoboVM menu [PR762](https://github.com/MobiVM/robovm/pull/762)
* fixed: device deployment -- fails to pick exact device if multiple is connected [PR759](https://github.com/MobiVM/robovm/pull/759)
* fixed: ObjCProtocol to NSObject promoter in case of private classes  and multiple constructors [PR753](https://github.com/MobiVM/robovm/pull/753) 
* workaround: idea debugger doesn't stop in Inner classes that extends from ObjCObject [PR754](https://github.com/MobiVM/robovm/pull/754) 

## 2.3.20, September 2023
* improvement: Class InvocationTargetException add throawable cause [PR741](https://github.com/MobiVM/robovm/pull/741)
* fixed: Gradle plugin breaks Android build [issue 740](https://github.com/MobiVM/robovm/issues/740)
* fixed: strict rules for elements in lists inside robovm.xml [PR730](https://github.com/MobiVM/robovm/pull/730)
* fixed 744: delete existing IPA when packaging new one [PR745](https://github.com/MobiVM/robovm/pull/745)
* fixed: libgdx/7212 -- crash when getting value by pointer, affected by GC [PR743](https://github.com/MobiVM/robovm/pull/743)
* fixed: ByteBuffer (Java9) dessugaring removed and replaced with missing Java code [PR728](https://github.com/MobiVM/robovm/pull/728)
* fixed: support for support JEP181(java11) [PR725](https://github.com/MobiVM/robovm/pull/725)
* fixed: #608 NSAttributedString causes crash on next GC [PR724](https://github.com/MobiVM/robovm/pull/724)
* `libmobiledevice` -- better logic to provide retry cycles if device is not ready [PR726](https://github.com/MobiVM/robovm/pull/726) 
* fixed: `xcFramework` are now merged from robo-pods `robovm.xml` [PR727](https://github.com/MobiVM/robovm/pull/727)
* `actool`: support for `alt-icon` and other options [PR718](https://github.com/MobiVM/robovm/pull/718)
* support for `iOS Simulator` `os.name` property [PR719](https://github.com/MobiVM/robovm/pull/719)
* putDouble/gettDouble in Unsafe [PR715](https://github.com/MobiVM/robovm/pull/715)
* support for building using Java 19 [PR 709](https://github.com/MobiVM/robovm/pull/709)
* robovm.xml -- support for custom linker flags [PR 714](https://github.com/MobiVM/robovm/pull/714)
* Gradle plugin -- better error messages [PR 707](https://github.com/MobiVM/robovm/pull/707)
* CocoaTouch bindings 16.2 [PR 703](https://github.com/MobiVM/robovm/pull/703)

## 2.3.19, March 2023
* changes to support Xcode14 and Idea2023.1
* added limited support for JEP181 Nestbased access control [PR 653](https://github.com/MobiVM/robovm/pull/653)
* iOS 16 Bindings [PR 685](https://github.com/MobiVM/robovm/pull/685)
* fixed: [#684](https://github.com/MobiVM/robovm/issues/684) -- crash on GC when releasing object that fails to init [PR 686](https://github.com/MobiVM/robovm/pull/686)
* added over network deployment [PR 696](https://github.com/MobiVM/robovm/pull/696)
* support for ios-x86 arch was dropped [PR 695](https://github.com/MobiVM/robovm/pull/695)
* support for XCFrameworks [PR 694](https://github.com/MobiVM/robovm/pull/694)
* fixed: de-sugared ByteBuffer (java9) calls are not visible at second compilation session [PR 668](https://github.com/MobiVM/robovm/pull/668)
* fixed [#673](https://github.com/MobiVM/robovm/issues/673) [PR 675](https://github.com/MobiVM/robovm/pull/675)
* fixed [#682](https://github.com/MobiVM/robovm/issues/682): Subscription APIs mix NSObjectProtocol and NSObject [PR 683](https://github.com/MobiVM/robovm/pull/683)
* fixed: [#679](https://github.com/MobiVM/robovm/issues/679) -- NPE when opening IB/Xcode [PR680](https://github.com/MobiVM/robovm/pull/680)
* fixed: annotations are broken on 32 bit targets in 2.3.18 [PR 676](https://github.com/MobiVM/robovm/pull/676)
* embedding Symbols into IPA to allow crashes from iTunes connect to be symbolicated [PR 674](https://github.com/MobiVM/robovm/pull/674)
* fixed: support for classes compiled with Java18 (JDK-8272564) [PR 672](https://github.com/MobiVM/robovm/pull/672)
* fixed: in case of simulator, embedded frameworks/dylibs were stripped for not required arches [PR 671](https://github.com/MobiVM/robovm/pull/671)
* fixed: [#669](https://github.com/MobiVM/robovm/issues/669) Swift libraries not copied by default on 2.3.18 [PR 670](https://github.com/MobiVM/robovm/pull/670)
* fixed: [#665](https://github.com/MobiVM/robovm/issues/665) NSNull does not implement CAAction [PR 666](https://github.com/MobiVM/robovm/pull/666)

## 2.3.18, July 2022
*  fix for broken 2.3.17 build

## 2.3.17, July 2022 -- **RELEASE BROKEN** [details on gitter](https://gitter.im/MobiVM/robovm?at=62c46caf9f73251a2cdb3ee7)
* Fixed: swiftSupport was picking iphoneos for m1 arm simulator and failed to link [PR 661](https://github.com/MobiVM/robovm/pull/661)
* Fixed: crashing sideloaded app on m1 (fix for #659) [PR 660](https://github.com/MobiVM/robovm/pull/660)
* fixed: IDEA missing OK button in directory picker [PR 663](https://github.com/MobiVM/robovm/pull/663)
* Memory usage optimization [PR 650](https://github.com/MobiVM/robovm/pull/650) [PR 651](https://github.com/MobiVM/robovm/pull/651)
* Fix for ld: unaligned pointer(s) for architecture arm64 [PR 639](https://github.com/MobiVM/robovm/pull/639)
* Fixed: rvmCreateVM SIGABRT during concurrent class load [PR648](https://github.com/MobiVM/robovm/pull/648)
* Fixed: debugger - crash if method/field contains non ansi characters in name [PR647](https://github.com/MobiVM/robovm/pull/647)
* Fixed #641: java.lang.IllegalAccessError: Attempt to access protected method from Lambda [PR646](https://github.com/MobiVM/robovm/pull/646)
* Debugger: added support for chained fixup [PR645](https://github.com/MobiVM/robovm/pull/645)
* Fixed: TimeoutException $classname.finalize() timed out after 10 seconds [PR643](https://github.com/MobiVM/robovm/pull/643)
* Fixed: missing simulator arch in Idea picker [PR642](https://github.com/MobiVM/robovm/pull/642)
* New: ios15.4 bindings [PR635](https://github.com/MobiVM/robovm/pull/635)
* Changes: to `swiftSupport` configuration parameter [PR638](https://github.com/MobiVM/robovm/pull/638)
* Changes: Debugger -- can suspend any thread [PR628](https://github.com/MobiVM/robovm/pull/628)

## 2.3.16, Apr 2022
* Fixed: 'duplicate symbol xxx.spfpoffset' in debug build when using GoogleMobileAds pod [PR626](https://github.com/MobiVM/robovm/pull/626)
* Framework target: can produce XCFramework, can produce m1 simulator slice [PR624](https://github.com/MobiVM/robovm/pull/623)
* Fixed: missing bitcode in VM libs (introduced by m1 support changes) [PR624](https://github.com/MobiVM/robovm/pull/624)
* Fixed [#621](https://github.com/MobiVM/robovm/issues/621) -- hang of SKStoreReviewController.requestReview  by [PR615](https://github.com/MobiVM/robovm/pull/622). **WARNING**: window is to be retained in user code now !!!
* ByteBuffer J9 API desugaring [PR615](https://github.com/MobiVM/robovm/pull/615)
* ios15 binding [PR613](https://github.com/MobiVM/robovm/pull/613)

## 2.3.15, Jan 2022
* Native M1 support [PR586](https://github.com/MobiVM/robovm/pull/586)
* Java 9 String concatenation (thx CoderBaron) [PR558](https://github.com/MobiVM/robovm/pull/558)
* More Gradle7 related fixes [PR598](https://github.com/MobiVM/robovm/pull/598)
* Aggresive TreeShaker fixes [PR589](https://github.com/MobiVM/robovm/pull/589)
* <lib> parameter is qualified similar to Framework path (XCFramework related) [PR614](https://github.com/MobiVM/robovm/pull/614)
* debugger related fixes [PR603](https://github.com/MobiVM/robovm/pull/603)
* other fixes and improvements: [#607](https://github.com/MobiVM/robovm/pull/607), [#606](https://github.com/MobiVM/robovm/pull/606), [#547](https://github.com/MobiVM/robovm/pull/547), [#588](https://github.com/MobiVM/robovm/pull/588), [#596](https://github.com/MobiVM/robovm/pull/596), [#599](https://github.com/MobiVM/robovm/pull/599)

## 2.3.14, May 2021
* iOS 14.5 bindings [PR575](https://github.com/MobiVM/robovm/pull/575)
* Gradle7 compatibility [PR590](https://github.com/MobiVM/robovm/pull/590)
* other minor and compatibility fixes

## 2.3.13, May 2021
* fixed: NumberFormatException when compiling 1.4/1.5 kotlin code for Debugger [PR581](https://github.com/MobiVM/robovm/pull/581)
* changed: the way how dynamic libraries appears at linker command line [PR580](https://github.com/MobiVM/robovm/pull/580)
* fixed #561: reverted binding of structs with flexible array members [PR565](https://github.com/MobiVM/robovm/pull/565)
* fixed: GlobalValueEnumeration crash #567 [PR571](https://github.com/MobiVM/robovm/pull/571)
* reworked way swift dependencies are picked up [PR552](https://github.com/MobiVM/robovm/pull/552)
* Idea plugin maintenance: support for 2021.1 EAP [PR570](https://github.com/MobiVM/robovm/pull/570) 
* fix for #557. merged several CryptoLib/OpenSSL fixes [PR564](https://github.com/MobiVM/robovm/pull/564)  
* fix for: ClassCastException - passing java Interface implementation as ObjC protocol [PR563](https://github.com/MobiVM/robovm/pull/563)  
* hot fix for CompilerException while compiling UIKey.keyCode [PR553](https://github.com/MobiVM/robovm/pull/553)  
* CocoaTouch 14.3 and fixes [PR551](https://github.com/MobiVM/robovm/pull/551)
* fixed: @ByVal is not working for GlobalValues/Struct getters [PR550](https://github.com/MobiVM/robovm/pull/550)
* fixed #542: Dagger with Kotlin, IDE IPA Creation Problem [PR549](https://github.com/MobiVM/robovm/pull/549) 

## 2.3.12, December 2020
* iOS14.2 bindings [PR540](https://github.com/MobiVM/robovm/pull/540)
* Fixed: keep a bit of debug info to have better crash logs(native stack traces) [PR524](https://github.com/MobiVM/robovm/pull/524)
* Fixed: RamDiskTools - various fixes to make them usable [PR525](https://github.com/MobiVM/robovm/pull/525)
* Fixed: console target failed to run under debugger [PR526](https://github.com/MobiVM/robovm/pull/526)
* fixed: support for multiple xcassets [PR528](https://github.com/MobiVM/robovm/pull/528)
* iOS14 bindings [PR515](https://github.com/MobiVM/robovm/pull/515)
* support for entitlements for Simulator target [PR535](https://github.com/MobiVM/robovm/pull/535) 

## 2.3.11, October 2020
* fixed: ios14 device session hang (restart didn't work) [PR520](https://github.com/MobiVM/robovm/pull/520)   
* fixed: debugger session hang if class was loaded during stepping [PR521](https://github.com/MobiVM/robovm/pull/521)  

## 2.3.10, September 2020
* support for iOS14 devices
* build system updated to work on recent JDK versions (was working only on JDK8)
* iOS13.6 bindings
* compiler: generic class arguments and @Block parameters [pr419](https://github.com/MobiVM/robovm/pull/419)
* compiler: support for non-static @Bridge method in enums classes [pr420](https://github.com/MobiVM/robovm/pull/420)
* compiler: support for @Block member in structs [pr421](https://github.com/MobiVM/robovm/pull/421)
* fixed: compilation failed on @Bridge annotate covariant return synthetic method [pr422](https://github.com/MobiVM/robovm/pull/422)
* Support for Struct.offsetOf in structs [pr431](https://github.com/MobiVM/robovm/pull/431)
* workaround for missing objc classes(ObjCClassNotFoundException) [pr442](https://github.com/MobiVM/robovm/pull/442)
* added: experimental and formal bitcode support, [pr443](https://github.com/MobiVM/robovm/pull/442)
* fixed: `error code -34018` when using Security API on simulator: [pr447](https://github.com/MobiVM/robovm/pull/447)
* idea: fixed: annoying Android gradle faced [#242](https://github.com/MobiVM/robovm/issues/242)
* idea: migrated to gradle build system
* idea: "no Xcode dialog" is not blocking anymore [pr434](https://github.com/MobiVM/robovm/pull/434)
* idea: disabled `generate separate IDEA module per source set` [pr449](https://github.com/MobiVM/robovm/pull/449)
* debugger: various crash fixes (more stable now)
* added: workaround to support static libraries that use swift [pr474](https://github.com/MobiVM/robovm/pull/474)
* added: frameworkPath/extensionPath can be qualified (temporal support for xcframeworks) [pr484](https://github.com/MobiVM/robovm/pull/483)
* fixed: OOM on class with huge number of fields [pr485](https://github.com/MobiVM/robovm/pull/485)
* new icons for Idea plugin !

## 2.3.9, March 2020
* fixed: missing iOS 13.3 simulators/reworked enumeration [PR436](https://github.com/MobiVM/robovm/pull/436)
* Fixes min OS version checks and removes hardcoded values [PR463](https://github.com/MobiVM/robovm/pull/463)

## 2.3.8, November 2019
* fixed: [#408](https://github.com/MobiVM/robovm/issues/408) Cannot compile AUMIDIEvent;
* fixed: [#414](https://github.com/MobiVM/robovm/issues/414) Deployment to ios13 device, updated libimobiledevice lib's bindings;
* fixed: swiched to `simctl` to support Xcode11 simulator [PR#410](https://github.com/MobiVM/robovm/pull/410);
* improvement: kotlin improvements: debugger and compilation [PR#349](https://github.com/MobiVM/robovm/pull/349)
* fixed: [#387](https://github.com/MobiVM/robovm/issues/387) CGBitmapContext.create fails on real device for big sizes;
* added: support for packed structures [PR#378](https://github.com/MobiVM/robovm/pull/378);
* fixed: Broken enum marshallers cleanup [PR#377](https://github.com/MobiVM/robovm/pull/377);
* fixed: Debugger crashed when native thread exited while paused on breakpoint [PR#384](https://github.com/MobiVM/robovm/pull/384);

## 2.3.7, June 2019
* fixed parsing of broken provisioning profile (not crashing plugin now)
* fixed [Application crashes with signal 31 when closing sockets #364](https://github.com/MobiVM/robovm/issues/364)
* arm64 is default arch for gradle plugin 
* iOS 12.2 bindings 
* fixed invalid marshallers on ValueEnums in CocoaTouch bindings[issue 374](https://github.com/MobiVM/robovm/issues/374), [PR375](https://github.com/MobiVM/robovm/pull/375)

## 2.3.6, March 2019
* IBAction additional argument type ([PR323](https://github.com/MobiVM/robovm/pull/323))
* iOS 12 and 12.1 bindings (@dkimitsa) ([PR335](https://github.com/MobiVM/robovm/pull/335))
* Optional smartSkipRebuild option for faster compilation (@dthommes) ([PR334](https://github.com/MobiVM/robovm/pull/334)):  For an extensive application with about 7000 classes, restarting the app without changes can now be done in 14 instead of 39 seconds.
* Fix AR bindings by introducing Vector Structs (@dkimitsa) ([PR339](https://github.com/MobiVM/robovm/pull/339)). Details in a [blogpost by dkimitsa](https://dkimitsa.github.io/2018/12/11/vector-data-types/)
* Fix IPA submission for XCode 10.1, strip not used archs (@dkimitsa) ([PR340](https://github.com/MobiVM/robovm/pull/340))
* Fix IPA submission when including static libraries that require Swift (@dkimitsa) ([PR346](https://github.com/MobiVM/robovm/pull/346))
* Fixed Signal handling for crash frameworks [#352](https://github.com/MobiVM/robovm/issues/352) (@dkimitsa)
* Fixed simulator list for XCode 10.2 [#365](https://github.com/MobiVM/robovm/issues/365) (@dkimitsa)
* Fixed interface builder localization issues [#354](https://github.com/MobiVM/robovm/issues/354) (@dkimitsa)
* Fixed exception when provisioning profile contains corrupted file [#360](https://github.com/MobiVM/robovm/pull/360) (@dkimitsa)
* Fixed crash when closing sockets [#364](https://github.com/MobiVM/robovm/issues/364) (@dkimitsa)
* Fixed wrong marshaller [#373](https://github.com/MobiVM/robovm/issues/373)

## 2.3.5, September 2018
* Fixed IDEA plugin classpaths for alternative JVM languages, (@clydebarrow) ([PR316](https://github.com/MobiVM/robovm/pull/316))
* Fixed eclipse debugging by downgrading JDWP Version to 1.5 (@dkimitsa) ([PR309](https://github.com/MobiVM/robovm/pull/309))
* Fixed auto-identity pick-up (auto for identity, auto for profile) (@dkimitsa) ([PR310](https://github.com/MobiVM/robovm/pull/310))
* Fixed GC thread handling for iOS 12 [#317](https://github.com/MobiVM/robovm/issues/317) (@dkimitsa)

## 2.3.4, June 2018, detailed infos on [@dkimitsa's blog](https://dkimitsa.github.io/2018/06/21/robovm-2-3-4-released-whats-new/)

* Features
    - Added support for 'App Extensions': still can't create one with RoboVM but allows to use existing one ([PR255](https://github.com/MobiVM/robovm/pull/255))
    - Framework target was improved that allows writing framework out of box without need of native coding ([PR253](https://github.com/MobiVM/robovm/pull/253))
    - regenerated embedded icu51.dat to fix crashes on several locales ([PR227](https://github.com/MobiVM/robovm/pull/227))
    - Enabling Maven debug options ([#254](https://github.com/MobiVM/robovm/issues/254), [PR258](https://github.com/MobiVM/robovm/pull/258))
    - iOS 11.3 ([PR280](https://github.com/MobiVM/robovm/pull/280)) and iOS 11.4 ([PR299](https://github.com/MobiVM/robovm/pull/299)) bindings
    - Resurrect junit support ([PR281](https://github.com/MobiVM/robovm/pull/281))
    - Gradle plugin maintainance: support for debugger, dependency to build, clean cache etc ([PR292](https://github.com/MobiVM/robovm/pull/292))

* Bugfixes
    - CBAdvertisementData cannot be instantiated ([#224](https://github.com/MobiVM/robovm/issues/224))
    - RoboVM doesn't strips all simulator archs from dynamic framework which causes ITMS-90087 during submission ([#228](https://github.com/MobiVM/robovm/issues/228), [PR229](https://github.com/MobiVM/robovm/pull/229))
    - IB integrator generates wrong class name for empty @CustomClass, doesn't support structs in IBInspectable ([#230](https://github.com/MobiVM/robovm/issues/230), [PR231](https://github.com/MobiVM/robovm/pull/231))
    - Debugger: fixed debugger crash when resolving stack variables on arm64 ([#239](https://github.com/MobiVM/robovm/issues/239), [PR240](https://github.com/MobiVM/robovm/pull/240))
    - RoboVM doesn't copie all swift libraries ([#244](https://github.com/MobiVM/robovm/issues/244), [PR245](https://github.com/MobiVM/robovm/pull/245))
    - InterfaceBuilderClassesPlugin complains on missing classes in xib but they are not ([#246](https://github.com/MobiVM/robovm/issues/246), [PR247](https://github.com/MobiVM/robovm/pull/247))
    - Debugger hangs when evaluating native objects that has no corresponding Java class loaded ([PR256](https://github.com/MobiVM/robovm/pull/256))
    - Debugger - broken step over and crashed when using lambda ([PR257](https://github.com/MobiVM/robovm/pull/257))
    - RoboVM + IDEA: wrong simulator version is launched than selected in run configuration ([#262](https://github.com/MobiVM/robovm/issues/262), [PR263](https://github.com/MobiVM/robovm/pull/263))
    - Added flush as Unhandled exception will not be directed to NSLog otherwise ([PR267](https://github.com/MobiVM/robovm/pull/267))
    - Gradle: Unable to start 12.5 inch iPad simulator ([#233](https://github.com/MobiVM/robovm/issues/233), [PR273](https://github.com/MobiVM/robovm/pull/273))
    - dSYM generation heavily delayed on XCode 9.3 ([#279](https://github.com/MobiVM/robovm/issues/279), [PR282](https://github.com/MobiVM/robovm/pull/282))
    - IDEA: Install failure disables run button ([#285](https://github.com/MobiVM/robovm/issues/285), [PR289](https://github.com/MobiVM/robovm/pull/289))
    - Signing app ext and frameworks for Simulator: Apps won't run on simulator if embedded frameworks are present ([#286] (https://github.com/MobiVM/robovm/issues/286), [PR289](https://github.com/MobiVM/robovm/pull/289))
    - Fixed code sign auto signature/provisioning profile pickup ([PR293](https://github.com/MobiVM/robovm/pull/293))
    - RoboVM compiler crashes with Kotlin modules when compiling for debug ([#295](https://github.com/MobiVM/robovm/issues/295), [PR296](https://github.com/MobiVM/robovm/pull/296))
    - fixed issue when breakpoints were not working in kotlin ([PR297](https://github.com/MobiVM/robovm/pull/297))
    - Fix for "WARNING ITMS-90725: "SDK Version Issue" ([#302](https://github.com/MobiVM/robovm/issues/302), [PR301](https://github.com/MobiVM/robovm/pull/301))
    - TLSv1.2 handshake fixed ([#306](https://github.com/MobiVM/robovm/issues/306), [PR308](https://github.com/MobiVM/robovm/pull/308))


## 2.3.3, October 2017
* **iOS 11 & xCode 9** support (already published in Snapshot) @dkimitsa, @stickyd
* **Debugging support for eclipse** thanks to the great work of @dkimitsa
* Make manually installed simulator runtimes availabla @keesvandieren

## 2.3.2, August 2017
* **Debugging support for IDEA** thanks to the great work of @dkimitsa
* Debugging support for Eclipse, see https://github.com/MobiVM/robovm/issues/171 
* Thread.setPriority() implemented (@stickyd)
* Updated Gradle plugin for compatibility with Gradle 4.0
* Gradle: select multiple connected devices by UDID (@dthommes) For our extensive application with about 7000 classes, restarting the app without changes can now be done in 14 instead of 39 seconds.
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