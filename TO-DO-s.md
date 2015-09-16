### TO-DO-s

Just some random thoughts on what else can be done to improve the library.

Updated: Sep 16, 2015;

Custom Type Formatting is to be improved, to support basic types also, not just objects.

Extend verification in fomatAs.object to use `if(!(prop in obj) && obj[prop] === undefined)`, to support non-enumerable object properties. Test first that they are being skipped.
