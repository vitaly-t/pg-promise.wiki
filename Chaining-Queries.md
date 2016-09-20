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

When you want to execute more than 1 query at a time, you should formulate each such query block as a task, and then execute it either as a simple task (via method [task]), or as a transaction (via method [tx]).

```js
db.task(t=> {
    return t.one("SELECT id FROM Users WHERE name = $1", 'John')
        .then(user => {
            return t.any("SELECT * from Events WHERE userId = $1", user.id);
        });
})
    .then(events=> {
        // success
    })
    .catch(error=> {
        // error
    });
```

The key difference is that each query on the database level uses its own connection from the pool, while all queries inside a task or transaction are executed against the same connection.

If you do not follow the advised approach, chaining database-level queries rather than using tasks, your application will perform better under a small load, due to more connections allocated in parallel, but under a heavy load it will quickly deplete the connection pool, affecting performance and scalability of your application.

[task]:http://vitaly-t.github.io/pg-promise/Database.html#.task
[tx]:http://vitaly-t.github.io/pg-promise/Database.html#.tx
