Welcome to the Mars wiki!

# Azure Function API
## /api/Index
This is entry point of the web site. Index will return a hmtl to the browser. 
## /api/courses
**Description:** Return course name and root folder of the course. <br/>
**input:** none. <br/>
**output:** array of course and root folder of the course. <br/>
[  <br/>
   {  <br/>
      "PartitionKey":".Net MCTS", <br/>
      "RowKey":"mcts", <br/>
      "Timestamp":"2018-02-10T21:48:17.8658369-05:00", <br/>
      "ETag":"datetime'2018-02-11T02%3A48%3A17.8658369Z'" <br/>
   },<br/>
   {   <br/>
      "PartitionKey":".Net Project",<br/>
      "RowKey":"project",<br/>
      "Timestamp":"2018-02-10T21:48:04.6205878-05:00",<br/>
      "ETag":"datetime'2018-02-11T02%3A48%3A04.6205878Z'"<br/>
   },<br/>
   {  <br/>
      "PartitionKey":"Developing Azure Solution",<br/>
      "RowKey":"azuresolution",<br/>
      "Timestamp":"2018-03-04T21:18:29.5588742-05:00",<br/>
      "ETag":"datetime'2018-03-05T02%3A18%3A29.5588742Z'"<br/>
   }<br/>
]<br/>

## /api/Services/{folder}-{subfolder}-{subfolder}  
**Description:** Retrieve sub directories and files <br/>
**Input:** share folder path on Azure file share service. <br/>
**Output:** directories and files in JSON format. <br/>
[  
   {  <br/>
      "Name":"AzureSolution2018.txt", <br/>
      "Link":"https://xxxxxx.file.core.windows.net/azuresolution/AzureSolution2018.txt", <br/>
      "Type":"file", <br/>
      "LastModifiedDate":"", <br/>
      "Size":"19", <br/>
      "Path":"azuresolution" <br/>
   }, <br/>
   {   <br/>
      "Name":"CoursePPT", <br/>
      "Link":"https://xxxxxx.file.core.windows.net/azuresolution/CoursePPT", <br/>
      "Type":"directory", <br/>
      "LastModifiedDate":"", <br/>
      "Size":"19", <br/>
      "Path":"azuresolution-CoursePPT" <br/>
   }  <br/>
]<br/>

## /api/GetFile/{path}/{file}
**Description:**  Download file <br/>
**Input:** path and file name. Path is in format folder-subfolder-subfolder structure.<br/>
**Output:** download file content.<br/>

## /api/GetUserEnrollment
TBD
