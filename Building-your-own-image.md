The demo's [`Dockerfile`](https://github.com/symfony-swoole/swoole-bundle-symfony-demo/blob/master/Dockerfile)
builds every supported combination from one file. This page walks through it, so you can take what you need for
your own application.

## Stages

```
pie, composer-bin   tools copied from their official images
extensions          php:<tag> + compilers: builds every extension
base                php:<tag> + the built extensions + runtime libraries + composer
├── dev             the development container: source mounted, swoole:server:watch
└── vendor          installs dependencies, dumps .env, warms the cache
    └── prod        base + the application from vendor: swoole:server:run
```

The compilers stay in the `extensions` stage. `base` copies only what it produced -
`/usr/local/lib/php/extensions/` and `/usr/local/etc/php/conf.d/` - plus the shared libraries they link against
(`libstdc++`, `libffi`, `icu-libs`). Copying the whole directories rather than each `.so` means the path never
has to name the PHP API version or the thread safety (`no-debug-non-zts-20240924` vs `no-debug-zts-…`).

## Build arguments

| Argument | Example | |
| --- | --- | --- |
| `PHP_TAG` | `8.4-cli-alpine3.23` | Any official `php` image tag. For PHP 8.6, `8.6-nts-alpine3.25` or `8.6-zts-alpine3.25`. |
| `SWOOLE_EXTENSION` | `openswoole` / `swoole` | |
| `SWOOLE_VERSION` | `v26.11.1` / `v6.3.1` | A git tag of the extension's repository. |
| `SWOOLE_IO_URING` | `0` / `1` | Build the extension with io_uring. Off by default. |

## The extensions

- **openswoole / swoole** - built from the git tag with `phpize && ./configure && make`. By default without
  io_uring; `SWOOLE_IO_URING=1` builds with it. Read [Performance settings](Performance-settings#io_uring) first:
  in a benchmark it saved no CPU, and the container needs settings of its own.
- **ffi** - for z-engine, which coroutines need. `docker/php.ini` sets `ffi.enable=1`.
- **pcntl** - signals, for `swoole:server:watch`.
- **intl** - Symfony's string and translation components use it when it is there.
- **opcache** - compiled into PHP from 8.5 on; built for 8.4. `opcache.enable_cli=1` matters here: the server is
  a CLI process, and without it OPcache does nothing. `docker/php.ini` also turns on the tracing JIT, which PHP
  8.4 and later ship off: see [Performance settings](Performance-settings#the-jit).
- **inotify** - optional, for the bundle's Hot Module Reload. Installed with
  [PIE](https://github.com/php/pie), because the `php:8.6` images no longer ship `pecl`.

## Dependencies for the right PHP and extension

`docker/composer-install.sh` is what runs `composer install` in both the dev and the prod image. When
`composer.lock` was resolved for another PHP version or extension, it resolves only the three packages that
depend on them again (see [Running the demo](Running-the-demo#volumes-and-composerlock)). If your application
supports one PHP version and one extension, plain `composer install` is all you need.

## The production stages

```dockerfile
FROM base AS vendor
COPY composer.json composer.lock symfony.lock ./
RUN composer-install --no-dev --no-scripts --no-autoloader --prefer-dist --no-progress
COPY . ./
RUN composer dump-autoload --no-dev --classmap-authoritative && \
    composer dump-env prod && \
    APP_ENV=prod bin/console cache:warmup && \
    APP_ENV=coroutines bin/console cache:warmup

FROM base AS prod
COPY --from=vendor /app ./
CMD ["bin/console", "swoole:server:run"]
```

- Dependencies are installed before the source is copied, so a code change does not reinstall them.
- `composer dump-env prod` compiles the `.env` files into `.env.local.php`; real environment variables still
  win over it.
- The cache is warmed at build time, so the container serves its first request without compiling anything.
- `swoole:server:run` runs in the foreground: the container's main process is the server, and Docker or
  Kubernetes see it exit.
- The server stops gracefully on `SIGTERM`, which is what `docker stop` and Kubernetes send.

## Running it

```bash
docker run -p 9501:9501 -p 9300:9300 -e APP_SECRET=… -e WORKER_COUNT=auto swoole-bundle-symfony-demo:php8.4-openswoole
```

Use the health endpoint on port 9300 for liveness probes ([Server features](Server-features#health-endpoint)).
Put the server behind a load balancer or reverse proxy for TLS, and list it in `TRUSTED_PROXIES` so Symfony
believes its `X-Forwarded-*` headers.
