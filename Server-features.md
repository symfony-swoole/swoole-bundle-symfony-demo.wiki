Everything on this page is configured in
[`config/packages/swoole.yaml`](https://github.com/symfony-swoole/swoole-bundle-symfony-demo/blob/master/config/packages/swoole.yaml)
and documented in the bundle's [docs](https://github.com/symfony-swoole/swoole-bundle/tree/develop/docs).

## Health endpoint

```yaml
swoole:
    http_server:
        healthcheck: true
```

```console
$ curl http://localhost:9300/healthz
{"ok":true}
```

It is answered by a process of its own, not by the HTTP workers, so it keeps answering while every worker is
busy - a liveness probe pointed at the application port would time out exactly then, and an orchestrator would
restart a container that was only busy. Point your Kubernetes `livenessProbe` or Docker `HEALTHCHECK` at it.
Checks of your own (disk, queue length) can be added by implementing `HealthCheck`:
[docs](https://github.com/symfony-swoole/swoole-bundle/blob/develop/docs/swoole-health.md).

## API server

```yaml
when@dev:
    swoole:
        http_server:
            api:
                enabled: true
                host: 0.0.0.0
                port: 9200
```

```console
$ curl http://localhost:9200/api/server            # settings and metrics
$ curl -X PATCH http://localhost:9200/api/server   # reload the workers
$ curl -X DELETE http://localhost:9200/api/server  # shut the server down
```

`bin/console swoole:server:status` reads the same metrics. The API has no authentication: the demo enables it
only in `dev`, and you should never expose it where others can reach it.

## Access logs

```yaml
swoole:
    http_server:
        services:
            access_log:
                enabled: true
                register_monolog_formatter_service: true
```

One line per request, in Apache's common log format, through Monolog's `swoole.access_log` channel. The demo
sends that channel to stdout and everything else to stderr ([`monolog.yaml`](https://github.com/symfony-swoole/swoole-bundle-symfony-demo/blob/master/config/packages/monolog.yaml)):

```
192.168.165.1 - - [18/Dec/2026:18:00:28 +0000] "GET /session HTTP/1.1" 200 2098 [] {"worker":"web-1","cid":12}
```

The format is configurable: [docs](https://github.com/symfony-swoole/swoole-bundle/blob/develop/docs/swoole-access-logs.md).
Before swoole-bundle v0.38.0 they also needed `webmozart/assert` installed: see [Known issues](Known-issues#fixed-in-v0380).

## Worker on every log line

```yaml
swoole:
    platform:
        logging:
            worker_context: true
```

Many processes write one log at once. This adds `worker` (`web-0`, `task-0`…) and, with coroutines, `cid` to
every record's `extra`, so you can tell them apart:
[docs](https://github.com/symfony-swoole/swoole-bundle/blob/develop/docs/swoole-logging-context.md).

## Sessions in shared memory

```yaml
# swoole.yaml
swoole:
    session:
        max_data_bytes: 4096
        max_active_sessions: 1024

# framework.yaml
framework:
    session:
        storage_factory_id: swoole_bundle.session.table_storage_factory
```

The [session page](http://localhost:9501/session) counts your visits. The sessions live in a Swoole Table that
the server allocates before forking its workers, so every worker reads the same sessions with no database or
Redis. They are lost when the server stops, and one server's sessions are not seen by another. To keep them,
the bundle can store sessions through any `SessionHandlerInterface`, such as `PdoSessionHandler`:
[docs](https://github.com/symfony-swoole/swoole-bundle/blob/develop/docs/swoole-session.md).

## Static files

```yaml
swoole:
    http_server:
        static: advanced
```

The server serves files from `public/` - the demo's stylesheet - itself, without going through Symfony, with
the right `Content-Type` for each. Behind a CDN or a reverse proxy that serves them, turn it off.

## Restarting on changes

```bash
bin/console swoole:server:watch
```

The dev container's command. It runs `swoole:server:run` as a child, watches `src/` and `config/`, runs `php -l`
on what changed, and restarts the server - keeping the old one running if the change does not compile. The bundle
also has Hot Module Reload, which reloads only the workers, but a worker cannot load a new version of a class
it already loaded, so a full restart is the reliable choice:
[docs](https://github.com/symfony-swoole/swoole-bundle/blob/develop/docs/console-commands.md#swooleserverwatch).
