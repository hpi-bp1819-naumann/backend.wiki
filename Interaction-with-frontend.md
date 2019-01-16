## Job Management
* GET `/api/jobs/analyzers`: get a list of all available analyzers
```
{
  "analyzers": [{
    "name": "<analyzername1>",
    "key": "<key, usually same as name>",
    "description": "<description for analyzer>",
    "parameters": [{
      "name": "<parametername1>",
      "type": "<datatype>"
    }, {
      "name": "<parametername2>",
      "type": "<datatype>"
    }, 
    ...]
  }, {
    "name": "<analyzername2>",
    "key": "<key>",
    "description": "<description>",
    "parameters": [...]
  }, 
  ...]
}
```
* POST `/api/jobs/:analyzer/start`: start a job for a specific analyzer <br> the body has to look like this: <br>
`{"context": "jdbc" or "spark", "table": "tablename", "column": "columnname"}`
* GET `/api/jobs/`: get all existing jobs
* GET `/api/jobs/:jobId`: get status, startingTime, finishingTime and result of a specific job
* DELETE `/api/jobs/:jobId`: delete a specific job
* GET `/api/jobs/:jobID/status`: get status of a specific job 
* GET `/api/jobs/:jobID/result`: get result of a specific job
* GET `/api/jobs/:jobID/runtime`: get the difference between finishing and start time of a specific job

## Database Settings
* GET `/api/settings/uri`: get database uri
```
{
    "uri": "jdbc:postgresql://localhost:5432/food"
}
```
* POST `/api/settings/uri`: set database uri, the body has to look like this:<br>
`{"uri": "<URI>"}`
* GET `/api/settings/user`: get database user
```
{
    "user": "dbuser"
}
```
* POST `/api/settings/user`: set database user, the body has to look like this:<br>
`{"user": "<USERNAME>"}`
* POST `/api/settings/password`: set database password, the body has to look like this:<br>
`{"password": "<PASSWORD>"}`

## Database Access
* GET `/api/db/tables`: get the names of all tables 
```
{"tables":["<tablename1>","<tablename2>",...]}
```
* GET `/api/db/columns`: get the names of all columns of all tables 
```
{"columns":["<columnname1>","<columnname2>",...]}
```
* GET `/api/db/schemas`: get the names of all schemas 
```
{"schemas":["<schemaname1>","<schemaname2>",...]}
```
* GET `/api/db/data`: get each table name with all column names with their datatypes
```
[{
  "table":"<tablename1>",
  "columns":[{
    "name":"<columnname1>",
    "dataType":"<datatype>"
  }, {
    "name":"<columnname2>",
    "dataType":"<datatype>"
  },
  ...]
}, {
  "table":"<tablename2>",
  "columns":[...]
},
...]
```
* GET `/api/db/data/:table`: get for a specific table name all column names with their datatypes and exemplary the first 10 rows of the table
```
{
  "table":"<tablename>",
  "columns":[{
    "name":"<columnname1>",
    "dataType":"<Datatype>"
  }, {
    "name":"<columnname2>",
    "dataType":"<datatype>"
  },
  ...],
  "rows":[
    ["<value1 of column1>","<value1 of column2>",...],
    ["<value2 of column1>","<value2 of column2>",...],
    ...
  ]
}
```
* GET `/api/db/rows/:table`: get exemplary the first 10 rows of the table
* GET `/api/db/rows/:table/:n`: get exemplary the first n rows of the table
```
[
  ["<value1 of column1>","<value1 of column2>",...],
  ["<value2 of column1>","<value2 of column2>",...],
  ...
]
```
* GET `/api/db/version/:product`: get the version number of the used product, accepted product names are "jdbc" for the jdbc driver version and "db" for the database name and version number
```
{"db":"<db version>"}
``` 
```
{"jdbc":"<jdbc version>"}
```

               

               