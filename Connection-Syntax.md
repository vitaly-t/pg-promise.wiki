Database connection syntax, exactly as supported by [node-postgres], nothing extra.


**Configuration Object**

```js
{
    host: 'localhost',       // server name or IP address
    port: 5432,              // server port number
    database: 'my_db_name',  // database name
    user: 'user_name',       // user name
    password: 'password',    // user password

    // advanced properties:

    ssl: false,
    binary: false,
    client_encoding: "",
    application_name: undefined,
    fallback_application_name: undefined,
    isDomainSocket: false
};
```

For all default values see [pg.defaults](https://github.com/brianc/node-postgres/blob/master/lib/defaults.js)

**Standard Connection String**

```
postgres://username:password@host:port/database?ssl=false&application_name=name
&fallback_application_name=name
```

**Socket Connection String**

```
socket://username:password@host:port/database?ssl=false&application_name=name
&client_encoding=encoding&fallback_application_name=name
```
See also: [pg-connection-string source](https://github.com/iceddev/pg-connection-string/blob/master/index.js)

[node-postgres]:https://github.com/brianc/node-postgres
