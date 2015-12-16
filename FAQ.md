* [How to access the instance of node-postgres that's used?](#how-to-access-the-instance-of-node-postgres-thats-used)
* [How to format queries without executing them?](#how-to-format-queries-without-executing-them)
* [Can I use only the query formatting from pg-promise, and nothing else?](#can-i-use-only-the-query-formatting-from-pg-
promise-and-nothing-else)
* [Why use method `batch` instead of `promise.all`?](#why-use-method-batch-instead-of-promiseall)

---
#### How to access the instance of [node-postgres] that's used?

The library exposes the instance of [node-postgres] via property `pgp.pg`.

For example, if you want to add your custom parser via [pg-types], you can do:

```js
var pgp = require('pg-promise');
var types = pgp.pg.types;
types.setTypeParser(...);
```

or to change the default size of the connection pool:

```js
var pgp = require('pg-promise');
pgp.pg.defaults.poolSize = 100;
```

---
#### How to format queries without executing them?

The library exposes all its query formatting methods to the client via namespace `pgp.as`:

```js
var pgp = require('pg-promise');
var s = pgp.as.format("SELECT * FROM table WHERE field1 = $1", 123);
console.log(s);
```
Output:
```
SELECT * FROM table WHERE field1 = 123
```

---
#### Can I use only the query formatting from [pg-promise], and nothing else?

Yes. You can load the formatting module from the library directly:

```js
var format = require('pg-promise/lib/formatting').as.format;
var s = format("SELECT * FROM table WHERE field1 = $1 AND field2 = $2", ['one', 123]);
console.log(s);
```
Output:
```
SELECT * FROM table WHERE field1 = 'one' AND field2 = 123
```
---
#### Why use method `batch` instead of `promise.all`?

When executing an array of promises-queries inside a task or transaction, it is done against the connection those methods automatically allocate in the beginning and release in the end.

If your call into `promise.all` rejects, the containing method ([task] or [tx]) closes the connection. Any query request that hasn't been settled yet will continue executing against the closed connection, resulting in errors.

It is quintessential to settle all the promises-queries created within your task or transaction, which is exactly what method [batch]() provides for an array of independent queries.


[node-postgres]:https://github.com/brianc/node-postgres
[pg-types]:https://github.com/brianc/node-pg-types
[pg-promise]:https://github.com/vitaly-t/pg-promise
[batch]:https://github.com/vitaly-t/pg-promise/tree/master/API#module_pg-promise.Task+batch
[task]:https://github.com/vitaly-t/pg-promise/tree/master/API#module_pg-promise.Database+task
[tx]:https://github.com/vitaly-t/pg-promise/tree/master/API#module_pg-promise.Database+tx
