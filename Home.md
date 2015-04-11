# Learn by Example

>This tutorial got started on April 11, 2015, and needs a bit of writing before it is ready for general use, and until it is, mistakes are quite possible.

This tutorial is to be used for quick reference and to help first time users get started right away. For complete overview of the library use the [official documentation](https://github.com/vitaly-t/pg-promise).

* [Basics](#basics)
  - [Simple SELECT](#simple-select)
  - [Simple INSERT](#simple-insert)
  - [INSERT with Result](#insert-with-result)
  - [Calling Functions](#calling-functions)
* [Parameters](#parameters)
  - [Single Parameter](#single-parameter)

## Basics

### Simple SELECT
```javascript
db.query("select * from users where active=$1", true)
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

### Simple INSERT
```javascript
db.none("insert into users(name, active) values($1, $2)", [
    'John', true
])
    .then(function () {
        // success;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

### INSERT with result
```javascript
db.one("insert into users(name, active) values($1, $2) returning id", [
    'John', true
])
    .then(function (data) {
        console.log(data.id); // print new user id;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

### Calling Functions
```javascript
db.func('findAudit', [123, new Date()])
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

## Parameters

### Single Parameter

```javascript
db.query("select * from users where id=$1", 123)
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

```javascript
db.query("select * from users where created < $1::date", new Date())
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

```javascript
db.query("select * from users where name = $1", "John")
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

### Multiple Parameters
```javascript
db.query("select * from users where id = $1 and created < $2 and active = $3",
    [123, new Date(), true])
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

### Parameter - Object

```javascript
db.query("select * from users where name = ${name} and active = ${active}",
    {
        name: 'John',
        active: true
    })
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

## WHERE IN (values)
```javascript
var data = [1, 2, 3, 4];
db.query("SELECT * FROM bla WHERE val IN (" + pgp.as.csv(data) + ")")
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

## Transaction
```javascript
db.tx(function (t) {
    return promise.all([
        t.query("update users set active=$1 where id=$2", [true, 123]),
        t.query("insert into audit(event, id) values($1,$2)",
            ['user active', 123])
    ]);
})
    .then(function (data) {
        // success;
    }, function (reason) {
        // error;
    });
```

## INSERT Binary
```javascript
var fs = require('fs');

// read in image in hex format:
fs.readFile('image.jpg', 'hex', function (err, imgData) {
    var data = '\\x' + imgData; // indicate a hex string;
    // inserting data into column 'img' of type 'bytea':
    db.query('insert into images (img) values ($1)', data)
        .then(function () {
            // success;
        }, function (reason) {
            console.log(reason); // print why it failed;
        });
});
```