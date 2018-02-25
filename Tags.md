Everything in the library is exposed via a flexible system of events, each providing complete context. Tags extend such context for tasks and transactions, so they can be easily tracked and logged with complete details. Module [pg-monitor] makes the best use of tags and other details reported by `pg-promise` events.

A tag can be set either explicitly, as an option for the corresponding method, or implicitly, with a named callback function. The explicit declaration has the higher priority.

<details>
<summary><b>Explicit direct tagging</b></summary>
<br/>
An explicit tag can be passed in directly, when it is a simple <i>string</i> or <i>number</i>:

```js
db.task('my-task', t => {

});

db.tx('my-transaction', t => {

});

db.txIf('my-task-or-transaction', t => {

});
```
</details><br/>

<details>
<summary><b>Explicit property tagging</b></summary>
<br/>
The tag can be set explicitly as an option for the method.

```js
db.task({tag: 'my-task'}, t => {

});

db.tx({tag: 'my-transaction'}, t => {

});

db.txIf({tag: 'my-task-or-transaction'}, t => {

});
```

</details><br/>

<details>
<summary><b>Implicit tagging</b></summary>
<br/>

Name of the callback function implicitly sets the tag name:

```js
db.task(function myTask(t) {

});

db.tx(function myTransaction(t) {

});

db.txIf(function myTaskOrTransaction(t) {

});
```
</details><br/>

The explicit tag declaration will always override the implicit one.

When no `tag` is provided via the previous methods, the library will attempt to use the name of the callback function. In the example above, if we skip `myTask.tag = 'MyTaskFunction';`, then it is the same as having `myTask.tag = 'myTask';` instead. And if the callback function is nameless, only then there will be no tag provided.

When handling events [task](http://vitaly-t.github.io/pg-promise/global.html#event:task), [transact](http://vitaly-t.github.io/pg-promise/global.html#event:transact), [query](http://vitaly-t.github.io/pg-promise/global.html#event:query) and [receive](http://vitaly-t.github.io/pg-promise/global.html#event:receive) you are given the complete context, including the `tag`, to allow detailed, context-linked logging.

Example:

```js
// Initialization Options;
var options = {
    query: e => {
        if (e.ctx) {
            // e.ctx.tag - is the tag set;
            // the query is part of a task or transaction;
            if (e.ctx.isTX) {
                // log the transaction details;
            } else {
                // log the task details;
            }
        }
        console.log('QUERY:', e.query);
    },
    task: e => {
        if (e.ctx.finish) {
            console.log('Task/Finish:', e.ctx.tag);
        } else {
            console.log('Task/Start:', e.ctx.tag);
        }
    },
    transact: e => {
        if (e.ctx.finish) {
            console.log('TX/Finish:', e.ctx.tag);
        } else {
            console.log('TX/Start:', e.ctx.tag);
        }
    }
};
```

While in most cases for your `tag` you would use just a text string for logging, the `tag` can in fact be of any type, the library doesn't care what the `tag` really is.

Handling and formatting all the query-related events can become a daunting task, and therefore it is very recommended that you use [pg-monitor] for that.

And if you want to use a custom `tag` object, while allowing [pg-monitor] to log it as a text string, simply have that object implement function `toString` that would return the tag's name for the logging.

[pg-monitor]:https://github.com/vitaly-t/pg-monitor
[task]:http://vitaly-t.github.io/pg-promise/Database.html#task
[tx]:http://vitaly-t.github.io/pg-promise/Database.html#tx
