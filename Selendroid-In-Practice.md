Selendroid In Practice
======================

Selendroid has a build in support for interacting with Android native view elements and Html elements that are displayed in a webview.

By default selendroid is started in the native mode.

### To switch to the **web view** mode:

Ruby:

```ruby
driver.switchToWindow('WEBVIEW')
```

Java:

```java
driver.switchTo().window("WEBVIEW");
```

### To switch to the **native** mode:

Ruby:

```ruby
driver.switchToWindow('NATIVE_APP')
```

Java:

```java
driver.switchTo().window("NATIVE_APP");
```

Locating Elements
-----------------

Selendroid is offering different ways about how elements can be located. Here you find an overview about he implemented locators:

| Name | Summary | Native Mode | Web View Mode |
| ---- | ------- |:-----------:|:-------------:|
|Id | Find the element by Id. | *DONE* | *DONE* |
|xpath | Find the element by xpath. | - | *DONE* |
|name | Find the element by name. | *DONE* | *DONE* |
|text | Find the element by text. | *DONE* | *DONE* |
|class | Find the element by class. | *DONE* | *DONE* |
|tag name | Find the element by tag name. | *DONE* | *DONE* |

## Details about the different locator strategies

### Id
t.b.d.
### xpath
t.b.d.
### name
t.b.d.
### text
t.b.d.
### class
t.b.d.
### tag name 
t.b.d.

