### TO-DO-s

Just some random thoughts on what else can be done to improve the library.

June 1, 2015:

- Every conversion function within `pgp.as` should convert a function-parameter into into its return value, as opposed to treating it just as a value. The resolution must be recursive, in case the function returns another function. **DONE**
- Do a large test for `sequence` / `queue`, and update Stack Overflow with the results. Possibly, publish an example here also, to be used as a reference. **DONE**
- Move callback verification for transactions to the beginning of the call, and improve the error message. **DONE**
- Simplify the main documentation: reduce the initial steps to (/*options*/)






