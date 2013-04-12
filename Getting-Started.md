### Use the Selendroid-Server

## Build a selendroid server for your app

The recommended way of building a selendroid-server for your app is to use the ruby gem:

		sudo gem install selendroid
		selendroid build-and-start pathToYour.apk

## Running Tests

Now you are able to run the test.

## Manual Installation

Install the apks first:

        adb install -r yourApp.apk
        adb install -r selendroid-server-X.X.X.apk

After you have installed your app as well on the device the selendroid-server can be started:

        # Starting Android instrumentation
        adb shell am instrument -e main_activity 'org.openqa.selendroid.testapp.HomeScreenActivity' org.openqa.selendroid/org.openqa.selendroid.ServerInstrumentation
        # Activating port forwarding to port 8080
        adb forward tcp:8080 tcp:8080

**Important**: You must replace *org.openqa.selendroid.testapp.HomeScreenActivity* with the full path to your Android app main activity.

