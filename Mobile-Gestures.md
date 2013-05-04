Selendroid is implementing (since version 0.3) the [Advanced User Interactions API](http://code.google.com/p/selenium/wiki/AdvancedUserInteractions). This is a new, more comprehensive API for describing actions a user can perform on a web page. This includes actions such as drag and drop or clicking multiple elements while holding down the Control key. 

## Examples

### To swipe from right to left

Ruby:

```ruby
#Please include the touch screen:
#include Selenium::WebDriver::DriverExtensions::HasTouchScreen
pages = driver.find_element(:id,'vp_pages')
driver.touch.flick(pages,-100,0,:normal).perform
```

Java:

```java
WebElement pages = driver.findElement(By.id("vp_pages"));
TouchActions flick = new TouchActions(driver).flick(pages, -100, 0, 0);
flick.perform();
```