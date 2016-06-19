This document is a guideline for integrating `pg-promise` into reusable libraries.

### standard way

The standard way is by adding `pg-promise` as a dependency in your `package.json`.

*advantages:*
* can use any promise library that you like
* coding only for the referenced version of `pg-promise`
* providing your own [Initialization Options]

*disadvantages:*
* requires database connection parameters
* 


### recommended way

[Initialization Options]:http://vitaly-t.github.io/pg-promise/module-pg-promise.html
