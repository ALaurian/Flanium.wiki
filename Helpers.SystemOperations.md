This subclass contains the Files subclass and Folders subclass.

# Files

## DeleteDuplicateFiles (`void`)

This method will delete any duplicate files in the specified folder that contain an unique identifier.
		
Mandatory Parameters|	Optional Parameters
--- 	|	 --- 
`string` folderPath	|	`string` duplicateIdentifier (default "(")

**Example:**

`Helpers.SystemOperations.DeleteDuplicateFiles("C:\Users\my.user\Desktop\Logs\");`

## DeleteFile (`void`)

This method will delete the file at the specified path.
		
Mandatory Parameters|	
--- 	|	
`string` filePath|

**Example:**

`Helpers.SystemOperations.DeleteFile("C:\Users\my.user\Desktop\Logs\myFile.txt");`