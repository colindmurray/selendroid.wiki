### Use the Selendroid-Server

For using Selendroid you have to follow the following steps.

## Building Selendroid

        git clone https://github.com/DominikDary/selendroid.git
        cd selendroid
        mvn install -Dandroid.renameInstrumentationTargetPackage=org.openqa.selendroid.testapp

**Important**: You must replace *org.openqa.selendroid.testapp* with the default package of your app.

## Installing Selendroid

        adb install target/selendroid-server-0.1.apk

## Running Tests

After you have installed your app as well on the device the selendroid-server can be started:

        # starting Android instrumentation
        adb shell am instrument -e main_activity 'org.openqa.selendroid.testapp.HomeScreenActivity' org.openqa.selendroid/org.openqa.selendroid.ServerInstrumentation
        echo 'Activating port forwarding to port 8080'
        adb forward tcp:8080 tcp:8080

**Important**: You must replace *org.openqa.selendroid.testapp.HomeScreenActivity* with the full path to your Android app main activity.