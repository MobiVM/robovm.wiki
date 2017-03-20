## Status and Plans
Currently the debugger is in development stage, but not usable for everyday development yet. Currently a console only debugger is present.
Check out the console_debugger branch https://github.com/MobiDevelop/robovm/tree/console_debugger for the latest version.

The compiler portion of the debugger is currently in the ShadowFramesPlugin. This is for historic reasons, because initially those should be used for debugging.

Java Compiler Plugin:
https://github.com/MobiDevelop/robovm/blob/master/compiler/compiler/src/main/java/org/robovm/compiler/plugin/shadowframe/ShadowFramePlugin.java

## Overview

For all addresses of stack-variables a global array is created for every method. This global array contains the address of every stack variable. The address is updated every time the address of the stack variable is changed in LLVM IR.  

RoboVM comes with a Soft-Debugger which is responsible for debugging and breaking the execution of an app. The Soft-Debugger is implemented in hooks.c
https://github.com/MobiDevelop/robovm/blob/master/compiler/vm/core/src/hooks.c

Via the Soft-Debugger it's possible to read the values of the stack variables through reading the memory addresses of the global array. The base address of the global array is extracted via parsing the binary.

**The current console debugger implementation only works in eclipse for console projects.** It reads eclipse breakpoints at the start of the program, and halts if a breakpoint is hit. All interaction is done via CLI in the eclipse console view. Resuming is currently not supported ;-)

hooks.c implements it's own debugging protocol, on top of which a JDWP debugger has to be implemented.

## Current Status
There is a separate branch console_debugger in which the work takes place. Current focus is in implementing a simple console debugger.

- [x] Connect to soft debugger
- [x] Handshake
- [x] Setting breakpoints
- [x] Getting addresses of stack variables
- [x] Reading stack variables (unstable)
- [ ] Reading instance variables
- [ ] Reading global variables
- [ ] Resuming breakpoints
- [ ] Debug stepping
- [ ] Runtime method calls
- [ ] Runtime new instances, etc.
- [ ] JDWP Server for IDE integration

## How-To help
* Checkout console_debugger branch, give it a spin and test it
* Make reading of stack variables better, implement resuming or other missing parts
* Try to get the debugger working with real devices or the simulator
* Implement a stub JDWP debugging server
* Implement a stub debugging component which interacts with the running RoboVM application
