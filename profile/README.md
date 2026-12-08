<p align="center">
  <a href="https://rapira.rs">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-dark.jpg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-light.jpg">
      <img src="https://raw.githubusercontent.com/rapira-rs/.github/main/profile/rapira-light.jpg" alt="Rapira" width="560" />
    </picture>
  </a>
</p>

<h3 align="center">Rust speed. Native PHP. Zero bridge overhead.</h3>

<p align="center">
  A single-process Rust application server that embeds ZTS PHP directly over the C ABI.
</p>

<p align="center">
  <a href="https://github.com/rapira-rs/rapira/releases"><img src="https://img.shields.io/github/v/release/rapira-rs/rapira?label=Release&color=1a73e8" alt="Latest release" /></a>
  <a href="https://rapira.rs/docs/intro/installation/#choosing-a-php-version"><img src="https://img.shields.io/badge/PHP-8.4%20%7C%208.5%20%7C%208.6%20ZTS-777BB4" alt="PHP 8.4, 8.5, 8.6 ZTS" /></a>
  <a href="https://github.com/rapira-rs/rapira/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-2ea44f" alt="MIT license" /></a>
  <a href="https://discord.gg/Y7yCJJ8prZ"><img src="https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&logoColor=white" alt="Join Discord" /></a>
  <a href="https://rapira.rs/sponsor/"><img src="https://img.shields.io/badge/Sponsor-rapira--rs-ea4aaa?logo=githubsponsors&logoColor=white" alt="Sponsor Rapira" /></a>
</p>

<p align="center">
  <a href="https://rapira.rs">Website</a>
  ·
  <a href="https://rapira.rs/docs/intro/">Docs</a>
  ·
  <a href="https://rapira.rs/docs/intro/quickstart/">Quickstart</a>
  ·
  <a href="https://rapira.rs/download/">Download</a>
  ·
  <a href="https://rapira.rs/benchmarks/">Benchmarks</a>
  ·
  <a href="https://rapira.rs/roadmap/">Roadmap</a>
</p>

---

## ⚡ Why Rapira

[Rapira](https://github.com/rapira-rs/rapira) embeds thread-safe (ZTS) PHP inside one Rust process with shared OPcache memory and per-protocol worker thread pools. No FastCGI, no local sockets, and no per-request serialization. Created by the maintainers of [RoadRunner](https://github.com/roadrunner-server/roadrunner).

- 🚀 **Direct C ABI:** Runs PHP 8.4, 8.5, and 8.6 worker threads directly from Rust with `mimalloc` and isolated worker environments.
- 🌐 **HTTP and gRPC:** Serves HTTP/1.1 with `zstd`/`gzip` compression and cached static files, plus unary and server-streaming gRPC, gRPC-Web, and Connect.
- 🧵 **Fiber concurrency:** Handles up to 128 concurrent units per worker thread in [Dispatcher mode](https://rapira.rs/docs/dispatcher/) alongside [Worker](https://rapira.rs/docs/worker/) and [Classic](https://rapira.rs/docs/classic/) modes.
- 📡 **Built-in observability:** Exposes Prometheus `/metrics`, `/livez`/`/readyz` probes, and non-blocking [OpenTelemetry](https://rapira.rs/docs/opentelemetry/) OTLP tracing.
- 📦 **Single-binary deploys:** Ships static Linux binaries, Debian Trixie and Distroless [Docker images](https://rapira.rs/docs/intro/installation/#docker), native Windows ZTS builds, and [`rapira pack`](https://rapira.rs/docs/packing/) with an in-memory `/app` VFS.

## 🔌 Ecosystem

| Area | Repositories |
| :--- | :--- |
| ⚙️ **Core & Platforms** | [rapira](https://github.com/rapira-rs/rapira) · [rapira-windows](https://github.com/rapira-rs/rapira-windows) · [docker](https://github.com/rapira-rs/docker) |
| 🧩 **PHP Contracts & SDK** | [contract](https://github.com/rapira-rs/contract) · [sdk-php](https://github.com/rapira-rs/sdk-php) (`http`, `opentelemetry`, `testing`) |
| 🏗️ **Frameworks** | [symfony](https://github.com/rapira-rs/symfony) · [laravel](https://github.com/rapira-rs/laravel) · [yii-runner-rapira](https://github.com/yiisoft/yii-runner-rapira) |
| 📊 **Docs & Benchmarks** | [rapira-rs.github.io](https://github.com/rapira-rs/rapira-rs.github.io) · [benchmarks](https://github.com/rapira-rs/benchmarks) |
| 🧪 **Research** | [rapira-async](https://github.com/rapira-rs/rapira-async) |

## 📚 Start building

Start with the [Quickstart](https://rapira.rs/docs/intro/quickstart/), read the [framework guides](https://rapira.rs/docs/frameworks/) for Symfony, Laravel, and Yii 3, and track upcoming milestones on the [roadmap](https://rapira.rs/roadmap/).

## 💬 Community & Contributing

- 💬 **Chat:** Join the [Rapira Discord](https://discord.gg/Y7yCJJ8prZ) or ask questions in [GitHub Discussions](https://github.com/orgs/rapira-rs/discussions).
- 🐛 **Issues:** Report server bugs and feature requests in [rapira-rs/rapira](https://github.com/rapira-rs/rapira/issues/new/choose) and PHP SDK issues in [rapira-rs/sdk-php](https://github.com/rapira-rs/sdk-php/issues).
- 🤝 **Contribute:** Read [CONTRIBUTING.md](https://github.com/rapira-rs/rapira/blob/main/CONTRIBUTING.md) before opening a pull request.
- 🛡️ **Security:** Report vulnerabilities through our [security policy](https://github.com/rapira-rs/.github/security/policy).
- 💖 **Sponsor:** Support ongoing development on the [sponsor page](https://rapira.rs/sponsor/).
