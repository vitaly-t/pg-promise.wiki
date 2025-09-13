**NOTE:** This all will be thrown away soon, as I started working on [pg-listener], which is what you should be using instead.

---

For a more up-to-date approach (in TypeScript) see the [UPDATE](#update) at the bottom.

---

Below is a complete demo application that shows how to automatically re-connect a global direct connection with permanent event listeners in it, should the physical connection fail.

The demo makes use of option `onLost` of [Database.connect] method.

The application sets up one global connection with a `notification` listener in it, and keeps sending a notification into the channel every second, while the connection is available. When the connection breaks, it executes a simple strategy for restoring the connection, trying 10 times, after each 5 seconds, and if fails to restore the connection - it exits the process.

```js
const cn = {
    // your connection details
};

const pgp = require('pg-promise')({
    // Initialization Options
});

const db = pgp(cn); // Database Object

const channel = 'my-channel'; // LISTEN - channel name
let connection; // global connection for permanent event listeners
let counter = 0; // payload counter, just for kicks

function onNotification(data) {
    console.log(`Received Payload ${++counter}: ${data.payload}`);
}

function setupListeners(client) {
    client.on('notification', onNotification);
    return connection.none('LISTEN ${channel:name}', {channel})
        .catch(error => {
            console.log(error); // unlikely to ever happen
        });
}

function removeListeners(client) {
    client.removeListener('notification', onNotification);
}

function onConnectionLost(err, e) {
    console.log('Connectivity Problem:', err);
    connection = null; // prevent use of the broken connection
    removeListeners(e.client);
    reconnect(5000, 10) // retry 10 times, with 5-second intervals
        .then(() => {
            console.log('Successfully Reconnected');
        })
        .catch(() => {
            // failed after 10 attempts
            console.log('Connection Lost Permanently');
            process.exit(); // exiting the process
        });
}

function reconnect(delay, maxAttempts) {
    delay = delay > 0 ? parseInt(delay) : 0;
    maxAttempts = maxAttempts > 0 ? parseInt(maxAttempts) : 1;
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            db.connect({direct: true, onLost: onConnectionLost})
                .then(obj => {
                    connection = obj; // global connection is now available
                    resolve(obj);
                    return setupListeners(obj.client);
                })
                .catch(error => {
                    console.log('Error Reconnecting:', error);
                    if (--maxAttempts) {
                        reconnect(delay, maxAttempts)
                            .then(resolve)
                            .catch(reject);
                    } else {
                        reject(error);
                    }
                });
        }, delay);
    });
}

function sendNotifications() {
    // send a notification to our listener every second:
    setInterval(() => {
        if (connection) {
            // We execute NOTIFY here just to emulate what's normally done by the server:
            const d = new Date();
            const payload = `my-payload (${d.getHours()}:${d.getMinutes()}:${d.getSeconds()})`;
            connection.none('NOTIFY ${channel:name}, ${payload}', {channel, payload})
                .catch(error => {
                    console.log('Failed to Notify:', error); // unlikely to ever happen
                })
        }
    }, 1000);
}

reconnect() // = same as reconnect(0, 1)
    .then(obj => {
        console.log('Successful Initial Connection');
        // obj.done(); - releases the connection
        sendNotifications();
    })
    .catch(error => {
        console.log('Failed Initial Connection:', error);
    });
```

In order to test this code properly, you will need to manually disrupt the communications.

Here are some ways of how this can be done while connected to your local database server:

* To temporarily kill all connections to your test database, execute the following SQL:

```sql
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname='my-database-name';
```
You must provide the correct database name in the query, and make sure to execute it from a connection to a different database, or else you will be killing the current connection, which is likely to crash your pgAdmin UI.

* To permanently disconnect, locate your PostgreSQL Server in the list of services, and stop it.

* There are many TCP utilities that can help you disrupt communications on TCP level for your database port.

## UPDATE

Here are some updates, for 2025, in TypeScript.

A basic listener in TypeScript can be implemented like this:

```ts
async function listen(channel: string, cb: (data: string) => void): Promise<null> {
    const sco = await db.connect({direct: true, onLost: () => listen(channel, cb)});
    sco.client.on('notification', ({payload}) => cb(payload));
    return sco.none('LISTEN $1~', channel);
}
```

However, it has a number of shortcomings:

* It cannot handle more than one channel listening on the connection
* It can leak event-emitter connections, which can create a problem after a number of disconnections
* No error notification on lost connections
* It doesn't let you stop listening

In all, it is only good as a quick test, but not for real-world use.

Below is a complete implementation, with support for:

* Multi-channel listening on one connection
* Watching and removing event notifications
* Getting notified of lost connections
* Support for cancelling, with optional un-listening

```ts
interface IListenMessage {
    channel: string;
    payload: string;
    processId: number;
}

interface IListenResult {
    cancel: (unlisten?: boolean) => Promise<boolean>;
}

interface IListenEvents {
    onMessage: (msg: IListenMessage) => void;
    onConnected?: (con: IConnected<{}, any>, count: number) => void;
    onDisconnected?: (err: any, ctx: ILostContext) => void;
    onFailedReconnect?: (err: any) => void;
}

async function listen(channels: string[], e?: IListenEvents): Promise<IListenResult> {
    const handler = (m: IListenMessage) => e?.onMessage({
        channel: m.channel,
        payload: m.payload,
        processId: m.processId
    });
    let count = 0;
    let con: IConnected<{}, any> | null = null;
    const reconnect = async () => {
        con = await db.connect({
            direct: true,
            onLost(err, ctx) {
                con = null;
                ctx.client.removeListener('notification', handler);
                e?.onDisconnected?.(err, ctx);
                reconnect().catch(err => e?.onFailedReconnect?.(err));
            }
        });
        con.client.on('notification', handler);
        await con.multi(pgp.helpers.concat(channels.map(a => ({
            query: 'LISTEN $1:name',
            values: [a]
        }))));
        e?.onConnected?.(con, ++count);
    };
    await reconnect();
    return {
        async cancel(unlisten = false): Promise<boolean> {
            if (con) {
                con.client.removeListener('notification', handler);
                if (unlisten) {
                    await con.multi(pgp.helpers.concat(channels.map(a => ({
                        query: 'UNLISTEN $1:name',
                        values: [a]
                    }))));
                }
                con.done();
                con = null;
                return true;
            }
            return false;
        }
    };
}
```

**Usage Example**

```ts
const listenEvents: IListenEvents = {
    onMessage(msg: IListenMessage) {
        console.log(msg); // log messages from 2 channels
    },
    onConnected(con: IConnected<{}, any>, count: number) {
        console.log(`*** Connected: ${count} time(s) ***`);
    },
    onDisconnected(err: any, ctx: ILostContext) {
        console.log('*** Disconnected:', err.message);
    },
    onFailedReconnect(err: any) {
        // Listening Terminated: cannot reconnect
        console.error('*** Reconnect Failed:', err.message);
    }
};

listen(['channel_1', 'channel_2'], listenEvents)
    .then((r: IListenResult) => {
        console.log('*** Initial Connection ***');
    })
    .catch((e: any) => {
        console.error('Initial Connection Failed:', e.message)
    });
```

To further improve handling unreliable initial connections, you might wrap `listen` into a `retry-async` logic, like [this one](https://github.com/vitaly-t/retry-async):

```ts
function retryListen(channels: string[], e?: IListenEvents): Promise<IListenResult> {
    return retryAsync(() => listen(channels, e), {
        retry: 5, // retry up to 5 times
        delay: s => (s.index + 1) * 1000 // +1s delay for each retry
    });
}
```

And/or you can change `listen` handling reconnections to use `async-retry` logic, so it can keep retrying broken connections as you like. Best yet, read on the complete demo with that...

Check out a [complete example app](https://gist.github.com/vitaly-t/57cfddf3436167a98eb7fd164c4eff13) with `retryAsync` integrated into the `listen` logic. It is by far the most complete and reliable approach to handling connectivity-related issues.

**TIP** ☝️

> Database-connection options `keepAlive` / `keepAliveInitialDelayMillis` can be used with listeners to prevent the connection from dying after not receiving any events for an extended period of time.
<br/>Check the [node-postgres] driver.

[Database.connect]: http://vitaly-t.github.io/pg-promise/Database.html#connect
[node-postgres]:https://github.com/brianc/node-postgres
[pg-listener]:https://github.com/vitaly-t/pg-listener
