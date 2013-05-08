The top-level logic of working with data is described in <a href="/Litres/FB3Reader/wiki/FB3DOM">FB3DOM</a> section, `FB3DataProvider` works on "physical" level. It takes URL and returns parsed JSON data. Module includes ready-to-use class <a href="/Litres/FB3Reader/wiki/FB3DataProvider.AJAXDataProvider">AJAXDataProvider</a>, based on for web-browser `XMLHttpRequest` mechanic. Consumer may create it's own implementation, relaying on native IO of the OS, f.e.

### Interfaces
sdf