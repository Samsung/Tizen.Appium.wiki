### Tizen Appium currently supports the following commands.
#### Example refer
```c#
var tizenDriver = new TizenDriver<TizenElement>(new Uri("http://127.0.0.1:4723/wd/hub"), appiumOptions);
var element = tizenDriver.FindElementByAccessibilityId("Button");
```
<table>
  <tr>
    <th>Commands</th>
    <th>Example</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>FindElementByAccessibilityId</td>
    <td>tizenDriver.<b>FindElementByAccessibilityId("Button")</b></td>
    <td>Finds an element using AutomationId.</td>
  </tr>
  <tr>
    <td>Click</td>
    <td>element.<b>Click()</b></td>
    <td>Clicks on the element.</td>
  </tr>
  <tr>
    <td>Text</td>
    <td>element.<b>Text</b></td>
    <td>Gets text on the element</td>
  </tr>
  <tr>
    <td>SetImmediateValue</td>
    <td>element.<b>SetImmediateValue("text")</b></td>
    <td>Clicks on the element.</td>
  </tr>
  <tr>
    <td>SetImmediateValue</td>
    <td>element.<b>SetImmediateValue("text")</b></td>
    <td>Clicks on the element.</td>
  </tr>
  <tr>
    <td>Clear</td>
    <td>element.<b>Clear()</b></td>
    <td>Clears text on the element.</td>
  </tr>
  <tr>
    <td>ReplaceValue</td>
    <td>element.<b>ReplaceValue("Tizen")</b></td>
    <td>Replaces text on the element.</td>
  </tr>
  <tr>
    <td>Location</td>
    <td>element.<b>Location</b></td>
    <td>Gets location on the element.</td>
  </tr>
  <tr>
    <td>Enabled</td>
    <td>element.<b>Enabled</b></td>
    <td>Returns true if the element is enabled; false otherwise.</td>
  </tr>
  <tr>
    <td>Displayed</td>
    <td>element.<b>Displayed</b></td>
    <td>Gets location on the element.</td>
  </tr>
  <tr>
    <td>GetAttribute</td>
    <td>element.<b>GetAttribute("Text")</b></td>
    <td>Gets specific attribute value on the element.</td>
  </tr>
  <tr>
    <td>SetAttribute</td>
    <td>element.<b>SetAttribute("Text", "Tizen")</b></td>
    <td>Sets specific attribute value on the element.</td>
  </tr>
  <tr>
    <td>ExecuteScript</td>
    <td>TizenDriver.<b>ExecuteScript("install /tmp/org.tizen.tpk")</b></td>
    <td>Can excute sdb commands.</td>
  </tr>
</table>
