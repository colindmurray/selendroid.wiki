Selendroid Architecture
=======================

Selendroid is based on the Android instrumentation framework, so therefor only testing one app is supported. Selendroid-server in combination with the application under test (aut) must be installed on the device in order to be able to run automated end-to-end tests.

![Selendroid Architecture](https://docs.google.com/drawings/d/10E3Fya3b5ejYxs7rQ6fro7dERMv1qnbOanu5Dy5V4m8/pub?w=960&h=720)


Selendroid-server is implemented as an Android test project. The provided [ruby gem](https://rubygems.org/gems/selendroid) contains a prebuild selendroid-server.apk and when running the command (after the gem was installed)

         selendroid build yourApp.apk

a customized selendroid-server.apk will be build that has the target package of the specified app (yourApp.apk).


