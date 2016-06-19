This document is a guideline for integrating `pg-promise` into reusable libraries.

### standard approach

The standard way is by adding `pg-promise` as a dependency in your `package.json`.

**advantages:**
* can use any promise library that you like
* coding only for the referenced version of `pg-promise`
* providing your own [Initialization Options]

**disadvantages:**
* requires database connection parameters
* requires creation of a separate instance of the [Database] object

If the client module creates its own [Database] object from the same connection parameters, it will result in a duplicate [Database] object warning, as explained in the [Database API].

### recommended way

[Database API]::http://vitaly-t.github.io/pg-promise/Database.html
[Database]:http://vitaly-t.github.io/pg-promise/Database.html
[Initialization Options]:http://vitaly-t.github.io/pg-promise/module-pg-promise.html
