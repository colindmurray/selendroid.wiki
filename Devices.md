Selendroid supports testing on Hardware devices as well as using Android emulators. 

### Using Emulators

* Use whenever possible the Intel x86 ABI
* Install [Intel x86 Emulator Accelerator](http://software.intel.com/en-us/articles/installation-instructions-for-intel-hardware-accelerated-execution-manager-microsoft) on Mac and Windows and use KVM on Linux to enable hardware acceleration to massivly speed up the Emulator
* Use at least 1024MB of RAM per emulator
* Use at least 32MB of VM Heap per emulator
* Use the Host GPU
* The number of emulators you can in parallel per machine depends heavily on the hardware of the machine you use.
* I personally don't use the snapshot feature.


### Using Hardware Devices

* Please make sure the device has no screen lock configured.
* Devices must be plugged in via USB to the computer selendroid-standalone component is running on.