## OpenSAP (`Dictionary<object,object>`)

This method will delete any duplicate files in the specified folder that contain an unique identifier.
		
Mandatory Parameters|	Optional Parameters
--- 	|	 --- 
`string` userName|`string` sapshcutPath(default @"C:\Program Files (x86)\SAP\FrontEnd\SapGui\sapshcut.exe")
`string` sapPw|	
`string` sapConnection|	
`string` sapClientId|	


**Example:**

`var SAPDictionary = Helpers.SAP.OpenSAP("myUser","myPassword","myConnection","myClientId");`

The output of this dictionary is:

Key|ValueType
--- |--- 
"WINDOW" | window
"SAPGUI" | sapp	
"SAPCONNECTION" | conn	
"SAPSESSION" |	session

- The "WINDOW" key represents a WinEvents Window.
- The "SAPGUI" key represents the SAP Application Window.
- The "SAPCONNECTION" key represents the SAP Connection to the server.
- The "SAPSESSION" key represents the SAP Session created by the user.