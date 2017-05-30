Here are some to-do notes that I'm keeping for myself.

---

 - Consider adding support for custom exceptions, see https://github.com/vitaly-t/pg-promise/issues/259
   UPDATE: It is a no go, as it is impossible to map event `notify` to the query that caused it.
 - Consider adding event `finish` with such query details as `duration`.
- Consider adding support for prefixes when generating `helpers.sets`.
- Add `$config` context to tasks/transactions.

### For 6.x branch

 - Need to add on `error` handler on the pool level
 - Need to optimize the connection parsing, to avoid re-doing it for the same database.

---

Last updated: April 27, 2017
