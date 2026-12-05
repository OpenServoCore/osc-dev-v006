# osc-dev-v006 firmware

The firmware of the OSC Dev V006 board: a cargo workspace with two images for the CH32V006.

| Crate | What it is |
|-------|------------|
| `osc-dev-v006-app` (`app`) | The servo image. It passes the board's configuration to the `run!` macro of [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32). |
| `osc-dev-v006-boot` (`boot`) | The [tinyboot](https://github.com/OpenServoCore/tinyboot) bootloader, in the chip's system flash. |

`board.toml` describes the board: pins, the sense chain, protection and configuration defaults. Both build scripts read it through [osc-board-file](https://github.com/OpenServoCore/osc-board-file). The target is `riscv32ec_zmmul-unknown-none-elf.json`, and `rust-toolchain.toml` selects nightly Rust with `rust-src`.

## Building

```sh
cd firmware
cargo build --release -p osc-dev-v006-app
cargo build --release -p osc-dev-v006-boot
```

`Cargo.lock` pins the revisions of the firmware crates, which are taken from the `main` branch of their repositories. `scripts/build-image.sh <rev>` builds the images of one commit from a clean export and prints the SHA-1 of each `.bin`. Its flags add the measurement images (`--bench`, `--telcost`, `--window`, `--experiment`, `--margin`).

## Documentation

- [docs/v006-feature-budget.md](../docs/v006-feature-budget.md): what each firmware feature costs in flash, RAM, stack and CPU on this board.

## License

Licensed under either of [Apache License, Version 2.0](../LICENSE-APACHE) or [MIT license](../LICENSE-MIT) at your option.
