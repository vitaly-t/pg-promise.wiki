Connection details syntax to be used when creating a [Database] object.

Most of the connection parameters are optional. See the [default values](https://github.com/brianc/node-postgres/blob/master/lib/defaults.js).

## Configuration Object

- _string_ **host** - server name or IP address
- _number_ **port** - server port number
- _string_ **database** - database name
- _string_ **user** - user name
- _string_ **password** - user password
- _boolean_ **ssl** - use SSL
- _boolean_ **binary** - binary result mode
- _string_ **client_encoding**
- _string_ **application_name**
- _string_ **fallback_application_name**
- _number_ **poolSize** - maximum size of the connection pool
- _number_ **poolIdleTimeout** - lifespan for unused connections

**Example:**

```js
const cn = {
    host: 'localhost',
    port: 5432,
    database: 'my-database-name',
    user: 'user-name',
    password: 'user-password'
};

const db = pgp(cn);
```

See also: [Connection Parameters](https://github.com/brianc/node-postgres/wiki/Client#parameters)

## Connection String

```
postgres://username:password@host:port/database?ssl=false&application_name=name
&fallback_application_name=name
```

**Example:**

```js
const db = pgp('postgres://john:123@localhost:5432/products');
```

See also:

* [pg-connection-string source](https://github.com/iceddev/pg-connection-string/blob/master/index.js)

[Database]:http://vitaly-t.github.io/pg-promise/Database.html
[node-postgres]:https://github.com/brianc/node-postgres
