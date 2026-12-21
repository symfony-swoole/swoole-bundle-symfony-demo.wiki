## The process model

With PHP-FPM, every request starts from nothing: the framework boots, the request is handled, and everything is
thrown away. A Swoole server turns this around.

```
master ─┬─ manager ─┬─ worker 0 (web-0)      boots the kernel once, then serves request after request
        │           ├─ worker 1 (web-1)
        │           ├─ task worker (task-0)   runs Messenger messages sent to swoole://task
        │           └─ health endpoint        answers /healthz on port 9300
        └─ reactor threads                    accept connections and hand requests to the workers
```

`bin/console swoole:server:run` boots the Symfony kernel and starts the server. The manager forks the workers,
and each worker keeps its own copy of the kernel and its container for its whole life. A request costs only what
your code does - no bootstrapping, no autoloading, no container compilation.

`docker compose exec app ps` shows these processes; all of them are `bin/console swoole:server:run`. The demo's
footer says which worker and process served each page. Reload a few times and you will see both
workers.

## The one rule: services outlive requests

The home page shows a number that only goes up: `RequestCounter` is a service, and its property keeps counting
because the service is not thrown away between requests. That is the speed, and it is also the one thing to keep
in mind when writing code for a Swoole server:

> Anything a service keeps in a property is still there for the next request served by the same worker.

What this means in practice:

- **Do not keep request data in services.** The user, the request, a "current" anything: read them from the
  `Request` or from Symfony's `RequestStack`, which always holds the request being served.
- **Services that must be reset implement `Symfony\Contracts\Service\ResetInterface`** (or are tagged
  `kernel.reset`). Symfony resets them after every request, as it does for its own services. Monolog's buffers,
  Doctrine's entity manager and the form registry all work this way.
- **Static properties and globals are shared too.** Avoid them for anything per-request.
- **Memory leaks add up.** A worker that grows a little with every request eventually runs out. Set
  `swoole.http_server.settings.worker_max_request` to recycle workers after a number of requests if you cannot
  find the leak.
- **Connections go stale.** A database connection opened in one request is still open hours later, and the
  server may have closed it. Doctrine users should look at
  [swoole-bundle/resetter-bundle](https://github.com/symfony-swoole/resetter-bundle), which pings and reconnects.
  The demo's [`/doctrine`](http://localhost:9501/doctrine) page shows it open a connection that MySQL closed.
- **`exit()` and `die()` stop the worker**, not the request.
- **Code changes need a restart.** `swoole:server:watch` does that for you in development; in production,
  deploy a new container or reload the workers.

## Blocking, and why the concurrency page takes three seconds

Without coroutines a worker serves one request at a time. While a request waits - for a database, an HTTP API,
or `usleep()` as on the [concurrency page](http://localhost:9501/concurrency) - the worker waits with it. Two
workers serving six one-second requests need three seconds.

There are two ways to serve more requests at once: more workers (processes - memory per worker, and the database
connections each one opens), or [coroutines](Coroutines), which let one worker switch to another request while
one waits.

## Where the server is configured

`config/packages/swoole.yaml`, described in [Environments](Environments). Every option is in the bundle's
[configuration reference](https://github.com/symfony-swoole/swoole-bundle/blob/develop/docs/configuration-reference.md).
`swoole:server:run` prints the configuration it resolved when it starts - read it once after any change.

## Two things the demo needs that a plain Symfony app does not

- **`APP_RUNTIME_MODE`**. swoole-bundle refuses to boot unless it is set, for every console command. `bin/console`
  sets it to `web=1&worker=1`, which also tells Symfony it runs in a long-lived worker.
- **No `public/index.php`**. The server runs from `bin/console`; the demo removes the front controller a Symfony
  skeleton comes with. `public/` holds only static files, which the server serves itself.
