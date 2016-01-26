Does your app have to frequently insert many records of the same type?

If so, this article is definitely for you. Forget anything you know about speed optimization, this is one and only approach to boost your inserts to 10-100 times the performance.

## The Problem

In at least 99% of all cases you will find the following to be true:

* Your query formatting is feather-like, mighty fast
* Your database server is very capable
* Your Node.js IO sucks big time

Run an insert batch, anywhere from 10 inserts to 100,000 inserts, and you will find that more than 90% of time your app spends trying to pump all those queries into the server.

And as you typically have to do this inside a transaction, everything is going through a single IO channel, and this is where you end up paying a stupendous premium.

Here's what this usually looks like:

```js
var users = []; // 10 to 10,000 of {name, age} objects  

db.tx(t=> {
        var queries = users.map(u=> {
            return pgp.as.format('INSERT INTO Users(name, age) VALUES(${name}, ${age})', u);
        });
        return t.batch(queries);
    })
    .then(data=> {
        // OK
    })
    .catch(error=> {
        // Error
    });
```
