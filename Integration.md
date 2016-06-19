This document is a guideline for integrating `pg-promise` into reusable libraries.

### standard approach

The standard way is by adding `pg-promise` as a dependency in your `package.json`.

**advantages:**
* can use any promise library that you like
* coding only for the referenced version of `pg-promise`
* providing your own [Initialization Options]

**disadvantages:**
* inconsistent use of promises (one used by the client, another one by your library)
* requires database connection parameters
* requires creation of a separate instance of the [Database] object

If the client module creates its own [Database] object from the same connection parameters, it will result in a duplicate [Database] object warning, as explained in the [Database API].

### via `db` reference

You can implement your API to take the `db` - [Database] object as a parameter, and then use it directly.

**advantages:**
* consistent use of promises, i.e. you continue using the promise library as configured by the client
* no duplicate database objects, optimal use of the connection and event listeners

**disadvantages:**
* cannot set your own [Initialization Options], and if you try - you can break the client's code
* can only use the standard [Promises/A+] API, as exposed via `db.$config.promise`

[Promises/A+]:https://promisesaplus.com/
[Database API]:http://vitaly-t.github.io/pg-promise/Database.html
[Database]:http://vitaly-t.github.io/pg-promise/Database.html
[Initialization Options]:http://vitaly-t.github.io/pg-promise/module-pg-promise.html
