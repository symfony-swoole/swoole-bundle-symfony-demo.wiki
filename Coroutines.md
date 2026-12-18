> **Experimental.** Coroutines in swoole-bundle work, and the demo's CI checks them on every combination, but
> they change how your container is built. Try them on your application in a test environment first.

## What they do

Without coroutines, a worker that waits for I/O does nothing else. With coroutines, every request runs in a
coroutine of its own, and when it waits - a database query, an HTTP call, `usleep()` - the worker switches to
another request. Swoole makes PHP's blocking functions (`PDO`, `curl`, streams, `sleep`) yield instead of block,
so your code does not change.

On the [concurrency page](http://localhost:9501/concurrency), the `coroutines` environment answers six
one-second requests in one second on **one** worker, where `dev` and `prod` need three seconds on two.

```bash
APP_ENV=coroutines docker compose up
```

It helps workloads that wait. It does not make CPU-bound work faster: a coroutine that computes never yields.

## The catch: state

A worker that serves many requests at once means many requests share its services at once. A service that keeps
something in a property between two calls can have it overwritten by another request in between - whenever the
first one waits.

That is what the [stateful page](http://localhost:9501/stateful) shows. `/greet?name=…` calls
`setName($name)`, waits 300 ms, and calls `greet()`, on two services of the same class:

```yaml
# config/packages/swoole.yaml
when@coroutines:
    swoole:
        platform:
            coroutines:
                enabled: true
                stateful_services:
                    - App\Service\Greeter
```

- `Greeter` is listed in `stateful_services`. The bundle replaces it with a proxy that hands every coroutine an
  instance of its own (from a pool), so each request greets its own name.
- `UnsafeGreeter` is not. All five requests share one instance, and they all read whichever name was written
  last.

Without coroutines both are always right, because nothing else runs in the worker while a request waits.

## Which services to list

swoole-bundle cannot tell by itself which of your services keep state. It already handles the ones it knows
about - Symfony's request stack, router, translator, security token, form, cache, Twig, Messenger and HTTP client
services, Monolog, Doctrine's entity managers and connections, the mailer, Mercure. You list yours:

- in `swoole.platform.coroutines.stateful_services`, as above, or
- with the `swoole_bundle.stateful_service` tag on the service definition.

List a service if it keeps anything in a property that one request writes and another could read: a
"current" user, tenant or locale, a buffer, a cache of the request's data, a connection. A service that only
holds other services and configuration is safe as it is; a service that is safe and resettable can be tagged
`swoole_bundle.safe_stateful_service` so it is not proxied.

```bash
docker compose exec app bin/console swoole:debug:service-pools
```

lists the services the bundle pools per coroutine. See the bundle's
[coroutine documentation](https://github.com/symfony-swoole/swoole-bundle/blob/develop/docs/configuration-reference.md#additional-info-for-coroutines-usage)
for limits, compile processors and the special tags.

## What the demo needs for coroutines

- **The kernel trait.** `src/Kernel.php` uses `CoroutinesSupportingKernel` and implements `WarmableInterface`.
  On Symfony 8.1+ it has to win over `MicroKernelTrait`'s `initializeContainer()` and `getContainerBaseClass()`
  with `insteadof`. With coroutines off it changes nothing, so the demo uses one kernel for every environment.
- **[lisachenko/z-engine](https://github.com/lisachenko/z-engine)** and the `ffi` extension. The proxies extend
  your service classes, and z-engine removes `final` from them at run time through FFI. z-engine has one release
  line per PHP minor version, which is why `composer.json` requires
  `8.4.x-dev || 8.5.x-dev || 8.6.x-dev` - see [Known issues](Known-issues) for why branches and not releases.
- **`symfony/http-client`** and the Symfony exception handler: see [Known issues](Known-issues).

## Limits worth knowing

- `max_coroutines` caps the coroutines a worker runs; `max_concurrency` caps the requests it serves at once.
  The demo sets 1000 and 200.
- A pooled service has at most `max_service_instances` instances; a coroutine that needs one more waits.
- Everything that blocks without Swoole's hooks - a C extension doing its own I/O - blocks the whole worker,
  with every request in it.
- A fatal error or `exit()` takes down every request the worker is serving.
