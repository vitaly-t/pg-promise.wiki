Version 2.4.0 of the library added support for [PromiseAdapter], which can take any promise library that doesn't implement a recognizable promise signature, and make it usable with **pg-promise**.

The adapter's type [PromiseAdapter] is exposed by the library as `pgp.PromiseAdapter`, and it only requires implementation of three basic promise functions:



this document is a work-in-progress.

[PromiseAdapter]:https://github.com/vitaly-t/pg-promise/blob/master/API/adapter.md