### Macroses creation

XDocReport library identify as a macros only MS Word **MergeField**. Common text can't be a macros even if it's written in accordance to Freemarker syntax rules.

To create MergeField execute following commands:
1. Open MS Word and use Ctrl+F9 shortcut

![creationmergefield1](https://user-images.githubusercontent.com/80893378/114911803-05e97b00-9e28-11eb-95cb-0f04c24dfedb.png)

2. MS Word generates two braces. Put your cursor between braces and click right mouse button. After that in context menu select "Change field..." and then you'll see the window with field configuration.

![creationmergefield2](https://user-images.githubusercontent.com/80893378/114912361-932ccf80-9e28-11eb-98dc-49fb035dc573.png)

3. In the field type list select MergeField and type field name, for example ${person[last_name]}. After that click OK.

![creationmergefield3](https://user-images.githubusercontent.com/80893378/114912676-f3237600-9e28-11eb-8b93-d58e34b810cf.png)

4. Macros created. You can apply any style to the field and it will replaced according to applied style.

### Freemarker syntax

First, let us consider main macroses types:
* common macroses that replaced with static value in http request
* sql request single value macroses
* sql request multiple value macroses
* reserved macroses

**Common macroses**

To create it you need to create MergeField with following name: `${field}` where _field_ is a macros name and at the same time a http request parameter name that we use in report generation request.

**Sql request single value macroses**

This type of macroses depends on sql query in REPORT_REQUEST table. As example let's look at the following query:

 ```sql
 select 
    person.last_name, 
    person.first_name, 
    person.middle_name
 from 
    person_table person
 where 
    person.id = :personId
 ```

As we can see there is parameter `:personId`. This parameter we also put in http  request for report generation.
In REPORT_REQUEST table we also have PREFIX field for each row. Let's consider as prefix for this query _person_
Therefore to get execution result of the query we make macroses in our document look like this:

`${person[“last_name”]}, ${person[“first_name”]}, ${person[“middle_name”]}`

Here _person_ - is a prefix that corresponds to the query

_last_name_, _middle_name_, _first_name_ - columns names in the sql query.

**Sql request multiple value macroses**

Basically there are two different things between this type of macroses and the previous one.
The first one is for that type of macroses, the query can return multiple rows in result.
The second one is macroses syntax.

Let's look at the following example

![tablemacroses](https://user-images.githubusercontent.com/80893378/114921628-721dac00-9e33-11eb-9dda-6c5422283f73.png)

As we can see the main purpose of this macroses is generating dynamic tables. For multiple value macroses prefix in REPORT_REQUEST table should contain the word "list". Column info calling is also different between the previous type of macroses. 
Look at the difference:

${person.first_name}   - multiple type

${person[“first_name”]} - single type

_Note:_ All macroses in braces «» is a different MergeField

**Reserved macroses**

There is only one reserved macros: `${sysdate}`

This macros is intended to be replaced with current date. You can put it in your document and don't mind about any parameters for this.

Date format is `yyyy-MM-dd`


### Other syntaxes

An alternative for Freemarker syntax is Velocity syntax. By default the service uses only Freemarker syntax but you can change it in the service implementation. For this it's enough to replace `TemplateEngineKind.Freemarker` in `TemplateControllerImpl.kt` to `TemplateEngineKind.Velocity` and recompile the service.