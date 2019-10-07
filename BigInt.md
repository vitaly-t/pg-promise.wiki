`Node.js` v10.4 made support for type [BigInt] official, and `pg-promise` v9.3 started supporting it.

This means type conversion from strings into something else by the client is no longer necessary ([see this popular question](https://stackoverflow.com/questions/39168501/pg-promise-returns-integers-as-strings)).

In order to make the driver feed PostreSQL 64-bit types (such as `BIGINT` and `BIGSERIAL`) as [BigInt], rather than strings, you need to enable the corresponding type conversion:

```js
pgp.pg.types.setTypeParser(20, BigInt); // Type Id 20 = BIGINT | BIGSERIAL
```

This means you can both receive and send data of type [BigInt], without any conversion needed.




[BigInt]:https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt
