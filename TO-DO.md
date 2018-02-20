Here are some to-do notes that I'm keeping for myself.

---

* Need to refactor how errors are thrown everywhere, as many of them are just thrown, and no `error` event notification.
* Fix the stream code + tests. It seems that the `error` event is never sent for stream, for the reason above, i.e. `Task.query` simply throws an error, and that's it.
* Make errors about `loose query` consistent, as it now has 2 different errors instead, see `Database.connect`.
* Fix stream tests.

---

Last updated: Feb 18, 2018
