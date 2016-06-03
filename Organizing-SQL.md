This document is a high-level guideline for use of external SQL files in your project.

In a small project one usually starts with in-code queries, then moving them into external SQL files, starting with the largest ones.

Type [QueryFile] is your main tool for using external SQL files, which is directly supported by all query methods of the library. For more examples see [Query Files] chapter and [pg-promise-demo].

All those examples use a statically defined structure mapped to external SQL files. However, if you are working on a large project that uses large number of SQL files, maintaining a statically defined map of those may becomes cumbersome. 

Namespace [utils] has methods for automatically generating an SQL map from a directory with SQL files, which should have them organized according to your database logic.

You can either implement a custom SQL map generation, with the help of methods [enumSql] and [objectToCode], or use the high-level method [buildSqlModule] that can generate a complete SQL module automatically.

[buildSqlModule]:http://vitaly-t.github.io/pg-promise/utils.html#.buildSqlModule
[objectToCode]:http://vitaly-t.github.io/pg-promise/utils.html#.objectToCode
[enumSql]:http://vitaly-t.github.io/pg-promise/utils.html#.enumSql
[QueryFile]:http://vitaly-t.github.io/pg-promise/QueryFile.html
[Query Files]:https://github.com/vitaly-t/pg-promise#query-files
[pg-promise-demo]:https://github.com/vitaly-t/pg-promise-demo
[utils]:http://vitaly-t.github.io/pg-promise/utils.html

