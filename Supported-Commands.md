### Tizen Appium currently supports the following commands.
#### Example refer
```c#
var tizenDriver = new TizenDriver<TizenElement>(new Uri("http://127.0.0.1:4723/wd/hub"), appiumOptions);
var element = tizenDriver.FindElementByAccessibilityId("Button");
var touchAction = new TouchAction(tizenDriver);
var remoteTouchScreen = new RemoteTouchScreen(tizenDriver);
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
    <td>Gets text in the element</td>
  </tr>
  <tr>
    <td>SetImmediateValue</td>
    <td>element.<b>SetImmediateValue("text")</b></td>
    <td>Sets text in the element.</td>
  </tr>
  <tr>
    <td>Clear</td>
    <td>element.<b>Clear()</b></td>
    <td>Clears text in the element.</td>
  </tr>
  <tr>
    <td>ReplaceValue</td>
    <td>element.<b>ReplaceValue("Tizen")</b></td>
    <td>Replaces text in the element.</td>
  </tr>
  <tr>
    <td>Location</td>
    <td>element.<b>Location</b></td>
    <td>Gets location in the element.</td>
  </tr>
  <tr>
    <td>Enabled</td>
    <td>element.<b>Enabled</b></td>
    <td>Returns true if the element is enabled; false otherwise.</td>
  </tr>
  <tr>
    <td>Displayed</td>
    <td>element.<b>Displayed</b></td>
    <td>Gets location in the element.</td>
  </tr>
  <tr>
    <td>GetAttribute</td>
    <td>element.<b>GetAttribute("Text")</b></td>
    <td>Gets specific attribute value in the element.</td>
  </tr>
  <tr>
    <td>SetAttribute</td>
    <td>element.<b>SetAttribute("Text", "Tizen")</b></td>
    <td>Sets specific attribute value in the element.</td>
  </tr>
  <tr>
    <td>ExecuteScript</td>
    <td>TizenDriver.<b>ExecuteScript("install /tmp/org.tizen.tpk")</b></td>
    <td>Can excute sdb commands.</td>
  </tr>
  <tr>
    <td>TouchAction.Press</td>
    <td>touchAction.<b>Press(element)</b></td>
    <td>Press at the specified location in the element.<br>post condition : Perform()</td>
  </tr>
  <tr>
    <td>TouchAction.MoveTo</td>
    <td>touchAction.<b>MoveTo(element)</b></td>
    <td>Moves to the specified location in the element.<br>post condition : Perform()</td>
  </tr>
  <tr>
    <td>TouchAction.Release</td>
    <td>touchAction.<b>Release</b></td>
    <td>Release the pressure.<br>post condition : Perform()</td>
  </tr>
  <tr>
    <td>TouchAction.Perform</td>
    <td>touchAction.<b>Perform()</b></td>
    <td>Performs the TouchAction.</td>
  </tr>
  <tr>
    <td>RemoteTouchScreen.Down</td>
    <td>remoteTouchScreen.<b>Down(100, 100)</b></td>
    <td>Excutes 'down' gesture at specific location.</td>
  </tr>
  <tr>
    <td>RemoteTouchScreen.Move</td>
    <td>remoteTouchScreen.<b>Move(200, 200)</b></td>
    <td>Excutes 'Move' gesture at specific location.</td>
  </tr>
  <tr>
    <td>RemoteTouchScreen.Up</td>
    <td>remoteTouchScreen.<b>Down(200, 200)</b></td>
    <td>Excutes 'Up' gesture at specific location.</td>
  </tr>
  <tr>
    <td>RemoteTouchScreen.Flick</td>
    <td>remoteTouchScreen.<b>Flick(0, -50)</b></td>
    <td>Excutes 'Flick' gesture at specific location.</td>
  </tr>
  <tr>
    <td>Back</td>
    <td>tizenDriver.<b>Navigate().Back()</b></td>
    <td>Excutes hardware back key.</td>
  </tr>
</table>
