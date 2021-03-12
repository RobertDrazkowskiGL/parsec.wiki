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
**Prerequisites**<br>
At least two consoles (terminals) are needed.<br>
The Parsec binaries must be compiled with direct authenticator built-in, e.g. using below command:<br>
`user@host:~/parsec$ cargo build --features "cryptoauthlib-provider all-authenticators"`
### First console: Start parsec
`user@host:~/parsec$ RUST_LOG=info ./target/debug/parsec -c e2e_tests/provider_cfg/cryptoauthlib/config.toml`
### Second console: run tests
`user@host:~/parsec$ cd e2e_tests`<br>
`user@host:~/parsec/e2e_tests$ cargo test --features cryptoauthlib-provider normal_tests`
## Integration tests run by github CI
Please note - all below tests must pass to make merging a pull request possible.<br>
Hint - these tests are run in their containers and take a lot of time and consume a lot of disk space as well.<br>
Check using `df` if there is enough disk space (around 10GB) **before** every test.<br>
If not `docker container ls -al` together with `docker rm` can help.<br>
Please also note, that as long as there is no good _CryptoAuthentication Library_ in-software emulator, running end-to-end tests of a cryptoauthlib-provider is impossible in github CI.
### Integration tests using Mbed Crypto provider
#### Build the container
`user@host:~/parsec$ docker build -t mbed-crypto-provider e2e_tests/provider_cfg/mbed-crypto`<br>
#### Run the container to execute the test script
`user@host:~/parsec$ docker run -v $(pwd):/tmp/parsec -w /tmp/parsec mbed-crypto-provider /tmp/parsec/ci.sh mbed-crypto`<br>

### Integration tests using PKCS 11 provider
#### Build the container
`user@host:~/parsec$ docker build -t pkcs11-provider e2e_tests/provider_cfg/pkcs11`<br>
#### Run the container to execute the test script
`user@host:~/parsec$ docker run -v $(pwd):/tmp/parsec -w /tmp/parsec pkcs11-provider /tmp/parsec/ci.sh pkcs11`<br>

### Integration tests using TPM provider
#### Build the container
`user@host:~/parsec$ docker build -t tpm-provider e2e_tests/provider_cfg/tpm`<br>
#### Run the container to execute the test script
`user@host:~/parsec$ docker run -v $(pwd):/tmp/parsec -w /tmp/parsec tpm-provider /tmp/parsec/ci.sh tpm`<br>

### Various tests targeting a Parsec image with all providers included
#### Build the container
`user@host:~/parsec$ docker build -t all-providers e2e_tests/provider_cfg/all`<br>
#### Run the container to execute the test script
`user@host:~/parsec$ docker run -v $(pwd):/tmp/parsec -w /tmp/parsec all-providers /tmp/parsec/ci.sh all`<br>