## Instructions

To continue with the `cargo` command below, follow [rustup instructions](https://rustup.rs/)

To run the app as a systemd service, follow the instructions on a [README page](https://github.com/twisterarmy/twisterad?tab=readme-ov-file#system).

## Stable

> [!TIP]
> Stable snaps, including pre-compiled binaries, also available on the [Releases page](https://github.com/twisterarmy/twisterad/releases)

``` bash
cargo install twisterad
```
* run `twisterad -c path/to/config.json`

## Repository

* `git clone https://github.com/twisterarmy/twisterad.git`
* `cd twisterad`
* `cargo run -- -c path/to/config.json`

 ## Pre-compiled binary

* `mkdir twisterad && cd twisterad`
* `wget -qc https://github.com/twisterarmy/twisterad/releases/download/0.3.1/twisterad && chmod +x twisterad`
* `wget -qc https://raw.githubusercontent.com/twisterarmy/twisterad/refs/heads/main/config.json`
* `./twisterad --help`
* `./twisterad --config ./config.json --user twisterhtmlUsername --password twisterhtmlPassword --jobs 1`