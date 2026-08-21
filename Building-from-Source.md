# Building from source

InLook is a small Rust project. You need a recent stable toolchain; the **minimum supported Rust version (MSRV) is 1.88**, verified in CI (the `mail-parser` and `icu` dependencies pull the floor up).

```sh
git clone https://github.com/StruisICT/InLook
cd InLook
cargo build --release
cargo run --release -- test/sample.eml
```

## Linux system dependencies

The WebView (wry/WebKitGTK) needs:

```sh
sudo apt-get install -y libwebkit2gtk-4.1-dev libgtk-3-dev \
  libayatana-appindicator3-dev librsvg2-dev
```

## Tests

```sh
cargo test --release        # unit + golden snapshot tests
cargo fmt --all -- --check  # format gate
cargo clippy --all-targets --release -- -D warnings
```

The `.msg` test fixtures are generated with `cargo run --example gen_msg_fixtures`.

For architecture, conventions, packaging, and the release process, see [`AGENTS.md`](https://github.com/StruisICT/InLook/blob/main/AGENTS.md) in the repository.
