### Use the Selendroid-Server

## Build a selendroid server for your app

The recommended way of building a selendroid-server for your app is to use the ruby gem:

		sudo gem install selendroid
		selendroid build pathToYour.apk

## Installing Selendroid

        adb install target/selendroid-server-0.1.apk

## Running Tests

After you have installed your app as well on the device the selendroid-server can be started:

        # Starting Android instrumentation
        adb shell am instrument -e main_activity 'org.openqa.selendroid.testapp.HomeScreenActivity' org.openqa.selendroid/org.openqa.selendroid.ServerInstrumentation
        # Activating port forwarding to port 8080
        adb forward tcp:8080 tcp:8080

**Important**: You must replace *org.openqa.selendroid.testapp.HomeScreenActivity* with the full path to your Android app main activity.

## Building Selendroid from scratch

For building Selendroid from scratch (mot needed for selendroid users) you have to follow the following steps:

        git clone https://github.com/DominikDary/selendroid.git
        cd selendroid/selendroid-server
        mvn install -Dandroid.renameInstrumentationTargetPackage=org.openqa.selendroid.testapp

**Important**: You must replace *org.openqa.selendroid.testapp* with the default package of your app.