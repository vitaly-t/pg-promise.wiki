Connection details syntax to be used when creating a [Database] object.

Most of the connection parameters are optional. See their [default values](https://github.com/brianc/node-postgres/blob/master/lib/defaults.js).

## Configuration Object

- _string_ `host` - server name or IP address
- _number_ `port` - server port number
- _string_ `database` - database name
- _string_ `user` - user name
- _string_ `password` - user password
- _boolean_ `ssl` - use SSL (it also can be a [TSSLConfig]-like object)
- _boolean_ `binary` - binary result mode
- _string_ `client_encoding`
- _string_ `application_name`
- _string_ `fallback_application_name`
- _number_ `idleTimeoutMillis` - lifespan for unused connections
- _number_ `poolSize` - legacy property, same as `max` below
- _number_ `max` - maximum size of the connection pool
- _number_ `min` - minimum size of the connection pool
- _number_ `query_timeout` - query execution timeout
- _boolean_ `keepAlive` - keep TCP alive

etc, there are more advanced parameters - `reapIntervalMillis`, `returnToHead`, `poolLog`, `parseInputDatesAsUTC`, `rows` and `statement_timeout`. Check the [driver](https://github.com/brianc/node-postgres) for their usage.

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

Version 6.x of the library switched over to an [external connection pool] where parameter `poolSize` has been deprecated in favor of two new ones, though you can still use `poolSize` safely:

* _number_ `max` - maximum number of connections in the pool
* _number_ `min` - minimum number of connections in the pool

Setting `poolSize` = N is the same as setting `max` = N, plus `min` = 0.

## Connection String

Connection strings support only a subset of connection parameters as show below:

```
postgres://username:password@host:port/database?ssl=false&application_name=name
&fallback_application_name=name&client_encoding=encoding
```

No other connection parameters are supported.

**Example:**

```js
const db = pgp('postgres://john:pass123@localhost:5432/products');
```

See also:

* [pg-connection-string source](https://github.com/iceddev/pg-connection-string/blob/master/index.js)

[Database]:http://vitaly-t.github.io/pg-promise/Database.html
[node-postgres]:https://github.com/brianc/node-postgres
[external connection pool]:https://github.com/brianc/node-pg-pool
[TSSLConfig]:https://github.com/vitaly-t/pg-promise/blob/master/typescript/pg-subset.d.ts#L53
