# How to interact with found elements

Details about finding element you find on this [wiki page](wiki/Finding-Elements).

### Get Text
Returns the text of an element. In case of a Html anchor tag this is the text of link.

Ruby:

```ruby
element = driver.find_element(:id, 'your_id')
element.text
```

Java:

```java
WebElement element=driver.findElement(By.id("your_id"));
element.getText();
```

### Click

### Send Keys

### Get Element Attributes

### Clear

### Is Selected

### Get Size

### Get Location

