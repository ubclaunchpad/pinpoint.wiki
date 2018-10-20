Local DynamoDB provides a JavaScript Shell to interact with DynamoDB. Once you have a local instance running, go to [localhost:8000/shell/](http://localhost:8000/shell/).

The shell also provides API templates for different kinds of functions and queries. Click on this button to switch to API templates view:
![API templates button](https://i.imgur.com/uoFAPfz.png)

For example to view all the tables of the database, pick the `ListTables` API template and modify the params to be empty and run the query:
```javascript
var params = {};
dynamodb.listTables(params, function(err, data) {
    if (err) ppJson(err); // an error occurred
    else ppJson(data); // successful response
});
```