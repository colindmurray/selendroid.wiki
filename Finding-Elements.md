Selendroid In Practice
======================

Selendroid has a build in support for interacting with Android native view elements and Html elements that are displayed in a webview.

By default selendroid is started in the native mode.

### To switch to the **web view** mode:

Ruby:

```ruby
driver.switch_to.window('WEBVIEW')
```

Java:

```java
driver.switchTo().window("WEBVIEW");
```

### To switch to the **native** mode:

Ruby:

```ruby
driver.switch_to.window('NATIVE_APP')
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
|Id | Find the element by Id. | ✔ | ✔ |
|xpath | Find the element by xpath. | ✘  | ✔ |
|name | Find the element by name. | ✔ | ✔ |
|link text | Find the element by text. | ✔ | ✔ |
|partial link text | Find the element by partial text. | ✔ | ✔ |
|class | Find the element by class. | ✔ | ✔ |
|tag name | Find the element by tag name. | ✔ | ✔ |
|css selector | Find the element by css selector. | ✘ | ✔ |

## Native locator examples

Sample app view hierarchy in the inspector:

![Selendroid Inspector](https://raw.github.com/DominikDary/selendroid/gh-pages/selendroidInspector.png)

### Id

Means the id that is described in the layout xml file of the corresponding activity.

Ruby:

```ruby
driver.find_element(:id,'buttonTest')
```

Java:

```java
driver.findElement(By.id("buttonTest"));
```

### xpath

*Not Supported*

### css

*Not Supported*

### name

Is mapped to the accessibility label (content description) of the view element.
 
Ruby:

```ruby
driver.find_element(:name,'buttonTestCD')
```

Java:

```java
driver.findElement(By.name("buttonTestCD"));
```

### link text

Mapped to the displayed text of the element.

Ruby:

```ruby
driver.find_element(:link_text,'EN Button')
```

Java:

```java
driver.findElement(By.linkText("EN Button"));
```

### Partial Link Text

Mapped to the displayed text of the element.

Ruby:

```ruby
driver.find_element(:partial_link_text,'EN Butto')
```

Java:

```java
driver.findElement(By.partialLinkText("EN Butto"));
```

### class

Mapped to the class of the view.

Ruby:

```ruby
driver.find_element(:class_name,'android.widget.Button')
```

Java:

```java
driver.findElement(By.className("android.widget.Button"));
```

### tag name 
Mapped to find element by class.

Ruby:

```ruby
driver.find_element(:tag_name,'Button')
```

Java:

```java
driver.findElement(By.tagName("Button"));
```

**NOTE**
Find By L10n is in version 0.3 mapped to find by tag name and in snapshot version currently missing:
This strategy is called in the native mode the l10n (localization) locator. The given locator will be interpreted as key of the resource bundle file of the app and the key will be translated at runtime and the resulting text will be taken to find an element based on the displayed text.

The selendroid test app contains for the default locale the following entry:

```xml
<string name="button">EN Button</string>
```

When in a test the tag name locator *button* is used, as a result selendroid tries to find an view element with the text *EN Button* if the device locale is *EN*.


## Web locator Examples

If you have a sample web page with the html source code like this, the locators can be used in the following way:

```java
<html>
<head>
    ...
    </head>
    <body class="logged_out env-production">
        <div id="main">
            <div id="header" class="true">
...
                <div class="topsearch">
                        <ul class="nav logged_out">
                            <li class="pricing">
                               <a href="https://github.com/plans">Signup and Pricing</a>
                          </li>
                            <li class="explore">
                               <a href="https://github.com/explore">Explore GitHub</a>
                          </li>
                          <li class="features">
                               <a href="https://github.com/features">Features</a>
                          </li>
                            <li class="blog">
                               <a href="https://github.com/blog">Blog</a>
                          </li>
                          <li class="login">
                               <a href="https://github.com/login">Login</a>
                          </li>
                        </ul>
                </div>
...
            </div>
            ...
        </div>
       ...
    </body>
</html>
```

**Sample [Source](http://www.ibm.com/developerworks/library/wa-selenium2/index.html)


### Id

Ruby:

```ruby
driver.find_element(:id,'header')
```

Java:

```java
driver.findElement(By.id("header"));
```

### xpath

Ruby:

```ruby
driver.find_element(:xpath,'//a[@title='logo']')
```

Java:

```java
driver.findElement(By.xpath("//a[@title='logo']")); 
```

### name

Ruby:

```ruby
driver.find_element(:name,'name')
```

Java:

```java
driver.findElement(By.name("name"));
```

### link text

Ruby:

```ruby
driver.find_element(:link_text,'Blog')
```

Java:

```java
driver.findElement(By.linkText("Blog"));
```

### partial link text

Ruby:

```ruby
driver.find_element(:partial_link_text,'Blo')
```

Java:

```java
driver.findElement(By.partialLinkText("Blo"));
```

### class

Ruby:

```ruby
driver.find_element(:class_name,'login')
```

Java:

```java
driver.findElement(By.className("login"));
```

### tag name 

Ruby:

```ruby
driver.find_element(:tag_name,'a')
```

Java:

```java
driver.findElement(By.tagName("a"));
```

### css selector

t.b.d. 