The demo runs swoole-bundle **v0.38.0**. These problems remain in it, and the demo carries a workaround for each,
named here so you can recognise it - and remove it once the bundle is fixed. If one of them bit you in your own
application, this is the fix.

## The kernel does not boot on arm64 Linux, even with coroutines off

```
z-engine has no generated engine definitions for your platform "8.4/linux-arm64-nts"
```

`CoroutinesSupportingKernel` initialises z-engine on every boot, whether coroutines are on or not, and the
released versions of `lisachenko/z-engine` (8.4.2, 8.5.0, 8.6.1) have no definitions for arm64 Linux - which is
Docker on Apple Silicon, and AWS Graviton. Upstream added them on 2026-12-12 but has not released them yet.

**Workaround:** require z-engine's development branches, as the bundle's documentation suggests:

```json
"lisachenko/z-engine": "8.4.x-dev || 8.5.x-dev || 8.6.x-dev"
```

Switch back to releases once z-engine publishes ones with `linux-arm64` in `include/`.


## No Flex recipe

`composer require swoole-bundle/swoole-bundle` does not register the bundle or create its configuration.
Add the bundle to `config/bundles.php` and write `config/packages/swoole.yaml` yourself - the demo's is a good
start.

## Not a bug: composer.lock depends on the extension

The bundle requires `upscale/ext-openswoole` and `upscale/ext-swoole`, which each replace the other and require
their extension, so a lock file names the extension it was resolved with. An application deployed with one
extension needs nothing special. One that supports both, like this demo, has to resolve those packages per
environment - see [Running the demo](Running-the-demo#volumes-and-composerlock).

## Fixed in v0.38.0

The demo carried a workaround for each of these until it moved to v0.38.0. If you are still on v0.37.x:

- **Every request ends in a fatal error with access logs on:**

  ```
  Fatal error: Uncaught ErrorException: Warning: OpenSwoole\Http\Response::header(): http response is unavailable
  ```

  The access log formatter used `Webmozart\Assert\Assert`, which the bundle does not require. After the response
  is sent, logging the access fails with `Class "Webmozart\Assert\Assert" not found`. The bundle's exception
  handler then tries to send an error response that has already gone, and the worker dies, on every request.
  Install `webmozart/assert`. v0.38.0 no longer uses it
  ([swoole-bundle#504](https://github.com/symfony-swoole/swoole-bundle/pull/504)).
- **With coroutines and Doctrine, every request holds an entity manager from the pool:** once an entity manager
  has been used, a request whose controller has a service argument takes one from the pool and keeps it until the
  request ends, even when it never uses Doctrine. Symfony's `EntityValueResolver` asks the Doctrine registry about
  the argument's class, and the registry asks a pooled entity manager. The pool's limit
  (`swoole.platform.coroutines.doctrine_processor_config`) then caps the concurrency of the whole application: in
  the demo, 60 requests that only wait for a second took 3 s instead of 1 s. If your application does not map
  entities from route parameters, turn the resolver off:

  ```yaml
  doctrine:
      orm:
          controller_resolver:
              enabled: false
  ```

  v0.38.0 finds the entity manager of a class through the mapping drivers instead
  ([swoole-bundle#544](https://github.com/symfony-swoole/swoole-bundle/pull/544)).

## Fixed in v0.37.1

v0.37.0 had three more, and the demo carried workarounds for them until it moved to v0.37.1
([swoole-bundle#492](https://github.com/symfony-swoole/swoole-bundle/pull/492)). If you are still on v0.37.0:

- **Installing the bundle into a new Symfony project fails:** "swoole-bundle/swoole-bundle v0.37.0 conflicts with
  symfony/polyfill-php83 <1.31.0". Remove `"symfony/polyfill-php83": "*"` from `replace` in your `composer.json`.
- **With coroutines, the container does not compile without symfony/http-client:** `Class
  "Symfony\Component\HttpClient\HttpClient" not found`. Install `symfony/http-client`.
- **With coroutines, the kernel does not boot with the default exception handler:** "You have requested a
  non-existent service swoole_bundle.error_handler.symfony_error_handler". Set
  `swoole.http_server.exception_handler.type` to `symfony`.

v0.37.1's README also says, at last, that `APP_RUNTIME_MODE` has to be set in `bin/console` - see
[How a Swoole server runs Symfony](How-a-Swoole-server-runs-Symfony#two-things-the-demo-needs-that-a-plain-symfony-app-does-not).
