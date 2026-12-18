Two settings outside swoole-bundle change what a request costs: OPcache's **JIT**, which the demo turns on, and
**io_uring**, which the demo leaves off but can build with. The numbers on this page come from one benchmark,
summarised at the end. Measure your own application before you rely on them.

## The JIT

PHP 8.4 and later ship with the JIT off (`opcache.jit=disable`). A Swoole worker lives long enough for it to pay,
so [`docker/php.ini`](https://github.com/symfony-swoole/swoole-bundle-symfony-demo/blob/master/docker/php.ini)
turns it on:

```ini
opcache.enable_cli=1                ; the server is a CLI process: without this OPcache, and the JIT, do nothing
opcache.jit=tracing
opcache.jit_buffer_size=64M
opcache.jit_max_exit_counters=65536 ; for coroutines, see below
opcache.jit_max_root_traces=4096
```

CPU per request:

| JIT | Coroutines | No coroutines |
| --- | ---: | ---: |
| Off | 355 µs | 294 µs |
| Function (`opcache.jit=function`) | 354 µs | 275 µs |
| Tracing (`opcache.jit=tracing`) | 314 µs | 229 µs |
| Tracing, with the two limits above raised | 301 µs | 229 µs |

### What the numbers say

- **Use the tracing JIT.** It takes 22% off a request without coroutines and 12% with them. The function JIT
  gives coroutines almost nothing.
- **With coroutines, raise the exit counters.** A coroutine build compiles more code. It filled the JIT's pool of
  8,192 exit counters, and from then on the JIT gave up on every new hot function ("too many side exits"):
  195 of them, against 7 without coroutines. 65,536 counters and 4,096 root traces brought that down to 9, for a
  further 2-4%. The limits cost nothing without coroutines, so the demo sets them in every environment.
- **Don't raise the blacklist limits instead.** With `opcache.jit_blacklist_root_trace` and
  `opcache.jit_blacklist_side_trace` at 255, the coroutine build never finished its first request: a worker spun
  in the JIT's trace-exit handling.
- **Keep the buffer at 128M or less on arm64** - Apple Silicon, Graviton. Above that, PHP warns once at start and
  leaves the JIT off.

### Is it really on?

`opcache.jit=tracing` alone does not prove it: OPcache off for the CLI, a buffer that is too large or Xdebug
leave the JIT off with nothing more than a warning at start. The demo's footer asks the worker that served the
page - `JIT tracing` or `JIT off` - and [`bin/smoke-test`](https://github.com/symfony-swoole/swoole-bundle-symfony-demo/blob/master/bin/smoke-test)
fails when it is off, in CI for every combination. In your own application:

```php
opcache_get_status(false)['jit']['on']; // true when it runs
```

To see when the JIT gives up on code, run with `opcache.jit_debug=0x31000` and look for "too many side exits".

## io_uring

io_uring is Linux's interface for asynchronous I/O. Both extensions can be built with it: OpenSwoole with
`--enable-io-uring`, Swoole with `--enable-iouring`, plus `--enable-uring-socket` for its sockets. Neither is by
default, and the demo builds without it.

| io_uring | CPU, coroutines | CPU, no coroutines | Median, coroutines | Median, no coroutines |
| --- | ---: | ---: | ---: | ---: |
| On (Swoole 6.2.6) | 258.6 µs | 220.5 µs | 0.94 ms | 0.92 ms |
| Off | 264.5 µs | 213.6 µs | 0.85 ms | 0.86 ms |

In that benchmark io_uring saved no CPU overall - 2% less with coroutines, 3% more without - and both builds
answered more slowly with it. It also needs the container set up for it:

- **Docker's default seccomp profile blocks io_uring.** Swoole then stops with a fatal error in every worker that
  creates a ring, and the server stops answering. OpenSwoole falls back to its thread pool, without a word at the
  default log level. Run the
  container with `--security-opt seccomp=unconfined`, or a seccomp profile that adds `io_uring_setup`,
  `io_uring_enter` and `io_uring_register` to Docker's default. Check what your orchestrator's default allows.
- **Raise the locked-memory limit** (`--ulimit memlock=-1`). Each ring pins memory against it, and Swoole treats
  a ring it cannot create as fatal. swoole-bundle's own test containers run with this, because several servers
  at once outgrow Docker's 8 MB default.
- **Swoole checks the kernel it runs on.** Built against a liburing with io_uring's futex and ftruncate
  operations, it needs a kernel that has them - futex from Linux 6.7, ftruncate from 6.9 - and otherwise stops
  with "The running kernel does not support ...". A container runs on its host's kernel.

### Trying it in the demo

[`compose.io-uring.yaml`](https://github.com/symfony-swoole/swoole-bundle-symfony-demo/blob/master/compose.io-uring.yaml)
builds the extension with io_uring (`SWOOLE_IO_URING=1`) and runs the container with both settings above. Its
images and volumes have names of their own, so it does not replace your usual build:

```bash
docker compose -f compose.yaml -f compose.io-uring.yaml up
docker compose -f compose.yaml -f compose.io-uring.yaml --env-file docker/env/php8.5-swoole.env up
docker compose -f compose.yaml -f compose.io-uring.yaml --profile prod up --build prod
```

What the demo does, checked with `bin/smoke-test` on PHP 8.4 with each extension built with io_uring:

| | Seccomp unconfined, memlock unlimited | Docker's default seccomp profile |
| --- | --- | --- |
| Swoole 6.3.1 | every check passes, `prod` and `coroutines` | the worker exits: "Failed to initialize io_uring instance; ... Operation not permitted", and no request is answered |
| OpenSwoole 26.11.1 | every check passes, `prod` and `coroutines` | every check passes: io_uring is silently not used |

## Where the numbers come from

One benchmark, run in December 2026: a Symfony app with Doctrine and MySQL - a paged feed and a detail page - on
Swoole 6.2.6 and PHP 8.5, in reactor mode with 2 workers on 1 vCPU, at a fixed 2,500 requests a second for 90
seconds after a 30-second warm-up. CPU per request is read from the container's cgroup, and the medians are the
load generator's (k6). The host was an M3 Max running OrbStack. Runs of the same build differed by 2-4 µs.

- The JIT table ran swoole-bundle 0.35.6 with Swoole built with io_uring.
- The io_uring table ran later, faster builds: swoole-bundle patched to cut per-request overhead,
  the resetter bundle's `ping_interval` at 20 seconds, and the larger JIT limits above. Compare its rows with each
  other, not with the JIT table's.
