Consider extending method `result` with the third optional parameter - a callback function.

When specified, it would change the way query is executed, relying on events `row` + `end` + `error` instead.

The callback would take parameters:

* `row` - the row received
* `index` - row index

I need to find out if there is any performance benefit in using the events sub-system of the `pg` library.

UPDATE: According to the following, it is not worth it: https://github.com/brianc/node-postgres/issues/814


