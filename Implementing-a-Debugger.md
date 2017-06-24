## Status and Plans
@dkimitsa is leading the effort to implement a debugger for RoboVM. He's building it upon the original RoboVM soft-debugger. It should bring back full debugging support to RoboVM. ~~Currently all the work is done in his fork in the debugger branch https://github.com/dkimitsa/robovm/tree/debugger~~ 

**Update:** The branch has been merged into master, a snapshot will be built soon. Eclipse implementation is currently lacking, if you want to help take a look at issue https://github.com/MobiDevelop/robovm/issues/171

## Pre-Release Download
Currently there is a pre-release build for IDEA available for download 
https://goo.gl/LkqBwd

## Changelog 2017-06-24
* Merged into master
* Initial work for getting Eclipse debugging support

## Changelog 2017-05-22

* hooks infrastructure was modified to disable breakpoints while stack is unwinding or vm method is called from debugger as this caused app to crash ( @dthommes )
* fixed bugs while modifying stack frame variables
* implemented missing parts that allows to create runtime classes (actually arrays) while assigning these new instances to stack frame variables

## Changelog 2017-05-18
* major change: I've forked SOOT and had shitty time with it to get proper local variable resolution. it is kind of working now. but this affected jimple code generation, so there could be issues but I didn't face any on production size project
* fixes crash if putting breakpoint at very start of the method
* fixed crash for thread subclasses instance resolutions
* there is fix for fixed #115 by removing any reference to android sdk.
* have fixed issues with recent idea when creating new grade project -- there was error that this location already used for gradle. also it was creating multiple modules per project

## Changelog 2017-04-28
* first working version! it is limited to x86 (32 bit) simulator only, doesn't work with device yet, not tested on 64bit simulator

For the latest updates and info head over to the RoboVM Gitter channel: https://gitter.im/MobiDevelop/robovm


