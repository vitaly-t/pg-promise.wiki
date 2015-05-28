Like most of the libraries published on Github, this one was created as part of a project, before it was redesigned into a separate reusable module it is now.

However, its purpose never strayed from the original – allow use of [node-postgres](https://github.com/brianc/node-postgres) without the complexity associated with connections + transactions management, with help of promises as the well-known and robust standard.

The focus here is on simplicity and ease of maintainability. There is no learning curve involved, it is all standard, and natural SQL is self-explanatory, so you can get back to your old project at any point, or let somebody else do it, without the necessity of learning something new, as opposed to all the ORM-s out there.
This library simply takes [node-postgres](https://github.com/brianc/node-postgres) and addresses its key problems, with help of promises, and that is it. In time though, as a plus, it was able to offer a more flexible query-formatting platform than the original library.

In conclusion, if you are familiar with PostgreSQL, this library will give you the easiest and quickest start at using it from Node JS, while avoiding from the beginning all the typical mistakes people do when trying to use the original [node-postgres](https://github.com/brianc/node-postgres) module.


