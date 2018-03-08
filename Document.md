
***
# Azure Function API
## /api/Index
This is entry point of the web site. Index will return a hmtl to the browser. 

## /api/Services/{folder}-{subfolder}-{subfolder}
Retrieve sub directories and files </br>
Input: share folder path on Azure file share service. </br>
Output: directories and files in JSON format. </br>
 
`[  `
   `{  `
      `"Name":"AzureSolution2018.txt",`
      `"Link":"https://xxxxxxx.file.core.windows.net/azuresolution/AzureSolution2018.txt",`
      `"Type":"file",`
      `"LastModifiedDate":"",`
      `"Size":"19",`
      `"Path":"azuresolution"`
   `},`
   `{  `
      `"Name":"CoursePPT",`
      `"Link":"https://xxxxxxx.file.core.windows.net/azuresolution/CoursePPT",`
      `"Type":"directory",`
      `"LastModifiedDate":"",`
      `"Size":"19",`
      `"Path":"azuresolution-CoursePPT"`
   `},`
   `{  `
      `"Name":"LabFiles",`
      `"Link":"https://xxxxxxx.file.core.windows.net/azuresolution/LabFiles",`
      `"Type":"directory",`
      `"LastModifiedDate":"",`
      `"Size":"19",`
      `"Path":"azuresolution-LabFiles"`
   `}`
`]`
<P>
