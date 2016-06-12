This tutorial is to be used for quick reference and to help first time users get started right away. For complete overview of the library use the [official documentation](https://github.com/vitaly-t/pg-promise).

* [Basics](#basics)
  - [Simple SELECT](#simple-select)
  - [Simple INSERT](#simple-insert)
  - [INSERT with Result](#insert-with-result)
  - [Functions & Procedures](#functions--procedures)
  - [Prepared Statements](#prepared-statements)
  - [Parameterized Queries](#parameterized-queries)
  - [Raw Result](#raw-result)
* [Parameters](#parameters)
  - [Single Parameter](#single-parameter)
  - [Multiple Parameters](#multiple-parameters)
  - [Named Parameters](#named-parameters)
  - [Parameters-Functions](#parameters-functions)
  - [Raw Text](#raw-text)
  - [Open Values](#open-values)
  - [SQL Names](#sql-names)
  - [Passing Arrays](#passing-arrays)
* [Tasks](#tasks)
* [Transactions](#transactions)
  - [Simple](#simple)
  - [With Results](#with-results)
  - [Nested](#nested)
  - [Massive](#massive)
* [Streaming](#streaming)
  - [From Database](#from-database)
  - [Into Database](#into-database)
  - [Mixing Up](#mixing-up)
* [Other Recipes](#other-recipes)
  - [LISTEN / NOTIFY](#listen--notify)
  - [WHERE col IN (values)](#where-col-in-values)
  - [INSERT Special Numbers](#insert-special-numbers)
  - [INSERT Binary](#insert-binary)
  - [INSERT JSON](#insert-json)
* [Event Monitoring](#event-monitoring)

## Basics

Query method names reflect how many rows the query is expected to return: [none], [one], [many], [oneOrNone], [manyOrNone] = [any]. Do not confuse it with the number of rows affected by the query, which is a different thing.

There is also a generic [query] method, plus a few specialized methods: [result], [task], [tx], [stream], [map] and [each]. And while inside a task or transaction, there are additional methods [batch], [sequence] and [page].

The protocol is fully customizable / extendable via event [extend].

You can use the [complete examples](https://github.com/vitaly-t/pg-promise/tree/master/examples) for a quick copy'n paste of the code snippets provided here. For all recommended reads see the [project's WiKi](https://github.com/vitaly-t/pg-promise/wiki).

#### Simple SELECT
```javascript
db.any("select * from users where active=$1", [true])
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        // error;
    });
```
See: [any]

#### Simple INSERT
```javascript
db.none("insert into users(name, active) values($1, $2)", ['John', true])
    .then(function () {
        // success;
    })
    .catch(function (error) {
        // error;
    });
```
See: [none]

#### INSERT with result
```javascript
db.one("insert into users(name, active) values($1, $2) returning id", ['John', true])
    .then(function (data) {
        console.log(data.id); // print new user id;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error); // print error;
    });
```
See: [one]

#### Functions & Procedures
```javascript
db.func('myFuncName', [123, new Date()])
    .then(function (data) {
        console.log("DATA:", data); // print data;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error); // print the error;
    });
```
See: [func]

```javascript
db.proc('myProcName', [123, new Date()])
    .then(function (data) {
        console.log("DATA:", data); // print data, if any;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error); // print the error;
    });
```
See: [proc]

#### Prepared Statements
[Postgres Prepared Statements](http://www.postgresql.org/docs/9.4/static/sql-prepare.html) serve two purposes:
 1. Performance optimization (for complex queries only), via cached execution plan;
 2. [SQL injection](https://en.wikipedia.org/wiki/SQL_injection) prevention, as data and queries are passed in separately.

Using the [syntax supported by node-postgres](https://github.com/brianc/node-postgres/wiki/Prepared-Statements):

```javascript
db.one({
    name: "find-user",
    text: "select * from users where id = $1", // can also be a QueryFile object
    values: [1]
})
    .then(function (user) {
        // user found;
    })
    .catch(function (error) {
        // error;    
    });
```
See also: [PreparedStatement], [QueryFile].

#### Parameterized Queries

Using the [syntax supported by node-postgres](https://github.com/brianc/node-postgres/wiki/Prepared-Statements#parameterized-queries):

```javascript
db.one({
    text: "select * from users where id = $1", // can also be a QueryFile object
    values: [1]
})
    .then(function (user) {
        // user found;
    })
    .catch(function (error) {
        // error;    
    });
```
See also: [ParameterizedQuery], [QueryFile].

#### Raw Result

When you want to access the original [Result](https://github.com/brianc/node-postgres/blob/master/lib/result.js#L6) object for properties like [rowCount](https://github.com/brianc/node-postgres/blob/master/lib/result.js#L8) (number of affected rows) or the [fields](https://github.com/brianc/node-postgres/blob/master/lib/result.js#L11) (column details), use method `result(query, values)` to bypass the result verification and resolve with the [Result](https://github.com/brianc/node-postgres/blob/master/lib/result.js#L6) object passed from [PG](https://github.com/brianc/node-postgres).
```javascript
// delete all inactive users;
db.result("delete from users where active = $1", false)
    .then(function (result) {
        // rowCount = number of rows affected by the query
        console.log(result.rowCount); // print how many records were deleted;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
See: [result]

## Parameters

#### Single Parameter

```javascript
db.one("select * from users where id=$1", 123)
    .then(function (user) {
        console.log(user); // print user object;
    })
    .catch(function (error) {
        // error;    
    });
```

#### Multiple Parameters
```javascript
db.any("select * from users where created < $1 and active = $2", [new Date(), true])
    .then(function (data) {
        console.log("DATA:", data); // print data;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error); // print the error;
    });
```

#### Named Parameters

[Named Parameters](https://github.com/vitaly-t/pg-promise#named-parameters) are defined using syntax `$*propName*`, where `*` is any of the following open-close pairs: `{}`, `()`, `[]`, `<>`, `//`, so you can use one to your liking, but remember that `${}` is reserved by ES6 template strings.

```javascript
db.any("select * from users where name = ${name} and active = $/active/",
    {
        name: 'John',
        active: true
    })
    .then(function (data) {
        console.log("DATA:", data); // print data;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error); // print the error;
    });
```
Property with name `this` refers to the formatting object itself, to be injected as a JSON-formatted string (see [this reference](https://github.com/vitaly-t/pg-promise#this-reference)).

Combinations of different open-close symbols are not allowed.

#### Parameters-Functions

```javascript
var account = {
    balance: 123.45,
    expenses: 2.7,
    margin: 0.1,
    total: function () {
        var t = this.balance + this.expenses;
        return this.margin ? (t + t * this.margin / 10) : t;
    }
};

db.none("insert into activity values(${balance}, ${total})", account)
    .then(function () {
        // success;
    })
    .catch(function (error) {
        // error;
    });
```
Functions are good for returning any type of value that needs to be created in-line.

#### Raw Text

[Raw (pre-formatted) text](https://github.com/vitaly-t/pg-promise#raw-text) is injected by adding either `:raw` or symbol `^` to the end of the variable name:

* `$1:raw, $2:raw,...` or `$*propName:raw*`
* `$1^, $2^,...` or `$*propName^*`

where `*` is any of: `{}`, `()`, `[]`, `<>`, `//`.

Unlike a regular variable, the value for a raw-text variable:
* doesn't get inner single-quotes fixed (replaced with two);
* isn't wrapped in single quotes;
* cannot be `null`;
* cannot be `undefined` inside array of parameters or as an object property.

#### Open Values

Added in version 3.4.0, [Open Values] simplify string concatenation for escaped values.

[Open Values](https://github.com/vitaly-t/pg-promise#open-values) are injected by adding either `:value` or symbol `#` to the end of the variable name:

* `$1:value, $2:value,...` or `$*propName:value*`
* `$1#, $2#,...` or `$*propName#*`

where `*` is any of: `{}`, `()`, `[]`, `<>`, `//`.

```javascript
// using variable $1#
db.any("select * from users where name like '%$1#%'", "John")
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        // error;
    });
```

Unlike a regular variable, an open-value variable:
* isn't wrapped in single quotes;
* cannot be `null`;
* cannot be `undefined` inside array of parameters or as an object property.

#### SQL Names

[SQL Names] and identifiers should be formatted using either `:name` or the `~` (tilde):

* `$1:name`, `$2:name`, or `${propName:name}`
* `$1~`, `$2~`, or `${propName~}`

```js
db.any('INSERT INTO $1~($2~) VALUES(...)', ['Table Name', 'Column Name']);
// => INSERT INTO "Table Name"("Column Name") VALUES(...)

db.any('SELECT ${column~} FROM ${table~}', {
    column: 'Column Name',
    table: 'Table Name'
});
// => SELECT "Column Name" FROM "Table Name"
```

See also: [as.name]

#### Passing Arrays

- as a property of an object:
```javascript
db.none("insert into data(point) values(${vector})",
    {
        // 2D array of integers: int[][];
        vector: [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
    })
    .then(function () {
        // success;
    })
    .catch(function (error) {
        // error;
    });
```

- as an element inside the array of parameters:
```javascript
db.none("insert into data(labels) values($1)",
    [
        // 3D array of strings: text[][][];
        [[['one'], ['two']], [['three'], ['four']]]
    ])
    .then(function () {
        // success;
    })
    .catch(function (error) {
        // error;    
    });
```
You can also pass an array as the return result from a function, if the array needs to be created in-line.

## Tasks

[Tasks](https://github.com/vitaly-t/pg-promise#tasks) are to simplify the use of [Shared Connections](https://github.com/vitaly-t/pg-promise#shared-connections) when executing a chain of queries that are not part of a transaction. Also see [workflows](https://github.com/vitaly-t/pg-promise/wiki/Workflows).

```js
db.task(function (t) {
        // this = t = task protocol context;
        // this.ctx = task config + state context;
        return t.one("select * from users where id=$1", 123)
            .then(function (user) {
                return t.any("select * from events where login=$1", user.name);
            });
    })
    .then(function (events) {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);    
    });
```
The same example, using [ES6 generators]:
```js
db.task(function * (t) {
        // this = t = task protocol context;
        // this.ctx = task config + state context;
        let user = yield t.one("select * from users where id=$1", 123);
        return yield t.any("select * from events where login=$1", user.name);
    })
    .then(function (events) {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
A [task](https://github.com/vitaly-t/pg-promise#tasks) is very similar to a transaction, without the `BEGIN`->`COMMIT`/`ROLLBACK` part.

## Transactions

A transaction starts with [tx], and considered a [task](https://github.com/vitaly-t/pg-promise#tasks) surrounded by `BEGIN` and `COMMIT`/`ROLLBACK` queries. Also see [batch], [workflows](https://github.com/vitaly-t/pg-promise/wiki/Workflows).

Same as for tasks, the callback can be either a simple function or an ES6 generator.

#### Simple
```javascript
db.tx(function (t) {
        // this = t = transaction protocol context;
        // this.ctx = transaction config + state context;
        return t.batch([
            t.none("update users set active=$1 where id=$2", [true, 123]),
            t.none("insert into audit(status, id) values($1, $2)", ['active', 123])
        ]);
    })
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```

#### With Results
```javascript
db.tx(function (t) {
        // this = t = transaction protocol context;
        // this.ctx = transaction config + state context;
        return t.batch([
            t.one("insert into users(name) values($1) returning id", "John"),
            t.one("insert into events(code) values($1) returning id", 123)
        ]);
    })
    // using .spread(function(user, event)) is best here, if supported;
    .then(function (data) {
        console.log(data[0].id); // print new user id;
        console.log(data[1].id); // print new event id;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);    
    });
```

#### Nested
```javascript
db.tx(function (t1) {
        // this = t1 = transaction protocol context;
        // this.ctx = transaction config + state context;
        return this.batch([
            t1.none("update users set active=$1 where id=$2", [true, 123]),
            t1.none("insert into audit(status, id) values($1, $2)", ['active', 123]),
            t1.tx(function (t2) {
                // t2 = this != t1
                return this.batch([
                    t2.one("insert into users(name) values($1) returning id", "John"),
                    t2.one("insert into events(code) values($1) returning id", 123)
                ]);
            })
        ]);
    })
    .then(function (data) {
        console.log(data[2][0].id); // print new user id;
        console.log(data[2][1].id); // print new event id;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
NOTE: You can use `this` instead of parameters `t1` and `t2`.

And if [Bluebird](https://github.com/petkaantonov/bluebird) is your promise library, you can replace the last `then` section with:
```javascript
    .get(2)
    .spread(function (user, event) {
        console.log(user.id); // print new user id;
        console.log(event.id); // print new event id;
    })
```
Please be aware of the [limitations](https://github.com/vitaly-t/pg-promise#limitations) in the nested transactions support.

#### Massive

Use method [sequence] when executing massive transactions, like bulk inserts, with way over 1,000 records.

```javascript
function source(index) {   
    // create and return a promise object dynamically,
    // based on the index passed;
    if (index < 100000) {
        return this.any('insert into test(name) values($1)', 'name-' + index);
    }
    // returning or resolving with undefined ends the sequence;
    // throwing an error will result in a reject;
}

db.tx(function (t) {
    // t = this;
    return this.sequence(source);
})
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
The same example, but using ES6 generators, and with preset `limit`:
```js
function * source(index) {
    return yield this.any('insert into test(name) values($1)', 'name-' + index);
}

db.tx(t=> {
        // t = this;
        return this.sequence(source, {limit: 100000});
    })
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```

Note that we use `this.any` as opposed to `this.none` only because `this.none` resolves with `nothing`, which in this case terminates the sequence.

For super-massive transactions support (millions of queries), see chapter [Synchronous Transactions](https://github.com/vitaly-t/pg-promise#synchronous-transactions). 

**UPDATE:** Article [Performance Boost] offers a newer and way better-performing approach.

## Streaming

#### From Database

You can use [pg-query-stream](https://github.com/brianc/node-pg-query-stream) - high-performance, read-only query streaming via cursor (doesn't work with [pgNative] option). Its [code example](https://github.com/brianc/node-pg-query-stream#use) can be re-implemented via **pg-promise** as follows:

```javascript
var QueryStream = require('pg-query-stream');
var JSONStream = require('JSONStream');

// you can also use pgp.as.format(query, values, options)
// to format queries properly, via pg-promise;
var qs = new QueryStream('select * from users');

db.stream(qs, function (s) {
        // initiate streaming into the console:
        s.pipe(JSONStream.stringify()).pipe(process.stdout);
    })
    .then(function (data) {
        console.log("Total rows processed:", data.processed,
            "Duration in milliseconds:", data.duration);
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
This can be very useful for large data outputs, like table exports. See [stream].

#### Into Database

If you want to stream data into the database, have a look at [stream](https://github.com/vitaly-t/spex/blob/master/docs/concept/stream.md) support within the [spex](https://github.com/vitaly-t/spex) library. Here's an example:

```javascript
var spex = require('spex')(Promise);
var fs = require('fs');

var rs = fs.createReadStream('primes.txt');

function receiver(_, data) {
    
    function source(index) {
        if (index < data.length) {
            return data[index];
        }
    }

    function dest(index, data) {
        return this.none('insert into primes values($1)', data);
    }

    return this.sequence(source, dest);
}

db.tx(function () {
    return spex.stream.read.call(this, rs, receiver);
})
    .then(function (data) {
        console.log("DATA:", data);
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```

And you should be aware of the considerations made in the [Performance Boost].

#### Mixing Up

Let's throw in together pg-promise streaming + [stream reading](https://github.com/vitaly-t/spex/blob/master/docs/concept/stream.md) within [spex](https://github.com/vitaly-t/spex) and output the list of users into the console. The code example will look like this:

```javascript
var spex = require('spex')(Promise);
var QueryStream = require('pg-query-stream');

var qs = new QueryStream('select * from users');

function receiver(_, data) {
    console.log("USER:", data[0]);
}

db.stream(qs, function (s) {
        return spex.stream.read(s, receiver);
    })
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```

## Other Recipes

#### LISTEN / NOTIFY

* Temporary listener, using the connection pool: listening will stop when the connection pool releases the physical connection, due to inactivity (see [poolIdleTimeout]) or a connectivity error.

```js
var sco; // shared connection object

db.connect()
    .then(obj=> {
        sco = obj;
        sco.client.on('notification', data => {
            console.log('Received:', data);
            // data.payload = 'my payload string'
        });
        return sco.none('LISTEN $1~', 'my-channel');
    })
    .catch(error=> {
        console.log('Error:', error);
    })
    .finally(()=> {
        if (sco) {
            sco.done(); // releasing the connection back to the pool
        }
    });
```

Sending a notification:

```js
db.none("NOTIFY $1~, $2", ['my-channel', 'my payload string'])
    .then(()=> {
        console.log('Notification sent.');
    })
    .catch(error=> {
        console.log('NOTIFY error:', error);
    });
```

* Permanent listener, outside of the connection pool: listening will never stop, unless the physical connection fails, or if you call `sco.done()` to release it.

```js
db.connect({direct: true})
    .then(sco=> {
        sco.client.on('notification', data => {
            console.log('Received:', data);
            // data.payload = 'my payload string'
        });
        return sco.none('LISTEN $1~', 'my-channel');
    })
    .catch(error=> {
        console.log('Error:', error);
    });
```
i.e. the difference is that we use `{direct: true}` to create a separate `Client`, plus we never release the connection. 

However, we can still save `sco` and call `sco.done()` at some point, if we want to shut down the channel. For example, if the physical connection fails, you will need to re-create the connection and set up your listeners again.

See also: [connect], [UNLISTEN]

#### WHERE col IN (values)
```js
var data = [1, 'two', 3, 'four'];
```
* through direct conversion:
```js
db.any("SELECT * FROM table WHERE id IN ($1^)", pgp.as.csv(data))
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
* by overriding the type (v.3.2.1 and later):
```js
db.any("SELECT * FROM table WHERE id IN ($1:csv)", [data])
    .then(function (data) {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
NOTE: With this approach `data` has to be inside an array.

#### INSERT Special Numbers
Floating-point types can accept special strings: `NaN`, `+Infinity` and `-Infinity`:
```javascript
db.none("insert into test values($1, $2, $3, $4)", [123, NaN, 1/0, -1/0])
    .then(function () {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
// This will execute the following query:
// insert into test values(123, 'NaN', '+Infinity', '-Infinity')
```

#### INSERT Binary

```js
var fs = require('fs');

// read in image in raw format (as type Buffer):
fs.readFile('image.jpg', function (err, imgData) {
    // inserting data into column 'img' of type 'bytea':
    db.none('insert into images(img) values ($1)', imgData)
        .then(function () {
            // success;
        })
        .catch(function (error) {
            console.log("ERROR:", error.message || error);
        });
});
```

#### INSERT JSON
```javascript
var user = {
    name: "John",
    age: 30,
    active: true
};
```
* as an array element:
```javascript
// 'info' column is of type json;
db.none("insert into users(info) values($1)", [user])
    .then(function () {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
* as an object property:
```javascript
db.none("insert into users(info) values(${obj})", {
    obj: user
})
    .then(function () {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```
* via [`this` reference](https://github.com/vitaly-t/pg-promise#this-reference):
```javascript
db.none("insert into users(info) values(${this})", user)
    .then(function () {
        // success;
    })
    .catch(function (error) {
        console.log("ERROR:", error.message || error);
    });
```

## Event Monitoring

This library provides a flexible [event system](https://github.com/vitaly-t/pg-promise#connect) for you to be able to track every aspect of the query execution, while [pg-monitor](https://github.com/vitaly-t/pg-monitor) makes the full use of it:
[![matrix](http://s2.postimg.org/4hgqhkzih/matrix.gif)](https://github.com/vitaly-t/pg-monitor)

See [complete usage example](https://github.com/vitaly-t/pg-promise/blob/master/examples/monitor.js).

[UNLISTEN]:https://www.postgresql.org/docs/9.5/static/sql-unlisten.html
[poolIdleTimeout]:https://github.com/brianc/node-postgres/blob/master/lib/defaults.js#L31
[connect]:http://vitaly-t.github.io/pg-promise/Database.html#.connect
[map]:http://vitaly-t.github.io/pg-promise/Database.html#.map
[each]:http://vitaly-t.github.io/pg-promise/Database.html#.each
[extend]:http://vitaly-t.github.io/pg-promise/global.html#event:extend
[as.name]:http://vitaly-t.github.io/pg-promise/formatting.html#.name
[QueryFile]:http://vitaly-t.github.io/pg-promise/QueryFile.html
[ParameterizedQuery]:http://vitaly-t.github.io/pg-promise/ParameterizedQuery.html
[PreparedStatement]:http://vitaly-t.github.io/pg-promise/PreparedStatement.html
[pgNative]:http://vitaly-t.github.io/pg-promise/module-pg-promise.html
[Open Values]:https://github.com/vitaly-t/pg-promise#open-values
[SQL Names]:https://github.com/vitaly-t/pg-promise#sql-names
[task]:http://vitaly-t.github.io/pg-promise/Database.html#.task
[tx]:http://vitaly-t.github.io/pg-promise/Database.html#.tx
[func]:http://vitaly-t.github.io/pg-promise/Database.html#.func
[proc]:http://vitaly-t.github.io/pg-promise/Database.html#.proc
[query]:http://vitaly-t.github.io/pg-promise/Database.html#.query
[none]:http://vitaly-t.github.io/pg-promise/Database.html#.none
[one]:http://vitaly-t.github.io/pg-promise/Database.html#.one
[many]:http://vitaly-t.github.io/pg-promise/Database.html#.many
[oneOrNone]:http://vitaly-t.github.io/pg-promise/Database.html#.oneOrNone
[manyOrNone]:http://vitaly-t.github.io/pg-promise/Database.html#.manyOrNone
[any]:http://vitaly-t.github.io/pg-promise/Database.html#.any
[result]:http://vitaly-t.github.io/pg-promise/Database.html#.result
[stream]:http://vitaly-t.github.io/pg-promise/Database.html#.stream
[batch]:http://vitaly-t.github.io/pg-promise/Task.html#.batch
[sequence]:http://vitaly-t.github.io/pg-promise/Task.html#.sequence
[page]:http://vitaly-t.github.io/pg-promise/Task.html#.page
[Generators]:https://github.com/vitaly-t/pg-promise#generators
[ES6 generators]:https://github.com/vitaly-t/pg-promise#generators
[Performance Boost]:https://github.com/vitaly-t/pg-promise/wiki/Performance-Boost