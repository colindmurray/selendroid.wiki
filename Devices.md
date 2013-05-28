Selendroid supports testing on Hardware devices as well as using Android emulators. 

### Using Emulators

Selendroid is only able to start and stop Android Virtual Devices (Avd) that already exist. After an emulator has been created, it is recommended to do the first start manually to verify everything works fine. When creating avds please read the following configuration recommondations:

* Use whenever possible the Intel x86 ABI
* Install [Intel x86 Emulator Accelerator](http://software.intel.com/en-us/articles/installation-instructions-for-intel-hardware-accelerated-execution-manager-microsoft) on Mac and Windows and use KVM on Linux to enable hardware acceleration to massivly speed up the Emulator
* Use at least 1024MB of RAM per emulator
* Use at least 32MB of VM Heap per emulator
* Use the Host GPU. If after the first start of the emulator only a black screen is displayed, please deactivate this option.
* The number of emulators you can in parallel per machine depends heavily on the hardware of the machine you use.


### Using Hardware Devices

* Please make sure the device has no screen lock configured.
* Devices must be plugged in via USB to the computer selendroid-standalone component is running on.