## Building
`user@host:~/parsec$ cargo build --features cryptoauthlib-provider`
## Checking code formatting
`user@host:~/parsec$ cargo fmt --all -- --check`
## Checking lints
`user@host:~/parsec$ cargo clippy --all-targets --features cryptoauthlib-provider -- -D clippy::all -D clippy::cargo`
## Doc tests
`user@host:~/parsec$ cargo test --doc --features cryptoauthlib-provider`
## Unit tests
`user@host:~/parsec$ cargo test --lib --features cryptoauthlib-provider`
## End-to-end tests
**Prerequisite** Two consoles (terminals) are needed as well as a built parsec binary (see above)
### First console: Start parsec
`user@host:~/parsec$ RUST_LOG=info ./target/debug/parsec -c e2e_tests/provider_cfg/cryptoauthlib/config.toml`
### Second console: run tests
`user@host:~/parsec$ cd e2e_tests`<br>
`user@host:~/parsec/e2e_tests$ cargo test --features cryptoauthlib-provider normal_tests`