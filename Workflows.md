When executing a single query, you should use query methods of the database object directly:

```javascript
db.one("select * from users where id = $1", 123)
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        // error;
    });
```

When you want to execute more than 1 query at a time, you should formulate it as a task, and then execute it either as a simple task (method [task]), or as a transaction (method [tx]).

The key difference is that each query on the database level uses its own connection from the pool, while all queries inside a task or transaction are executed against the same connection.

If you do not follow the advised approach, chaining database-level queries rather than using tasks, your application will perform better under a small load, due to more connections allocated in parallel, but under a heavy load you will quickly deplete the connection pool, which in turn will drop both performance and scalability of your application.

Note that transactions are to be chosen over the tasks only where they are a definitive necessity, because unlike regular tasks, they are blocking operations.



use either tasks (method [task]) or transactions (method [tx]).

would use [Shared Connections](https://github.com/vitaly-t/pg-promise#shared-connections) either manually or automatically (recommended way):
* Manual mode means that you use `connect()` in the beginning, then execute the chain of queries, and call `done()` when finished. This is however the old method, and the automatic method via tasks is the recommended one, as one that's much less error-prone.
* Automatic mode is via [Tasks](https://github.com/vitaly-t/pg-promise#tasks) that manages the connection for you:

```javascript
function MyTask(t) {
    // t = this;
    return t.one("select [name] from users where id=$1", 123)
        .then(function (data) {
            return t.any("select * from events where login=$1", data.name);
        });
}

db.task(myTask)
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        // error;
    });
```

#### Transactions

Transactions in this library are just [Tasks](https://github.com/vitaly-t/pg-promise#tasks) with extra queries around them:

* Execute `BEGIN`
* Execute the task
* Execute `COMMIT`, if the task resolved, or `ROLLBACK`, if the task rejected.

Other than that, they are treated exactly as tasks:

```javascript
function MyTransaction(t) {
    // t = this;
    return t.one("select [name] from users where id=$1", 123)
        .then(function (data) {
            return t.any("select * from events where login=$1", data.name);
        });
}

db.tx(MyTransaction)
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        // error;
    });
```

#### Tags

Everything in the library is exposed via a flexible system of events, each providing a complete context. Tags extend such context for tasks and transactions, so they can be easily tracked and logged with complete detail.

Tags can be provided in 3 different ways, with a certain priority.

The top priority is when the `tag` is provided in-line during task or transaction execution:

```javascript
db.task("myTask", function(){
    // return result - promise;
});

db.tx("myTransaction", function(){
    // return result - promise;
});
```
i.e. the `tag` is inserted just before the callback function (for better code readability).

The second priority is when your callback function has its default `tag` set:

```javascript
function myTask(t){
    // return promise-result;
}
myTask.tag = "MyTaskFunction"; // default tag for the task;
```

When no `tag` is provided via the previous methods, the library will attempt to use the name of the callback function. In the example above, if we skip `myTask.tag = "MyTaskFunction";`, then it is the same as having `myTask.tag = "myTask";` instead. And if the callback function is nameless, only then there will be no tag provided.

When handling events [task](https://github.com/vitaly-t/pg-promise#task), [transact](https://github.com/vitaly-t/pg-promise#transact), [query](https://github.com/vitaly-t/pg-promise#query) and [receive](https://github.com/vitaly-t/pg-promise#receive) you are given the complete context, including the `tag`, to allow detailed, context-linked logging.

Example:
```javascript
// Initialization Options;
var options = {
    query: function (e) {
        if (e.ctx) {
            // e.ctx.tag - is the tag set;
            // the query is part of a task or transaction;
            if (e.ctx.isTX) {
                // log the transaction details;
            } else {
                // log the task details;
            }
        }
        console.log("QUERY:", e.query);
    },
    task: function (e) {
        if (e.ctx.finish) {
            console.log("Task/Finish:", e.ctx.tag);
        } else {
            console.log("Task/Start:", e.ctx.tag);
        }
    },
    transact: function (e) {
        if (e.ctx.finish) {
            console.log("TX/Finish:", e.ctx.tag);
        } else {
            console.log("TX/Start:", e.ctx.tag);
        }
    }
};
```

While in most cases for your `tag` you would use just a text string for logging, the `tag` can in fact be of any type, the library doesn't care what the `tag` really is.

Handling and formatting all the query-related events can become a daunting task, and therefore it is very recommended that you use [pg-monitor] for that.

And if you want to use a custom `tag` object, while allowing [pg-monitor] to log it as a text string, simply have that object implement function `toString` that would return the tag's name for the logging.

[pg-monitor]:https://github.com/vitaly-t/pg-monitor