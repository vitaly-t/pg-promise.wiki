**pg-promise** builds on the concept of scalable workflows, as explained below.

When you want to execute a single query, you rely on detachable connection provided automatically with every call on the database object.

When you want to execute a sequence of queries (dependent or independent), you would use a shared connection either manually, by calling `connect()` and `done()` when finished, or automatically, through tasks.

In terms of this library, a transaction is just a task wrapped in additional queries:

* Execute `BEGIN`
* Execute the task
* Execute `COMMIT`, if the task resolved, or `ROLLBACK`, if the task rejected.



