### Use the Selendroid-Server

## Build a selendroid server for your app

The recommended way of building a selendroid-server for your app is to use the ruby gem:

		sudo gem install selendroid
		selendroid build-and-start pathToYour.apk

After running this commands the application under test and the selendroid server are installed on the device and the server is started on port 8080.

## Running Tests

Now you are able to run the test.
A sample test looks like:

```java
		driver = new AndroidDriver(new URL("http://localhost:8080/wd/hub"), getDefaultCapabilities());
		driver.findElement(By.id("startUserRegistration")).click();
		
		WebDriverWait wait = new WebDriverWait(driver, 5);
		WebElement inputUsername =
         	wait.until(ExpectedConditions.presenceOfElementLocated(By.id("inputUsername")));
		inputUsername.sendKeys(user.getUsername());
		Assert.assertEquals(nameInput.getText(), "Mr. Burns");
		nameInput.clear();
		nameInput.sendKeys(user.getName());
		takeScreenShot("User data entered.");
		driver.findElement(By.id("btnRegisterUser")).click();
```

## Manual Installation

Install the apks first:

        adb install -r yourApp.apk
        adb install -r selendroid-server-X.X.X.apk

After you have installed your app as well on the device the selendroid-server can be started:

        # Starting Android instrumentation
        adb shell am instrument -e main_activity 'org.openqa.selendroid.testapp.HomeScreenActivity' org.openqa.selendroid/.ServerInstrumentation
        # Activating port forwarding to port 8080
        adb forward tcp:8080 tcp:8080

**Important**: You must replace *org.openqa.selendroid.testapp.HomeScreenActivity* with the full path to your Android app main activity.

