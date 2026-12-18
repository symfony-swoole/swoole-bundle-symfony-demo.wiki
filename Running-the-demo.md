## With Docker

```bash
docker compose up
```

starts the `app` service: a development container with your checkout mounted at `/app`. Its entrypoint
installs the dependencies, clears the cache, and runs `bin/console swoole:server:watch`, which restarts the
server whenever a file in `src/` or `config/` changes. Templates need no restart: Twig recompiles them in debug
mode.

### Choosing PHP and the extension

`compose.yaml` builds the image from three variables, and each file in `docker/env` sets them for one supported
combination:

| Env file | PHP image | Extension |
| --- | --- | --- |
| `php8.4-openswoole.env` (default) | `php:8.4-cli-alpine3.23` | OpenSwoole v26.11.1 |
| `php8.4-swoole.env` | `php:8.4-cli-alpine3.23` | Swoole v6.3.1 |
| `php8.5-openswoole.env` | `php:8.5-cli-alpine3.23` | OpenSwoole v26.11.1 |
| `php8.5-swoole.env` | `php:8.5-cli-alpine3.23` | Swoole v6.3.1 |
| `php8.6-openswoole.env` | `php:8.6-nts-alpine3.25` | OpenSwoole v26.11.1 |
| `php8.6-zts-openswoole.env` | `php:8.6-zts-alpine3.25` | OpenSwoole v26.11.1 |

```bash
docker compose --env-file docker/env/php8.6-zts-openswoole.env up
```

Pass the same `--env-file` to every `docker compose` command for that combination (`logs`, `exec`, `down`).
To try another version of an extension, copy a file and change `SWOOLE_VERSION` to a tag of
[openswoole/ext-openswoole](https://github.com/openswoole/ext-openswoole/tags) or
[swoole/swoole-src](https://github.com/swoole/swoole-src/tags).

Note the PHP 8.6 tags: the official `php:8.6` images are thread-safe (ZTS) unless the tag says `nts`.

### Ports

| Port | What | Change with |
| --- | --- | --- |
| 9501 | the application | `HTTP_PORT` |
| 9200 | the API server (dev only) | `API_PORT` |
| 9300 | the health endpoint | `HEALTH_PORT` |

```bash
HTTP_PORT=8080 docker compose up
```

Opening the demo under any other host name than `localhost` or `127.0.0.1` needs that name in
`TRUSTED_HOSTS` (comma separated), or Symfony answers 400.

### Volumes, and composer.lock

`vendor/` and `var/` live in Docker volumes named after the combination, not in your checkout. They depend on
the PHP version and the extension, so every combination keeps its own, and switching back is instant. It also
keeps them off the bind mount, which is slow on macOS and Windows. Your IDE will not see `vendor/` there; run
`composer install --ignore-platform-reqs` on the host if it needs it.

`composer.lock` is resolved for PHP 8.4 with OpenSwoole. Three packages cannot be locked for every combination
at once: `upscale/ext-openswoole` and `upscale/ext-swoole`, which require the extension the bundle runs on, and
`lisachenko/z-engine`, which has a release per PHP minor version. When the lock does not fit the container,
`docker/composer-install.sh` resolves only those three again and keeps everything else as locked. In the dev
container that rewrites your `composer.lock` - do not commit that change.

To start over for a combination, remove its volumes:

```bash
docker compose --env-file docker/env/php8.5-swoole.env down --volumes
```

### Linux hosts

The container runs as uid 1000 and writes to the mounted checkout. If your own uid is another one, either give
uid 1000 write access to the checkout, or run the production image instead.

### Commands inside the container

```bash
docker compose exec app bin/console debug:router
docker compose exec app bin/console swoole:server:status
docker compose exec app composer require some/package
docker compose run --rm app sh
```

## Production image

```bash
docker compose --profile prod up --build prod
```

builds the `prod` target of the Dockerfile - dependencies installed without dev packages, autoloader optimised,
cache warmed for `prod` and `coroutines` - and runs `swoole:server:run`. Nothing is mounted. Choose the
environment with `PROD_APP_ENV`:

```bash
PROD_APP_ENV=coroutines docker compose --profile prod up --build prod
```

Set a real `APP_SECRET` for anything that is not the demo.

## Without Docker

You need PHP 8.4 or later with:

- the `openswoole` or `swoole` extension (see each project's installation guide),
- `ffi` with `ffi.enable=1` (for coroutines),
- `pcntl`, `intl`, `iconv`, `ctype`, and optionally `inotify`.

Then:

```bash
composer install            # or "docker/composer-install.sh" if you are not on PHP 8.4 with OpenSwoole
bin/console swoole:server:watch
```

`swoole:server:run` runs the server without watching for changes. Swoole runs on Linux and macOS; on Windows,
use WSL2 or Docker.

## Checking it works

```bash
bin/smoke-test
bin/check-task-worker "docker compose logs app"
```

`bin/smoke-test` checks every page, the shared session, the health endpoint, and that the concurrency and
stateful demos behave as the environment promises. CI runs both scripts for every combination.
