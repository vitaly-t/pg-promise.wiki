Examples of how to do data imports, i.e. inserting many records of the same kind.

When inserting anything more than 1 record, you should use type [ColumnSet] to generate multi-row insert queries that are significantly better performing than single-row inserts. See [Performance Boost] for explanations.

Proper way to do massive inserts:

```js
const pgp = require('pg-promise')({
    capSQL: true
});
    
const db = pgp(/*connection details*/);
    
var cs = new pgp.helpers.ColumnSet([
    'id',
    {name: 'points', cast: 'double precision[]'},
    {name: 'mid', cast: 'double precision[]'},
    {name: 'occurences', cast: 'json[]'}
], {table: 'currentcitynet'});
    
function getNextInsertBatch(index) {
    // retrieves the next data batch, according to the index, and returns it
    // as an array of objects. A normal batch size: 1000 - 10,000 objects,
    // depending on the size of the objects.
    //
    // returns null when there is no more data left.
}
    
db.tx('massive-insert', t => {
    return t.sequence(index => {
        const data = getNextInsertBatch(index);
        if (data) {
            const inserts = pgp.helpers.insert(data, cs);
            return t.none(inserts);
        }
     });
})
    .then(data => {
        console.log('Total batches:', data.total, ', Duration:', data.duration);
    })
    .catch(error => {
        console.log(error);
    });
```

And if `getNextInsertBatch` can only get the data asynchronously, then return a promise from it, and update the `sequence->source` callback accordingly:

```js
return t.sequence(index => {
    return getNextInsertBatch(index)
        .then(data => {
            if (data) {
                const inserts = pgp.helpers.insert(data, cs);
                return t.none(inserts);
            }
        });
});
```

Related Links:

* [tx](http://vitaly-t.github.io/pg-promise/Database.html#tx)
* [sequence](http://vitaly-t.github.io/pg-promise/Task.html#sequence) / [spex.sequence](http://vitaly-t.github.io/spex/global.html#sequence)
* [ColumnSet](http://vitaly-t.github.io/pg-promise/helpers.ColumnSet.html)
* [Multi-row insert with pg-promise](https://stackoverflow.com/questions/37300997/multi-row-insert-with-pg-promise)

[pg-promise]:https://github.com/vitaly-t/pg-promise
[Performance Boost]:https://github.com/vitaly-t/pg-promise/wiki/Performance-Boost
