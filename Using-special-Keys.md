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

Overview about available keys
-----------------------------

(The original list is documented in the interface: SelendroidKeys)

| Key        | Unicode Character |
| ---------- |:-----------------:|
| BACK | \uE100 |
| ANDROID_HOME | \uE101 |
| MENU |  \uE102 |
| SEARCH |  \uE103 |
| SYM | \uE104 |
| ALT_RIGHT | \uE105 |
| SHIFT_RIGHT | \uE106 |