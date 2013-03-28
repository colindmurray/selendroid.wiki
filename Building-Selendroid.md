**IMPORTANT: A normal selendroid user does not need to follow this steps, the selendroid gem is doing this for you.**

## Building Selendroid from scratch

For building Selendroid from scratch (only needed for commiters!) you have to follow the following steps:

        git clone https://github.com/DominikDary/selendroid.git
        cd selendroid/selendroid-server
        mvn install -Dandroid.renameInstrumentationTargetPackage=org.openqa.selendroid.testapp

**Important**: You must replace *org.openqa.selendroid.testapp* with the *default package* of your app.

If you want to run the selendroid server:

		# install the selendroid server: 
                adb install -r target/selendroid-server-0.3.apk
		# start the selendroid server: 
		adb shell am instrument -e main_activity 'org.openqa.selendroid.testapp.HomeScreenActivity' org.openqa.selendroid/org.openqa.selendroid.ServerInstrumentation
		# replace 'org.openqa.selendroid.testapp.HomeScreenActivity' with your app's 'main activity'.
		# activate port forwarding.
		adb forward tcp:8080 tcp:8080