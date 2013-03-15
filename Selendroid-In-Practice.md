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
|Id | Find the element by Id. | ✔ | ✔ |
|xpath | Find the element by xpath. | ✘  | ✔ |
|name | Find the element by name. | ✔ | ✔ |
| link text | Find the element by text. | ✔ | ✔ |
|class | Find the element by class. | ✔ | ✔ |
|tag name | Find the element by tag name. | ✔ | ✔ |

## Details about the native locator strategies

Sample app:

| Screenshot of the main activity | View hierarchy |
| ------------------------------- | -------------- |
| ![Selendroid Inspector](https://raw.github.com/DominikDary/selendroid/gh-pages/selendroid-test-app.png) | ```ruby
{
 element 1
}
```
 |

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

## Details about the web locator strategies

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