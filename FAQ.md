* [How to access the instance of node-postgres that's used?](user-content-q1)
* [How to format queries without executing them?](user-content-q1)
* [Can I use only the query formatting from pg-promise, and nothing else?](user-content-q1)

<h5 name="q1">How to access the instance of node-postgres that's used?</h5>
<h5 name="q2">How to format queries without executing them?</h5>
<h5 name="q3">Can I use only the query formatting from pg-promise, and nothing else?</h5>

**Yes.** You can load the formatting module from the library directly:

```js
var format = require('pg-promise/lib/formatting').as.format;
var s = format("SELECT * FROM table WHERE field1 = $1 AND field2 = $2", ['one', 123]);
console.log(s);
```
**Output:**
SELECT * FROM table WHERE field1 = 'one' AND field2 = 123
