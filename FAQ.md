* [How to access the instance of node-postgres that's used?](#how-to-access-the-instance-of-node-postgres-thats-used)
* [How to format queries without executing them?](#how-to-format-queries-without-executing-them)
* [Can I use only the query formatting from pg-promise, and nothing else?](#can-i-use-only-the-query-formatting-from-pg-promise-and-nothing-else)

<h4>How to access the instance of node-postgres that's used?</h4>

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

<h4>How to format queries without executing them?</h4>

The library exposes to the client all the methods it uses for query formatting, via namespace `pgp.as`:

```js
var pgp = require('pg-promise');
var s = pgp.as.format("SELECT * FROM table WHERE field1 = $1", 123);
console.log(s);
```
Output:
```
SELECT * FROM table WHERE field1 = 123
```

<h4>Can I use only the query formatting from pg-promise, and nothing else?</h4>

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

[node-postgres]:https://github.com/brianc/node-postgres
[pg-types]:https://github.com/brianc/node-pg-types
[pg-promise]:https://github.com/vitaly-t/pg-promise
