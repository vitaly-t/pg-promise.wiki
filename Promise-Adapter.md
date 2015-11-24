Version 2.4.0 of the library added support for [PromiseAdapter], which can take any promise library that doesn't implement a recognizable promise signature, and make it usable with **pg-promise**.

The adapter's type [PromiseAdapter] is exposed by the library as `pgp.PromiseAdapter`, and as explained in the [adapter's documentation], it only requires implementation of three basic promise functions: `create`, `resolve` and `reject`. See the example below.

It is easier to understand what implementation an adapter requires, if we implement it for a promise library that's already fully compliant, and doesn't need an adapter, like ES6 Promise:

```js
var pgpLib = require('pg-promise');
var PromiseAdapter = pgpLib.PromiseAdapter;

function create(func) {
    return new Promise(func);
}

function resolve(value) {
    return Promise.resolve(value);
}

function reject(reason) {
    return Promise.reject(reason);
}

var options = {
    promiseLib: new PromiseAdapter(create, resolve, reject)
};

var pgp = pgpLib(options);
```

See also: [promiseLib](https://github.com/vitaly-t/pg-promise#promiselib) documentation.

[PromiseAdapter]:https://github.com/vitaly-t/pg-promise/blob/master/API/adapter.md
[adapter's documentation]:https://github.com/vitaly-t/pg-promise/blob/master/API/adapter.md
