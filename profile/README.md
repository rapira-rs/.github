<p align="center">
  <a href="https://rapira.rs">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-dark.jpg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-light.jpg">
      <img src="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-light.jpg" alt="Rapira" width="560" />
    </picture>
  </a>
</p>

<h3 align="center">A Rust application server for PHP</h3>

<p align="center">
  Single-process architecture with embedded ZTS PHP, HTTP/1.1, gRPC, OpenTelemetry, and standalone binaries.
</p>

<p align="center">
  <a href="https://github.com/rapira-rs/rapira/releases"><img src="https://img.shields.io/github/v/release/rapira-rs/rapira?label=Release&color=1a73e8" alt="Latest release" /></a>
  <a href="https://rapira.rs/docs/intro/installation/#choosing-a-php-version"><img src="https://img.shields.io/badge/PHP-8.4%20%7C%208.5%20%7C%208.6%20ZTS-777BB4" alt="PHP 8.4, 8.5, 8.6 ZTS" /></a>
  <a href="https://github.com/rapira-rs/rapira/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-2ea44f" alt="MIT license" /></a>
  <a href="https://rapira.rs/sponsor/"><img src="https://img.shields.io/badge/Sponsor-rapira--rs-ea4aaa?logo=githubsponsors&logoColor=white" alt="Sponsor Rapira" /></a>
</p>

<p align="center">
  <a href="https://rapira.rs">Website</a>
  ·
  <a href="https://rapira.rs/docs/intro/">Documentation</a>
  ·
  <a href="https://rapira.rs/docs/intro/quickstart/">Quickstart</a>
  ·
  <a href="https://rapira.rs/download/">Download</a>
  ·
  <a href="https://rapira.rs/benchmarks/">Benchmarks</a>
  ·
  <a href="https://rapira.rs/roadmap/">Roadmap</a>
  ·
  <a href="https://discord.gg/z7dcFATc9Q">Discord</a>
</p>

---

## Architecture

