Connection details syntax to be used when creating a [Database] object.

Most of the connection parameters are optional. See their [default values](https://github.com/brianc/node-postgres/blob/master/packages/pg/lib/defaults.js). Please note that overriding defaults via `pg.defaults`
does not work for all parameters (see [#699]), and should be avoided. Instead, you should pass those parameters
with configuration object, as below.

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
- _boolean_ `allowExitOnIdle` - let process exit when pool is idle

etc, there are more advanced parameters - `reapIntervalMillis`, `returnToHead`, `poolLog`, `parseInputDatesAsUTC`, `rows` and `statement_timeout`. You can check [the driver] for their usage.

**Example:**

```js
const cn = {
    host: 'localhost',
    port: 5432,
    database: 'my-database-name',
    user: 'user-name',
    password: 'user-password',
    max: 30 // use up to 30 connections

    // "types" - in case you want to set custom type parsers on the pool level
};

const db = pgp(cn);
```

## Connection String

General syntax for connection strings is as follows:

```
postgres://username:password@host:port/database?ssl=false&application_name=name
&fallback_application_name=name&client_encoding=encoding
```

It can be passed in either directly:

```js
const db = pgp('postgres://john:pass123@localhost:5432/products');
```

or as a parameter within configuration object (which then combines the values):

```js
const cn = {
    connectionString: 'postgres://...',
    max: 30
};

const db = pgp(cn);
```

The default connection strings are limited by what [pg-connection-string] can support,
which is used by [the driver] internally.

But you can use the generic [connection-string] library instead, to let it parse any parameters you want,
and then generate your configuration object from those, as shown in [the examples](https://github.com/vitaly-t/connection-string/wiki/Adapters).

[Database]:http://vitaly-t.github.io/pg-promise/Database.html
[node-postgres]:https://github.com/brianc/node-postgres
[the driver]:https://github.com/brianc/node-postgres
[external connection pool]:https://github.com/brianc/node-pg-pool
[ISSLConfig]:https://github.com/vitaly-t/pg-promise/blob/master/typescript/pg-subset.d.ts#L62
[connection-string]:https://github.com/vitaly-t/connection-string
[#699]:https://github.com/vitaly-t/pg-promise/issues/699
[pg-connection-string]:https://github.com/iceddev/pg-connection-string
