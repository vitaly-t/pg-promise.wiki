Connection details syntax to be used when creating a [Database] object.

Most of the connection parameters are optional. See their [default values](https://github.com/brianc/node-postgres/blob/master/packages/pg/lib/defaults.js). Please note that overriding defaults via `pg.defaults`
doesn't not work for all parameters (see [#699]), and should be avoided. Instead, you should pass those parameters
within the connection details.

## Configuration Object

- _string_ `host` - server name or IP address
- _number_ `port` - server port number
- _string_ `database` - database name
- _string_ `user` - user name
- _string_ `password` - user password, or a function that returns one
- _boolean_ `ssl` - use SSL (it also can be an [ISSLConfig]-like object)
- _boolean_ `binary` - binary result mode
- _string_ `client_encoding`
- _string_ `application_name`
- _string_ `fallback_application_name`
- _number_ `idleTimeoutMillis` - lifespan for unused connections
- _number_ `max` - maximum size of the connection pool
- _number_ `query_timeout` - query execution timeout
- _boolean_ `keepAlive` - keep TCP alive

etc, there are more advanced parameters - `reapIntervalMillis`, `returnToHead`, `poolLog`, `parseInputDatesAsUTC`, `rows` and `statement_timeout`. You can check the [driver](https://github.com/brianc/node-postgres) for their usage.

**Example:**

```js
const cn = {
    host: 'localhost',
    port: 5432,
    database: 'my-database-name',
    user: 'user-name',
    password: 'user-password',
    max: 30 // use up to 30 connections
};

const db = pgp(cn);
```

## Connection String

Connection strings support only a subset of connection parameters, as show below:

```
postgres://username:password@host:port/database?ssl=false&application_name=name
&fallback_application_name=name&client_encoding=encoding
```

That's what [pg-connection-string] allows, and is used by [the driver] internally, if you
pass it a connection string directly.

Alternatively, you can use the generic [connection-string] that can parse any parameters
for you, from which you can then format a proper connection object.

Other parameters are also supported, similar to the ones within the connection object, but
not all of them. For example, when `ssl` needs to be an object, it is not supported by the
connection string.

**Example:**

```js
const db = pgp('postgres://john:pass123@localhost:5432/products');
```

See also:

* [pg-connection-string source](https://github.com/iceddev/pg-connection-string/blob/master/index.js)

[Database]:http://vitaly-t.github.io/pg-promise/Database.html
[node-postgres]:https://github.com/brianc/node-postgres
[the driver]:https://github.com/brianc/node-postgres
[external connection pool]:https://github.com/brianc/node-pg-pool
[ISSLConfig]:https://github.com/vitaly-t/pg-promise/blob/master/typescript/pg-subset.d.ts#L62
[connection-string]:https://github.com/vitaly-t/connection-string
[#699]:https://github.com/vitaly-t/pg-promise/issues/699
[pg-connection-string]:https://github.com/iceddev/pg-connection-string