Rapira runs as [one Rust server process](https://rapira.rs/docs/process-model/) that embeds thread-safe (ZTS) PHP through the PHP embed SAPI (`libphp`). The server initializes PHP modules one time with shared OPcache memory and runs a pool of ZTS PHP worker threads for each enabled protocol. Rust calls the PHP interpreter directly over the C ABI: there is no FastCGI, no socket between Rapira and PHP, and no per-request serialization. The maintainers of [RoadRunner](https://github.com/roadrunner-server/roadrunner) develop Rapira.

### Capabilities

- **HTTP server:** Serves HTTP/1.1 requests on single-threaded I/O shards with built-in `zstd` and `gzip` [compression](https://rapira.rs/docs/http/) and in-memory cached [static files](https://rapira.rs/docs/static-files/).
- **gRPC server:** Serves unary and [server-streaming](https://rapira.rs/docs/grpc/#server-streaming) calls over gRPC, gRPC-Web, and Connect on one listener, with reflection, health checks, remote descriptor sets, and bearer-token [authentication](https://rapira.rs/docs/grpc/#authentication).
- **Fiber concurrency:** Holds up to 128 concurrent unsettled units per worker thread in [Dispatcher mode](https://rapira.rs/docs/dispatcher/#concurrent-exchanges) so PHP Fibers handle concurrent I/O-bound work on stock PHP.
- **Observability and tracing:** Serves Prometheus `/metrics` and `/livez` / `/readyz` [health probes](https://rapira.rs/docs/observability/) on a dedicated thread, and exports non-blocking [OpenTelemetry](https://rapira.rs/docs/opentelemetry/) traces over OTLP (`http/protobuf`, `http/json`, or `grpc`) with W3C `traceparent` propagation and PHP child spans.
- **Standalone packaging:** Bundles your PHP app, `rapira.toml`, and `php.ini` into a single executable with [`rapira pack`](https://rapira.rs/docs/packing/) and runs directly from a read-only in-memory `/app` virtual filesystem (VFS) on PHP 8.5 and 8.6.
- **Worker isolation:** Isolates environment variables and working directories per worker thread, inspects live PHP objects without side effects, and uses `mimalloc` as the process allocator.

## Execution modes

| Mode | How it runs | Use case |
| :--- | :--- | :--- |
| **[Classic](https://rapira.rs/docs/classic/)** | Runs the front controller from a clean state for each HTTP request, like `php-fpm`. | Existing PHP apps with no code changes. |
| **[Worker](https://rapira.rs/docs/worker/)** | Starts the app one time per worker thread and calls a PHP handler for each HTTP request with refilled superglobals. | Resident PHP frameworks without changing request handling. |
| **[Dispatcher](https://rapira.rs/docs/dispatcher/)** *(default)* | Starts the app one time per worker thread and delivers units as objects (`Rapira\Http\Exchange`, `Rapira\Grpc\UnaryCall`, `Rapira\Grpc\ServerStreamingCall`) with up to 128 concurrent units per worker via PHP Fibers, streaming responses, and `sendFile()`. | Maximum throughput, HTTP and gRPC services, and concurrent Fiber I/O. |

## Getting started

Download a build for ZTS PHP 8.4, 8.5, or 8.6 from the [download page](https://rapira.rs/download/). Every build includes ZTS PHP through the embed SAPI. Linux builds ship as `.deb`, `.rpm`, dynamic `.tar.gz`, and single-file static `.tar.gz` archives (PHP 8.5 and 8.6) for production deployments. Apple Silicon macOS archives and Windows builds (`x86_64` and `arm64`, via `irm https://rapira.rs/install.ps1 | iex` or `.zip`) provide local development with ZTS feature parity. See the [installation guide](https://rapira.rs/docs/intro/installation/).

To run an existing app in Classic mode, create `rapira.toml` next to the `public` directory:

```toml
[http]
listen = "127.0.0.1:8000"

[http.pool]
entrypoint = "public/index.php"
mode = "classic"
```

Start the server:

```sh
rapira serve rapira.toml
```

Release builds bundle a [standard set of ZTS PHP extensions](https://rapira.rs/docs/intro/installation/#the-bundled-php-runtime). Load extra ZTS extensions through `php.ini`, install them in Docker, or [build ZTS `libphp` from source](https://rapira.rs/docs/intro/build-from-source/#building-php-from-source) without rebuilding Rapira. See the [PHP extensions guide](https://rapira.rs/docs/php-extensions/).

### Docker

Rapira publishes official container images at `ghcr.io/rapira-rs/rapira` for Debian Trixie (`php8.4`, `php8.5`, `php8.6`) and non-root Distroless (`php8.4-distroless`, `php8.5-distroless`, `php8.6-distroless`). Standard images build directly on the official PHP ZTS images and include common extensions. There is no `latest` tag. The container starts `rapira serve /app/rapira.toml`:

```dockerfile
FROM ghcr.io/rapira-rs/rapira:php8.6
COPY . /app
```

See the [Docker guide](https://rapira.rs/docs/intro/installation/#docker), the [Distroless guide](https://rapira.rs/docs/intro/installation/#distroless), and the [framework guides](https://rapira.rs/docs/frameworks/) for [Symfony](https://rapira.rs/docs/frameworks/symfony/), [Laravel](https://rapira.rs/docs/frameworks/laravel/), and [Yii 3](https://rapira.rs/docs/frameworks/yii3/).

## Repositories

| Repository | Description |
| :--- | :--- |
| [rapira](https://github.com/rapira-rs/rapira) | Rust server core, ZTS PHP embed SAPI, HTTP/1.1, gRPC, OpenTelemetry, `rapira pack`, and official Docker images. |
| [rapira-windows](https://github.com/rapira-rs/rapira-windows) | Native Windows ZTS builds (`x86_64` and `arm64`) and PowerShell installer. |
| [contract](https://github.com/rapira-rs/contract) | PHP functions, classes, interfaces, and exceptions provided by Rapira (`rapira/contract`). |
| [sdk-php](https://github.com/rapira-rs/sdk-php) | PHP SDK monorepo for `rapira/http` (PSR-7 factories), `rapira/opentelemetry` (span exporter), and `rapira/testing` (test runner). |
| [symfony](https://github.com/rapira-rs/symfony) | Symfony Runtime integration for HTTP and unary gRPC (`rapira/symfony`). |
| [laravel](https://github.com/rapira-rs/laravel) | Laravel integration supporting Classic, Worker (via Octane), and Dispatcher modes (`rapira/laravel`). |
| [yii-runner-rapira](https://github.com/yiisoft/yii-runner-rapira) | Yii 3 application runner for Classic, Worker, and Dispatcher modes. |
| [docker](https://github.com/rapira-rs/docker) | Standalone `ghcr.io/rapira-rs/php` Docker base images with `libphp.so` on Debian and Alpine. |
| [benchmarks](https://github.com/rapira-rs/benchmarks) | Reproducible benchmark suite for [rapira.rs/benchmarks](https://rapira.rs/benchmarks/). |
| [rapira-rs.github.io](https://github.com/rapira-rs/rapira-rs.github.io) | Source of the [rapira.rs](https://rapira.rs) website and documentation. |
| [rapira-async](https://github.com/rapira-rs/rapira-async) | Experimental async PHP I/O hooks research. |

## Community and contributing

Open PHP SDK issues in the [sdk-php issue tracker](https://github.com/rapira-rs/sdk-php/issues). Open all other bug reports and feature requests in the [Rapira issue tracker](https://github.com/rapira-rs/rapira/issues/new/choose). Ask questions in [GitHub Discussions](https://github.com/orgs/rapira-rs/discussions) or on [Discord](https://discord.gg/z7dcFATc9Q).

Read the [contribution guide](https://github.com/rapira-rs/rapira/blob/main/CONTRIBUTING.md) for contributor access, build, and test instructions before you open a pull request. To support ongoing development, see the [sponsor page](https://rapira.rs/sponsor/).
