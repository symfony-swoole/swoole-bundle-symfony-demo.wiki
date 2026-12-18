Setting up this demo on swoole-bundle **v0.37.0** ran into the problems below. Each has a workaround in the demo,
named here so you can recognise it - and remove it once the bundle is fixed. If one of them bit you in your own
application, this is the fix.

## Installing the bundle fails on a new Symfony project

```
swoole-bundle/swoole-bundle v0.37.0 conflicts with symfony/polyfill-php83 <1.31.0
(__root__ 1.0.0+no-version-set replaces symfony/polyfill-php83 *).
```

The Symfony skeleton's `composer.json` replaces the PHP polyfills its PHP version makes unnecessary, and Composer
compares a replaced package's version - the root's - with the bundle's `conflict` rule.

**Workaround:** remove `"symfony/polyfill-php83": "*"` from `replace` in your `composer.json`.

## The application does not boot without APP_RUNTIME_MODE

```
APP_RUNTIME_MODE needs to be set either in $_SERVER or $_ENV.
```

The bundle needs it for every console command, and the bundle's quick start does not mention it.

**Workaround:** set it in `bin/console` before the runtime is loaded, as the demo does:

```php
$_SERVER['APP_RUNTIME_MODE'] = $_ENV['APP_RUNTIME_MODE'] = 'web=1&worker=1';
```

## Every request ends in a fatal error with access logs on

```
Fatal error: Uncaught ErrorException: Warning: OpenSwoole\Http\Response::header(): http response is unavailable
```

The access log formatter uses `Webmozart\Assert\Assert`, which the bundle does not require. After the response
is sent, logging the access fails with `Class "Webmozart\Assert\Assert" not found`, the bundle's exception handler
then tries to send an error response that has already gone, and the worker dies - on every request.

**Workaround:** `composer require webmozart/assert`.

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

## Coroutines: the container does not compile without symfony/http-client

```
Uncaught Error: Class "Symfony\Component\HttpClient\HttpClient" not found
```

With coroutines on, the bundle's `HttpClientProcessor` uses the HTTP client's classes whether the application
has the component or not.

**Workaround:** `composer require symfony/http-client`.

## Coroutines: the kernel does not boot with the default exception handler

```
You have requested a non-existent service "swoole_bundle.error_handler.symfony_error_handler".
```

With coroutines on, the bundle boots Symfony's error handler, which it only registers when the exception
handler type is `symfony`.

**Workaround:** in the environment with coroutines:

```yaml
swoole:
    http_server:
        exception_handler:
            type: symfony
```

## No Flex recipe

`composer require swoole-bundle/swoole-bundle` does not register the bundle or create its configuration.
Add the bundle to `config/bundles.php` and write `config/packages/swoole.yaml` yourself - the demo's is a good
start.

## Not a bug: composer.lock depends on the extension

The bundle requires `upscale/ext-openswoole` and `upscale/ext-swoole`, which each replace the other and require
their extension, so a lock file names the extension it was resolved with. An application deployed with one
extension needs nothing special. One that supports both, like this demo, has to resolve those packages per
environment - see [Running the demo](Running-the-demo#volumes-and-composerlock).
