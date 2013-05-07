Selendroid Inspector
====================

Selendroid comes with a useful little tool called Selendroid Inspector. It’s a little web app which is embedded inside your selendroid test server. Its purpose is to let you inspect the current state of your app’s UI.
![Selendroid Inspector](https://raw.github.com/DominikDary/selendroid/gh-pages/selendroidInspector.png)

Features
--------

1. View hierarchy
2. View properties
3. View Capabilities
4. UI Snapshot, with view locator

### Note: 

The inspector currently does not support inspecting web views. For getting the html page source you can type in the selendroid shell:

```ruby
driver.switch_to.window('WEBVIEW')
driver.page_source
```

Where do I get it?
------------------------

The web app is running on: http://localhost:8080/inspector