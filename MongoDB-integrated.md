## To run mongoDB daemon
```
docker run -p 27017:27017 -d  -v /mongodata/.data:/data/db --restart always --name mydb mongo:my
```
## MongoDB
 We use mongoDB to track jobs details.

userLogs are stored in default database -> collection userlog
### Example of updating jobs:
#### MongoDB add test:
##### update one
findQuery
```json
{
"name":"jobName",
"tests.name":"SparkUpgradeTest",
"tests.subset.name":"datasourceTest",
"tests.subset.subset":{"$not":{"$elemMatch":{"name":"hdfs"}}}
}
```
addToSet:
```json
 {
"$addToSet": {
"tests.$[level1].subset.$[level2].subset":{"name":"hdfs",
"description":"",
"owner":"",
"status":"pending",
"error":""}
},  
'$currentDate': {lastModified: true}
}
```
arrayFilters:
```json
 {"arrayFilters": [{"level1.name":"SparkUpgradeTest"},{"level2.name":"datasourceTest"}]}
```
### MongoDB create Job:
#### insertOne:
```json
{
    "name": jobName,
    "status": "pending",
    "createDate": nowDate,
    "lastModified": nowDate,
    "descriptions": "",
    "tests": [],
    "jobErrors":{},
  }
```
### MongoDB edit test result or owner
#### updateOne
findQuery
```json
{
"name":"jobName",
"tests.name":"SparkUpgradeTest",
"tests.subset.name":"datasourceTest",
"tests.subset.subset.name":"hdfs",
}
```
$set:
```json
 {
'$set': {"tests.$[level0].subset.$[level1].subset.$[level2].owner":"siyuan"}, 
'$currentDate': {lastModified: true}
}
```
arrayFilters
```json
 {'arrayFilters': [{"level0.name":"SparkUpgradeTest"},{"level1.name":"datasourceTest"},{"level2.name":"hdfs"}]}
```