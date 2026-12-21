This demo is a small Symfony 8.2 application served by a Swoole HTTP server through
[swoole-bundle](https://github.com/symfony-swoole/swoole-bundle). These pages explain what it does, why it is
set up the way it is, and what to keep in mind when you do the same in your own application.

New here? Start the demo with `docker compose up` (see the [README](https://github.com/symfony-swoole/swoole-bundle-symfony-demo#readme)),
then read [How a Swoole server runs Symfony](How-a-Swoole-server-runs-Symfony) while you click through its pages.

| Page | Read it to |
| --- | --- |
| [Running the demo](Running-the-demo) | run it on another PHP version or extension, change ports, run it without Docker |
| [Environments](Environments) | understand `dev`, `prod` and `coroutines`, and which config applies where |
| [How a Swoole server runs Symfony](How-a-Swoole-server-runs-Symfony) | learn the process model and the one rule it brings: services outlive requests |
| [Coroutines](Coroutines) | serve many requests per worker at once, and keep their state apart |
| [Task workers and Messenger](Task-workers-and-Messenger) | run work after the response without a message broker |
| [Server features](Server-features) | use the health check, API server, access logs, sessions and static files |
| [Building your own image](Building-your-own-image) | compile the extensions and package an application for production |
| [Performance settings](Performance-settings) | turn on the JIT the right way, and decide about io_uring |
| [Known issues](Known-issues) | see the workarounds the demo carries for swoole-bundle v0.38.0, and what v0.38.0 and v0.37.1 fixed |

## Versions

| | |
| --- | --- |
| swoole-bundle | 0.38.0 |
| Symfony | 8.2 |
| PHP | 8.4, 8.5, 8.6 (NTS and ZTS) |
| OpenSwoole | 26.11.1 |
| Swoole | 6.3.1 (PHP 8.4 and 8.5 only: Swoole does not support PHP 8.6 yet) |

CI builds every combination on x64 and arm64 every week, so this table stays true or turns red.
