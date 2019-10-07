`Node.js` v10.4 made support for type [BigInt] official, and `pg-promise` v9.3 started supporting it.

This means that explicit type conversion from strings into something else by the client is no longer necessary ([see this popular question](https://stackoverflow.com/questions/39168501/pg-promise-returns-integers-as-strings)) in either directions.

### Receiving Data

In order to make the driver feed PostreSQL 64-bit types (such as `BIGINT` and `BIGSERIAL`) as [BigInt], rather than strings, you need to set the corresponding type parser:

```js
pgp.pg.types.setTypeParser(20, BigInt); // Type Id 20 = BIGINT | BIGSERIAL
```

**test:**

```js
await db.one('SELECT 123::bigint as value'); //=> {value: 123n}
```

And if you are planning to execute queries that return an array of [BigInt]-s, you will need a separate type parser for that:

```js
// 1016 = Type Id for arrays of BigInt values
const parseBigIntArray = pgp.pg.types.getTypeParser(1016);
pgp.pg.types.setTypeParser(1016, a => parseBigIntArray(a).map(BigInt));
```

**test:**

```js
await db.one('SELECT ARRAY[1, 2]::bigint[] as value'); //=> {value: [1n, 2n]}
```

### Sending Data

Query-formatting engine in `pg-promise` has been upgraded to support [BigInt] everywhere.

It means you can now supply [BigInt] as a formatting value for any query, and it is supported
by all [Formatting Filters].

**example:**

```js
pgp.as.format('${this:csv}', {
    small: 1234567890123456789,
    large: 1234567890123456789n
});
//=> 1234567890123456800,1234567890123456789
```

In the example above you can see that a regular `number` gets value rounded, because it is limited by 53 bits, while the second one is using full 64 bits.



> To be continued...

[BigInt]:https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt
[Formatting Filters]:https://github.com/vitaly-t/pg-promise#formatting-filters
