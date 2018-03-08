# Azure Function API
## /api/Index
This is entry point of the web site. Index will return a hmtl to the browser. 

## /api/Services/{folder}-{subfolder}-{subfolder}  
Retrieve sub directories and files <br/>
Input: share folder path on Azure file share service. <br/>
Output: directories and files in JSON format. <br/>
[  
   {  <br/>
      "Name":"AzureSolution2018.txt", <br/>
      "Link":"https://marsdevsa.file.core.windows.net/azuresolution/AzureSolution2018.txt", <br/>
      "Type":"file", <br/>
      "LastModifiedDate":"", <br/>
      "Size":"19", <br/>
      "Path":"azuresolution" <br/>
   }, <br/>
   {   <br/>
      "Name":"CoursePPT", <br/>
      "Link":"https://marsdevsa.file.core.windows.net/azuresolution/CoursePPT", <br/>
      "Type":"directory", <br/>
      "LastModifiedDate":"", <br/>
      "Size":"19", <br/>
      "Path":"azuresolution-CoursePPT" <br/>
   }, <br/>
   {  <br/>
      "Name":"LabFiles", <br/>
      "Link":"https://marsdevsa.file.core.windows.net/azuresolution/LabFiles", <br/>
      "Type":"directory", <br/>
      "LastModifiedDate":"", <br/>
      "Size":"19", <br/>
      "Path":"azuresolution-LabFiles" <br/>
   } <br/>
]<br/>