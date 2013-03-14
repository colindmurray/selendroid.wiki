Selendroid In Practice
======================

Selendroid is offering different ways about how elements can be located. There is build in support for Android native view elements and also html elements that are displayed in a webview.

By default selendroid is started in the native mode.

### To switch to the **web view** mode:

Ruby:

```ruby
driver.switchToWindow("WEBVIEW")
```

Java:

```java
driver.switchTo().window('WEBVIEW');
```

### To switch to the **native** mode:

Ruby:

```ruby
driver.switchToWindow("NATIVE_APP")
```

Java:

```java
driver.switchTo().window('NATIVE_APP');
```