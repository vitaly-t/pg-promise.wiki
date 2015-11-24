Version 2.4.0 of the library added support for [PromiseAdapter], which can take any promise library that doesn't implement a recognizable promise signature, and make it usable with **pg-promise**.

The adapter's type [PromiseAdapter] is exposed by the library as `pgp.PromiseAdapter`, and as explained in the [adapter's documentation], it only requires implementation of three basic promise functions: `create`, `resolve` and `reject`. See the examples below.




[PromiseAdapter]:https://github.com/vitaly-t/pg-promise/blob/master/API/adapter.md
[adapter's documentation]:https://github.com/vitaly-t/pg-promise/blob/master/API/adapter.md
