## Learn by example


## WHERE IN (values)
```javascript
var data = [1, 2, 3, 4];
db.query("SELECT * FROM bla WHERE val IN (" + pgp.as.csv(data) + ")")
    .then(function (data) {
        console.log(data); // print data;
    }, function (reason) {
        console.log(reason); // print error;
    });
```

## Transaction
```javascript
db.tx(function (t) {
    return promise.all([
        t.query("update users set active=$1 where id=$2", [true, 123]),
        t.query("insert into audit(event, id) values($1,$2)",
            ['user active', 123])
    ]);
})
    .then(function (data) {
        // success;
    }, function (reason) {
        // error;
    });
```

