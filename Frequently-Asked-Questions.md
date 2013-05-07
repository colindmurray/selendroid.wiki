## FAQ

* [Does selendroid require to modify your app?](Frequently-Asked-Questions#q-does-selendroid-require-to-modify-your-app)
* [Can only the app itself be automated?](Frequently-Asked-Questions#q-can-only-the-app-itself-be-automated)
* [Can selendroid automate hybrid apps (web views)?](Frequently-Asked-Questions#q-can-selendroid-automate-hybrid-apps-web-views)
* [Does selendroid creates and starts automatically emulators for you?](Frequently-Asked-Questions#q-does-selendroid-creates-and-starts-automatically-emulators-for-you)
* [How do you test that actually selendroid works fine?](Frequently-Asked-Questions#q-how-do-you-test-that-actually-selendroid-works-fine)
* [Can't access the Android WebDriver server from another machine](Frequently-Asked-Questions#q-cant-access-the-android-webdriver-server-from-another-machine)
* [How can I chat with the developers?](Frequently-Asked-Questions##q-how-can-i-chat-with-the-developers)
* [How can I get the HTML source of the webview?](Frequently-Asked-Questions#q-how-can-i-get-the-html-source-of-the-webview)
* [What is the architecture of Selenium](Frequently-Asked-Questions#q-what-is-the-architecture-of-selenium)

### Q: Does selendroid require to modify your app?

A: No, the app that you would like to automate must not be modified.

### Q: Can only the app itself be automated?

A: Yes, only the app itself can be automated becasue selendroid depends on the Android instrumentation framework.

### Q: Can selendroid automate hybrid apps (web views)?

A: Yes, selendroid can automate native and hybrid apps.

### Q: Does selendroid creates and starts automatically emulators for you?

A: No, selendroid is not starting or creating emulators.

### Q: How do you test that actually selendroid works fine?

A: We are maintaining a special test app with a bunch of automated tests. Those tests are executed before we release and also everytime a commit is done. We use as a continuous integration server [Travis-ci](http://www.travis-ci.org).

### Q: Can't access the Android WebDriver server from another machine

A: If you want to access the Android WebDriver server from another machine (or an interface which isn't localhost), do the following after doing the port forwarding:
```bash
# Instal socat, one time setup
$sudo apt-get install socat

$socat TCP-LISTEN:8081,fork TCP:localhost:8080
```
Now the Android WebDriver server can be accessed from http://hostname:8081/wd/hub from any machine or network interface. 

### Q: How can I chat with the developers?

A: Come and join us on IRC: #selendroid on freenode.net

### Q: How can I get the HTML source of the webview?

A: Selendroid's inspector is not able to display the HTML source of the webview. You can use selendroid's build in mechanism to get the page source. Details are described [here](https://github.com/DominikDary/selendroid/wiki/Selendroid-Inspector#note).

### Q: What is the architecture of Selenium?

A: A very good article about all the architecture details of the selenium project can be found [here](http://www.aosabook.org/en/selenium.html).