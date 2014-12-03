## How to run performance tests

### Basic rules

* Never run the tests on a Simulator and/or Emulator. Always use real devices
* The older the device the better
* Never run the tests in __DEBUG__ mode. Always use __RELEASE__ mode
* Double check that __RELEASE__ mode is using all the possible optimizations for the C++ code

Devices are multitasking, and many tasks are run in the background and those tasks
could affect the performance. In order to minimize that do:

* Turn Airplane mode ON
* Disable Wifi
* Disable Bluetooth
* Kill all running tasks / applications


### Logging

* Performance Tests must be run before releasing an stable version
* The results must be logged in this [spreadsheet](1)
* In order to know the performance of the new release, a comparison must be done with the
previous versions. The comparison must try to use the same testing environment. As an example:
   * Same devices (MUST)
   * Same device operating system (SHOULD)
   * Same compiler and toolchain (DESIRABLE)

Starting from Cocos2d-x v3.3, the "auto run" feature of Sprite Performance Tests logs
in the console the output of the tests. This output can be copy & pasted into the
[spreadsheet](1)



[1]: https://docs.google.com/a/us.chukong-inc.com/spreadsheets/d/1XolpgYfoWszA2rxnVRCAVS7ILAGiV049o5mpL29cwLs/edit#gid=1561044615
