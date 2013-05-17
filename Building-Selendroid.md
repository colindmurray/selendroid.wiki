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
		adb shell am instrument -e main_activity 'org.openqa.selendroid.testapp.HomeScreenActivity' org.openqa.selendroid/.ServerInstrumentation
		# replace 'org.openqa.selendroid.testapp.HomeScreenActivity' with your app's 'main activity'.
		# activate port forwarding.
		adb forward tcp:8080 tcp:8080

If you see errors like this (while installing or running):

		Failure [INSTALL_PARSE_FAILED_INCONSISTENT_CERTIFICATES]

This means selendroid-server app and the app under tests have been signed with different certificates. Selendroid server is by default signed with the debug certificate of the machine where it was build. For re-signing the app under test you can use the [re-sign tool](http://www.troido.de/re-sign.jar), which is available under the Apachae 2 Licence.

## Testing Selendroid itself

To test selendroid there is a [special app](https://github.com/DominikDary/selendroid/tree/master/selendroid-test-app) that we use to verify that everything is working as expected. The end-to-end tests for this application are called large tests are are located [here](https://github.com/DominikDary/selendroid/tree/master/selendroid-test-app/src/test/java/org/openqa/selendroid).

### The main tests for verifying selendroid are:

* ElementFindingTest
* ChildElementFindingTest
* ElementInteractionTests

Selendroid's native focused tests are located [here](https://github.com/DominikDary/selendroid/tree/master/selendroid-test-app/src/test/java/org/openqa/selendroid/nativetests) where as the hybrid (web view) focused test are located [here](https://github.com/DominikDary/selendroid/tree/master/selendroid-test-app/src/test/java/org/openqa/selendroid/webviewdrivertests).

### Testing selendroid requires following steps:

* clone the project
* build it via `mvn clean install`
* install the server via `adb install -r selendroid-server/target/selendroid-server-0.3.apk`
* install the server via `adb install -r selendroid-test-app/target/selendroid-test-app-0.3.apk`
* `./selendroid-server/start-server.sh`
* `cd selendroid-test-app`
* `mvn clean install -DskipTests=false`
* drink a coffee and wait for the test results ;-)

## CI Infrastructure
As of now we use [Travis-CI](https://travis-ci.org/DominikDary/selendroid) to build and test selendroid. The current configuration is done in the file [.travis.yml](https://github.com/DominikDary/selendroid/blob/master/.travis.yml)

## Want to chat with the developers?

Come and join us on IRC: #selendroid on freenode.net

## Contributing code

Please fork the project and create pull requests and then we will have there the discussion about merging the contribution into the main project. Please make sure you are using the code formatter (Google Styleguide)[http://code.google.com/p/google-styleguide/].