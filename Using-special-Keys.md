Using special Keys
==================

Selendroid offers you to interact with the app using some special keys e.g. like the Android menu button.

Ruby:

```ruby
driver.keyboard.send_keys("r\uE102")
```

Java: 

```java
((HasInputDevices) driver).getKeyboard().sendKeys(SelendroidKeys.MENU);
```

Overview about available keys
-----------------------------

(The original list is documented in the interface: [SelendroidKeys](https://github.com/DominikDary/selendroid/blob/master/selendroid-client/src/main/java/org/openqa/selendroid/SelendroidKeys.java))

| Key        | Unicode Character |
| ---------- |:-----------------:|
| ALT_LEFT | \uE00A |
| DEL | \uE017 |
| DPAD_DOWN | \uE017 |
| DPAD_LEFT | \uE012 |
| DPAD_RIGHT | \uE014 |
| DPAD_UP | \uE013 |
| ENTER | \uE013 |
| SHIFT_LEFT | \uE008 |
| BACK | \uE100 |
| ANDROID_HOME | \uE101 |
| MENU |  \uE102 |
| SEARCH |  \uE103 |
| SYM | \uE104 |
| ALT_RIGHT | \uE105 |
| SHIFT_RIGHT | \uE106 |