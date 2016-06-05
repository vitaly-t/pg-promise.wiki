Connection details syntax to be used when creating a [Database] object.

Most of the connection parameters are optional. See the [default values](https://github.com/brianc/node-postgres/blob/master/lib/defaults.js).

## Configuration Object

- _string_ **host** - server name or IP address
- _number_ **port** - server port number
- _string_ **database** - database name
- _string_ **user** - user name
- _string_ **password** - user password
- _boolean_ **ssl** - use SSL
- _boolean_ **binary**
- _string_ **client_encoding**
- _string_ **application_name**
- _string_ **fallback_application_name**
- _number_ **poolSize**

**Example:**

```js
var cn = {
    host: 'localhost',
    port: 5433,
    database: 'my-database-name',
    user: 'user-name',
    password: 'user-password'
};

var db = pgp(cn);
```

See also: [Connection Parameters](https://github.com/brianc/node-postgres/wiki/Client#parameters)

## Connection String

```
postgres://username:password@host:port/database?ssl=false&application_name=name
&fallback_application_name=name
```

**Example:**

```js
var db = pgp('postgres://john:123@localhost:5432/products');
```

See also:

* [Socket Connections](https://github.com/brianc/node-postgres/wiki/pg#parameters)
* [pg-connection-string source](https://github.com/iceddev/pg-connection-string/blob/master/index.js)

## Configuration File

**This was added in version 4.4.2.**

You can specify a configuration file path, which can be either absolute or relative to the application's entry file.

The file must be either in JSON format, containing the _Configuration Object_, or a Node.js module that exports one.

**Example of using a JSON file:**

```js
var db = pgp('./connection.json');
```

File `./connection.json` example:
```js
{
    "host": "localhost",
    "port": 5433,
    "database": "my-database-name",
    "user": "user-name",
    "password": "user-password"
}
```

**Example of using a configuration module:**

```js
var db = pgp('./connection');
```

Module `./connection.js` example:

```js
var config = {
    database: 'my-database',
    port: 5432
};

(function () {
    // dynamically set other parameters in 'config' as required
})();

module.exports = config;
```

**NOTE:** The only difference from using ` = pgp(require(path))` is how it resolves the `path` when it is relative. The standard `require` will use it as relative to the module that invokes it, while the _Configuration File_ feature will always use it as relative to the application's entry file.

[Database]:http://vitaly-t.github.io/pg-promise/Database.html
[node-postgres]:https://github.com/brianc/node-postgres
