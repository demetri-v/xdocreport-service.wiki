### /template

**PUT request**

Adding document template in DB and loading file to the server ("/Reports" directory).

_Input parameters:_

* file - multipart file parameter which is intended for template file

_Ouput parameters:_

* id - an identification number of the file in DB

### /template/{id}/query

**PUT request**

Adding sql request related to the certain template.

_Input parameters:_

* id - a path parameter that intended for file template id which we get by the previous REST request and which is stored in REPORT table
* sql - a parameter that contains a query related to template
* prefix - a parameter for query name

_Ouput parameters:_

* id - identification number of sql request in DB

### /document/{id}/report.{format}

**GET request**

Report generation.

_Input parameters:_

* id - a path parameter that intended for template id
* format - a path parameter that intended for file extension that needs to get (docx or pdf)
* optional parameters that intended for sql requests parameters or template macroses values

_Ouput parameters:_

* generated report in specified format