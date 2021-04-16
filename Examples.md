### Example with common macroses that replaced with static value in http request

1. Open MS Word and use Ctrl+F9 shortcut

![creationmergefield1](https://user-images.githubusercontent.com/80893378/114911803-05e97b00-9e28-11eb-95cb-0f04c24dfedb.png)

2. MS Word generates two braces. Put your cursor between braces and click right mouse button. After that in context menu select "Change field..." and then you'll see the window with field configuration.

![creationmergefield2](https://user-images.githubusercontent.com/80893378/115073468-0ace2d80-9f01-11eb-8365-33fef3f8b589.png)

3. In the field type list select MergeField and type field name ${user_last_name}. After that click OK.

![creationmergefield3](https://user-images.githubusercontent.com/80893378/115073577-33562780-9f01-11eb-9636-ae38b89d65e0.png)

4. Macros created. Now save the document. Open any API Client and send PUT request as showed below

![requestcreation](https://user-images.githubusercontent.com/80893378/115071414-e6715180-9efe-11eb-9c59-6d296adb8a6c.png)

5. In response I've got 2. It means that in DB my document has id = 2

![requestcreation2](https://user-images.githubusercontent.com/80893378/115071661-34865500-9eff-11eb-9fa0-2075329abfb0.png)

6. Now we're ready to generate report. Open the browser and type url as showed below

![requestcreation3](https://user-images.githubusercontent.com/80893378/115072473-53391b80-9f00-11eb-88a1-eb9ee33a996c.png)

### Example with sql request single value macroses

1. Open MS Word and use Ctrl+F9 shortcut

![creationmergefield1](https://user-images.githubusercontent.com/80893378/114911803-05e97b00-9e28-11eb-95cb-0f04c24dfedb.png)

2. MS Word generates two braces. Put your cursor between braces and click right mouse button. After that in context menu select "Change field..." and then you'll see the window with field configuration.

![requestcreation4](https://user-images.githubusercontent.com/80893378/115074206-0eae7f80-9f02-11eb-980c-49fa915e4903.png)

3. In the field type list select MergeField and type field name ${person.["last_name"]}. After that click OK.

![requestcreation5](https://user-images.githubusercontent.com/80893378/115074281-2ab22100-9f02-11eb-9861-d546652f9f5f.png)

4. Macros created. Now save the document. Open any API Client and send PUT request as showed below

![requestcreation2](https://user-images.githubusercontent.com/80893378/115074682-b5931b80-9f02-11eb-92e0-a7d0fb1fc868.png)

5. In response I've got 4. It means that in DB my document has id = 4

6. Now let's create a sql request for that document template. Execute request as showed below

![sqlrequestcreation](https://user-images.githubusercontent.com/80893378/115075607-00616300-9f04-11eb-8a3c-f288dab79556.png)

7. Now we're ready to generate report. Open the browser and type url as showed below

![sqlcreation1](https://user-images.githubusercontent.com/80893378/115075846-65b55400-9f04-11eb-8eac-3f66c07da742.png)

### Example with sql request multiple value macroses

1. Create macroses as showed below

![tablemacroses](https://user-images.githubusercontent.com/80893378/114921628-721dac00-9e33-11eb-9dda-6c5422283f73.png)

_Note:_ Every macros in braces «» is a different MergeField

2. Now save the document. Open any API Client and send PUT request as showed below

![tablecreation](https://user-images.githubusercontent.com/80893378/115076851-d14bf100-9f05-11eb-8ff1-c4ef7f9ada93.png)

3. In response I've got 5. It means that in DB my document has id = 5

4. Now let's create a sql request for that document template. Execute request as showed below

![tablecreation2](https://user-images.githubusercontent.com/80893378/115077159-415a7700-9f06-11eb-8475-4319729b078a.png)

5. Now we're ready to generate report. Open the browser and type url as showed below

![tablecreation3](https://user-images.githubusercontent.com/80893378/115077290-749d0600-9f06-11eb-9cd8-d59099a207f6.png)

