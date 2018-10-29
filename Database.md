Pinpoint's primary database is [AWS DynamoDB](https://aws.amazon.com/dynamodb/), a managed non-relational database by Amazon.

# Schema

The plan is to have a primary table for the Pinpoint application, and a separate table for each club.

The primary table, tentatively named `ClubsAndUsers`, will contain:

- users
- clubs
- event templates

Each club will have a separate table attributed to it. This will contain:

- applicants
- data from events (associated to applicants)
- tag definitions
- tags (associated to applicants)

Some more details about the database schema design can be found in [#12](https://github.com/ubclaunchpad/pinpoint/issues/12) and its corresponding PR [#58](https://github.com/ubclaunchpad/pinpoint/pull/58)

# Development

To start up a local DynamoDB instance, make sure you have Docker and docker-compose installed and run:

```sh
$> make testenv
```

The DynamoDB API will be available at `http://localhost:8000`.

## DynamoDB Shell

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