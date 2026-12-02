<p align="center">
  <a href="https://rapira.rs">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-dark.jpg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-light.jpg">
      <img src="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-light.jpg" alt="Rapira" width="560" />
    </picture>
  </a>
</p>

<p align="center">A Rust application server for PHP.</p>

<p align="center">
  <a href="https://rapira.rs">Website</a>
  ·
  <a href="https://rapira.rs/docs/intro/">Documentation</a>
  ·
  <a href="https://rapira.rs/docs/intro/quickstart">Quickstart</a>
  ·
  <a href="https://github.com/rapira-rs/rapira/releases">Releases</a>
</p>

## About Rapira

Rapira loads non-thread-safe (NTS) PHP into the server process through the PHP embed SAPI and calls the interpreter directly. There is no FastCGI, no socket between Rapira and PHP, and no serialization for each request. The maintainers of [RoadRunner](https://github.com/roadrunner-server/roadrunner) develop Rapira.

Rapira serves:

- HTTP/1.1 requests and static files.
- Unary gRPC, gRPC-Web, and Connect calls on one listener.
- Prometheus metrics and the `/livez` and `/readyz` health probes.

Rapira has three execution modes:

- [Classic](https://rapira.rs/docs/classic) runs the front controller for each request, as `php-fpm` does. The application does not need code changes.
- [Worker](https://rapira.rs/docs/worker) initializes the application one time for each worker and calls a handler for each request.
- [Dispatcher](https://rapira.rs/docs/dispatcher) gives each request to the application as an object: `Rapira\Http\Exchange` for HTTP, `Rapira\Grpc\UnaryCall` for gRPC. This is the default mode.

## Getting started

Download a build for PHP 8.4, 8.5, or 8.6 from the [download page](https://rapira.rs/download). Each build includes NTS PHP. Rapira runs on Linux and macOS. The Windows builds are for local development only. See the [installation guide](https://rapira.rs/docs/intro/installation).

To run an existing application in Classic mode, create `rapira.toml` next to the `public` directory:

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

The builds include a [fixed set of PHP extensions](https://rapira.rs/docs/intro/installation#the-libphp-build). For other extensions, [build an NTS `libphp`](https://rapira.rs/docs/intro/build-from-source#building-php-from-source). You do not need to rebuild Rapira.

The `ghcr.io/rapira-rs/rapira:php8.4`, `php8.5`, and `php8.6` images contain Rapira, NTS PHP, and common PHP extensions on Debian Trixie. There is no `latest` tag. The image starts `rapira serve /app/rapira.toml`:

```dockerfile
FROM ghcr.io/rapira-rs/rapira:php8.5
COPY . /app
```

See the [Docker guide](https://rapira.rs/docs/intro/installation#docker) and the [framework guides for Symfony, Laravel, and Yii 3](https://rapira.rs/docs/frameworks/).

## Main repositories

- [rapira](https://github.com/rapira-rs/rapira): the Rust server core and its integration with the PHP embed SAPI.
- [contract](https://github.com/rapira-rs/contract): the functions, classes, interfaces, and exceptions that Rapira gives to PHP code, as the `rapira/contract` Composer package. Rapira provides the implementations.
- [sdk-php](https://github.com/rapira-rs/sdk-php): the `rapira/http` PSR-7 request factories and the `rapira/testing` test utilities.
- [yii-runner-rapira](https://github.com/yiisoft/yii-runner-rapira): the Yii 3 application runner for all three modes.
- [docker](https://github.com/rapira-rs/docker): the `ghcr.io/rapira-rs/php` images with `libphp.so`, NTS and ZTS, on Debian and Alpine. The Rapira image uses the NTS Debian image as its base.
- [rapira-rs.github.io](https://github.com/rapira-rs/rapira-rs.github.io): the source of the [rapira.rs](https://rapira.rs) documentation site.

## Contributing

Open PHP SDK issues in the [sdk-php issue tracker](https://github.com/rapira-rs/sdk-php/issues). Open all other issues in the [Rapira issue tracker](https://github.com/rapira-rs/rapira/issues). See the [contribution guide](https://github.com/rapira-rs/rapira/blob/main/CONTRIBUTING.md) for build and test instructions.
