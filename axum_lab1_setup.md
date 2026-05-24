# Lab 1 --- Axum Project Setup

## 1. Install WSL2 + Ubuntu

``` powershell
wsl --install
```

Check:

``` powersshell
wsl -l -v
```

Update packages:

``` bash
sudo apt update
sudo apt upgrade -y
sudo apt install build-essential curl git pkg-config libssl-dev -y
```

## 2. Install Rust

``` bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Verify:

``` bash
rustc --version
cargo --version
```

## 3. Install Useful Tools

``` bash
rustup component add rustfmt
rustup component add clippy
rustup component add rust-analyzer
cargo install cargo-watch
```

- `rustfmt`: Automatically formats Rust code with standard style.
- `clippy`: Lints Rust code and suggests fixes for common mistakes.
- `rust-analyzer`: Powers IDE features like completion, go-to-definition, and inline diagnostics.
- `cargo-watch`: Re-runs commands on file changes (great for auto-rebuild/restart during development).

## 4. VS Code Extensions

-   Rust Analyzer
-   Remote - WSL

Open workspace:

``` bash
mkdir ~/rust-labs
cd ~/rust-labs
code .
```

## 5. Create Axum Project

``` bash
cargo new axum-lab1
cd axum-lab1
```

## 6. Dependencies

Replace `Cargo.toml`:

``` toml
[package]
name = "axum-lab1"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = "0.8"
tokio = { version = "1", features = ["full"] }
tower = "0.5"
serde = { version = "1", features=["derive"] }
serde_json = "1"
```

Build:

``` bash
cargo build
```

## 7. First Server

Create `src/main.rs` with the sample Axum app.

Run:

``` bash
cargo run
```

Open: http://localhost:3000

## 8. Hot Reload

``` bash
cargo watch -x run
```

## Useful Commands

``` bash
cargo build
cargo run
cargo check
cargo fmt
cargo clippy
cargo test
```
