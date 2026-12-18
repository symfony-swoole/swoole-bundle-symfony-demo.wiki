The demo has three Symfony environments. Choose one with `APP_ENV`:

```bash
docker compose up                                        # dev
APP_ENV=coroutines docker compose up                     # coroutines, in the dev container
PROD_APP_ENV=prod docker compose --profile prod up prod  # prod, in the production image
```

| | `dev` | `prod` | `coroutines` |
| --- | --- | --- | --- |
| Debug | on | off | off |
| HTTP workers | 2 | 2 | 1 |
| Coroutines | off | off | **on** |
| API server (port 9200) | on | off | off |
| Exception handler | bundle default | bundle default | Symfony's |
| Logs | text | JSON | JSON |
| Started by | `swoole:server:watch` (dev container) | `swoole:server:run` | either |

Everything else - the task worker, the health endpoint, access logs, sessions, static files - is the same in
all three.

## Where the differences live

All of the server's configuration is in one file, [`config/packages/swoole.yaml`](https://github.com/symfony-swoole/swoole-bundle-symfony-demo/blob/master/config/packages/swoole.yaml).
What applies to every environment is at the top, and the differences are in `when@dev` and `when@coroutines`
blocks below it. Symfony applies a `when@<env>` block only in that environment.

`coroutines` is `prod` with coroutines turned on. It is an environment of its own, not a switch, because turning
coroutines on changes how the container is compiled - services that keep state are replaced by proxies - so it
cannot be decided at run time with an environment variable. Its other settings:

- `.env.coroutines` turns debug off, as `prod` does;
- `monolog.yaml` gives it `prod`'s JSON logs through a YAML anchor (`when@coroutines: *prod`);
- `src/Kernel.php` lists it in `getAllowedEnvs()`, which Symfony 8.2 checks.

## Settings you can change without editing files

| Variable | Default | |
| --- | --- | --- |
| `WORKER_COUNT` | 2 (1 in `coroutines`) | HTTP worker processes. Use `auto` - one per CPU core - in a real application. |
| `TASK_WORKER_COUNT` | 1 | Task worker processes, which run Messenger messages. |
| `TRUSTED_HOSTS` | `localhost,127.0.0.1` | Host names the application answers to. |
| `TRUSTED_PROXIES` | `127.0.0.1` | Proxies whose `X-Forwarded-*` headers are believed. |
| `LOG_LEVEL` | `info` | The lowest level of application log records written. |
| `PORT`, `HOST` | `9501`, `0.0.0.0` | Where the server listens, inside the container. |

Workers are deliberately few in the demo, so the [concurrency page](http://localhost:9501/concurrency) shows
what a busy worker means. With `WORKER_COUNT=6` the six requests finish in one second without coroutines too -
by using six processes instead of one.
