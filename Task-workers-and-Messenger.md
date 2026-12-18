## Task workers

Besides HTTP workers, a Swoole server can run **task workers**: processes that run work the HTTP workers hand
them, after the HTTP worker has already moved on. The demo runs one:

```yaml
# config/packages/swoole.yaml
swoole:
    task_worker:
        settings:
            worker_count: '%env(int:TASK_WORKER_COUNT)%'   # 1
```

## Messenger on task workers

swoole-bundle ships a Symfony Messenger transport, `swoole://task`, that sends messages to the task workers:

```yaml
# config/packages/messenger.yaml
messenger:
    transports:
        swoole: 'swoole://task'
    routing:
        App\Message\LuckyNumber: swoole
```

The [task workers page](http://localhost:9501/messenger) dispatches a `LuckyNumber`, and `LuckyNumberHandler`
logs it from the task worker:

```
app.NOTICE: Your lucky number is 3. Sent by the worker with pid 113, handled by pid 111. {...} {"worker":"task-0"}
```

`docker compose logs app` shows it. The `worker` field on every line comes from
`swoole.platform.logging.worker_context`, which says which process - `web-0`, `task-0` - wrote it.

There is no `messenger:consume` to run and no broker to operate. Messages are not serialized, either: they are
passed between the server's processes as they are.

## When not to use it

The transport lives inside one server. Messages that are dispatched but not handled yet are lost when the server
stops, and they never reach another instance of your application. Use a real transport (AMQP, Redis, Doctrine)
for work that must not be lost or must be spread over several servers. The task transport fits work that can be
lost - notifications, cache warming, metrics - and local development.

## Long-running commands in task workers

The bundle can also run console commands such as `messenger:consume` inside task workers (`swoole.task_worker.commands`),
so one server supervises both the HTTP workers and the consumers of a real queue. That feature is experimental
and the demo does not use it; see the bundle's
[documentation](https://github.com/symfony-swoole/swoole-bundle/blob/develop/docs/swoole-task-worker-commands.md).
