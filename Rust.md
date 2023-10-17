# Rust

## languange

[Rust lang](https://www.rust-lang.org/)

## installer

[Rust installer](https://rustup.rs/)

### MacOS

```bash
$ xcode select --install
```


## check tools

```bash
$ rustup
```

## check command

```bash
$ rustc --version
$ cargo --version
```

## Create project

```bash
cargo new project_name
cd project_name
cargo build
cargo run
```

## uninstall rustup

```bash
$ rustup self uninstall
```

## extention for vscode

[rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)

## WebAssembly

```bash
$ cargo install wasm-pack
$ wasm-pack --version
$ wasm-pack new hello
$ cd hello
$ wasm-pack build --target web
```
