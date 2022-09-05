## DesktopScreenshot (`String`)

This method will take a screenshot of the desktop and save it to a path.
		
Mandatory Parameters|	
--- 	|	
`string` saveToPath	|

**Example:**

`var screenshotPath = WinEvents.Action.DesktopScreenshot("C:\Users\MyUser\Desktop\myScreenshot.jpeg");`

## ElementScreenshot (`String`)

This method will take a screenshot of an element and save it to a path.
		
Mandatory Parameters|	
--- 	|
`AutomationElement` element	|	
`string` saveToPath	|

**Example:**

`var screenshotPath = WinEvents.Action.ElementScreenshot(element, "C:\Users\MyUser\Desktop\myScreenshot.jpeg");`