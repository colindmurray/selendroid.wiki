Using special Keys
==================

Selendroid offers you to interact with the app using some special keys e.g. like the menu button.

Ruby:

```ruby
driver.keyboard.send_keys("r\uE102")
```

Java: 

```java
((HasInputDevices) driver).getKeyboard().sendKeys(SelendroidKeys.MENU);
```
