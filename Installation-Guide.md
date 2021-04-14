### 1. Configure DB for the service

First of all, you need to configure DB for the service.
 
For that execute the following sql script:

 ```sql
 CREATE TABLE report
 ( id number(10) NOT NULL,
   report_name varchar2(100) ,
   report_file blob,
   CONSTRAINT report_pk PRIMARY KEY (id),
   CONSTRAINT report_name_unique UNIQUE (report_name)
 );

 CREATE SEQUENCE report_id_seq START WITH 1 CACHE 50;

 CREATE TABLE report_request
 ( id number(10) NOT NULL,
   sql_request varchar2(4000),
   id_report number(10) NOT NULL,
   prefix varchar2(50),
   CONSTRAINT report_request_pk PRIMARY KEY (id),
   CONSTRAINT fk_report_id
     FOREIGN KEY (id_report)
     REFERENCES report(id)
 );

 CREATE SEQUENCE report_request_id_seq START WITH 1 CACHE 50;

 commit;
 ```
The script also can be found at **scripts/create_tables.sql**

### 2. Edit application.properties 
Edit application.properties at **/src/main/resources/**

Here we're interested in following properties:
* spring.datasource.url - db connection string
* spring.datasource.username - db connection username
* spring.datasource.password - db connection password
* server.port - port to deploy the service

Put there all necessary info corresponding to your configuration.

### 3. Compile and deploy the service

Compile the service with following command

`mvn clean package`

After that put the generated war file to the server with your application.

Start the server and you ready to work with the service.