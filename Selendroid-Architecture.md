Selendroid Architecture
=======================

Selendroid is based on the Android instrumentation framework, so therefor only testing one app is supported. Selendroid-server in combination with the application under test (aut) must be installed on the device in order to be able to run automated end-to-end tests.

![Selendroid Architecture](https://docs.google.com/drawings/d/10E3Fya3b5ejYxs7rQ6fro7dERMv1qnbOanu5Dy5V4m8/pub?w=872&h=454)

Selendroid Components
---------------------

* Application under test (aut.apk)
* selendroid-server (selendroid-server.apk)
* webdriver client bindings from the [selenium project](https://code.google.com/p/selenium/)
* your tests  

The application under test must not be modified that means that the default version that is build for manual testing can be used. The only limitation is that this must be signed with the same Android debug certificate that was used to build selendroid-server (If you need to re-sign your APK I recommend to use the [re-signer tool](http://www.troido.de/en/downloadslsmallgsoftware-a-driverslsmallg/files-download/1_0f7c0da1d4814335bd4142b87385e2ac) ). 

Selendroid-server is implemented as an Android test project. The provided [ruby gem](https://rubygems.org/gems/selendroid) contains a prebuild selendroid-server.apk and when running the command (after the gem was installed)

         selendroid build yourApp.apk

a customized selendroid-server.apk will be build that has the target package of the specified app (yourApp.apk).

## Building Selendroid from scratch

For building Selendroid from scratch (only needed for commiters!) you have to follow the following steps:

        git clone https://github.com/DominikDary/selendroid.git
        cd selendroid/selendroid-server
        mvn install -Dandroid.renameInstrumentationTargetPackage=org.openqa.selendroid.testapp

**Important**: You must replace *org.openqa.selendroid.testapp* with the default package of your app.