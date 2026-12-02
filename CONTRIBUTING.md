# Contributing to Rivervo's open-source packages

Thanks for helping! This guide covers every repository in [github.com/rivervo](https://github.com/rivervo), in particular the **Laravel Rust packages** (`laravel-*`): Rust ports of popular Laravel PHP packages.

## Ground rules for the Laravel Rust ports

- **Same behaviour as the PHP package.** Each port follows one release of its PHP original (named in its README): the same concepts, tables and columns, config variables, events and behaviour, with Rust naming. A change that makes a port differ from PHP needs a reason in the PR — usually that Rust or Laravel Rust can't do it the PHP way, or that the PHP package has a bug (then link the upstream issue or PR).
- **Laravel Rust idioms.** Use the framework's own APIs (service providers, config sections, models, migrations, events, the HTTP client and its fakes) — see the [Laravel Rust docs](https://github.com/laravel/rust-framework/tree/0.x/docs).
- **One change per pull request**, with tests.

## Before you open a pull request

```shell
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

CI runs the same checks, plus the minimum supported Rust version (`rust-version` in `Cargo.toml`), the docs and the package contents. A pull request is merged only when CI is green.

Tests that need an outside service (a payment provider's sandbox, a mock server) are marked `#[ignore]` and described in the package's README; you don't need them for most changes.

## Pull requests

- Target the `main` branch.
- Describe **what** changes and **why**. For a behaviour change, show the PHP package's behaviour you're matching.
- Add or update tests. Bug fixes come with a test that fails without the fix.
- Update the README when you change public API or configuration, and add a line under **Unreleased** in `CHANGELOG.md` if the package has one.
- Keep commits focused; we squash when merging.

## Reporting bugs and asking questions

- **Bugs and feature requests:** open an issue with the template.
- **Questions and discussion:** the Laravel Rust Community chat — [@laravelrust_chat](https://t.me/laravelrust_chat) on Telegram.
- **Security issues:** never in a public issue — see [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the repository's license (MIT for the Laravel Rust packages).
