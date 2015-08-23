This library builds on the concept of scalable workflows, as explained below.

When you want to execute a single query, you rely on [detachable connection](https://github.com/vitaly-t/pg-promise#detached-connections) provided automatically with every call on the database object.

```javascript
db.one("select * from users where id=$1", 123)
    .then(function (data) {
        // success;
    }, function (reason) {
        // error;
    });
```

When you want to execute a sequence of queries (dependent or independent), you would use a [shared connection](https://github.com/vitaly-t/pg-promise#shared-connections) either manually, by calling `connect()` and `done()` when finished, or automatically - through [tasks](https://github.com/vitaly-t/pg-promise#tasks).

In terms of this library, a transaction is just a task wrapped in additional queries:

* Execute `BEGIN`
* Execute the task
* Execute `COMMIT`, if the task resolved, or `ROLLBACK`, if the task rejected.


