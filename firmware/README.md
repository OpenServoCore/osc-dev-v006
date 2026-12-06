# osc-dev-v006 firmware

This folder holds the firmware of the OSC Dev V006 board. The firmware is a servo image and its bootloader, both for the CH32V006.

The firmware is configured for the Rev. 2B board (`hw_rev = 2` in `firmware/board.toml`). Rev. 3A moves pins, and its board configuration follows when a Rev. 3A board runs.

This folder is a cargo workspace with two images. `app` (`osc-dev-v006-app`) is the servo image. It passes the board's configuration to the `run!` macro of [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32), which holds the servo firmware. `boot` (`osc-dev-v006-boot`) is the [tinyboot](https://github.com/OpenServoCore/tinyboot) bootloader. It runs from the chip's system flash and installs new app images over the bus.

## Building

The build needs nightly Rust with `rust-src`. `rust-toolchain.toml` selects it.

```sh
cd firmware
cargo build --release -p osc-dev-v006-app
cargo build --release -p osc-dev-v006-boot
```

The ELF files are in `target/riscv32ec_zmmul-unknown-none-elf/release/`.

To get the images to flash, run `scripts/build-image.sh` from the repository root. It builds one commit from a clean export and writes the ELF, the raw `.bin` and the SHA-1 of each image. It needs the `llvm-tools` component (`rustup component add llvm-tools`). It prints the folder it writes to.

```sh
scripts/build-image.sh HEAD
```

The script writes the images to `~/.cache/osc-build/out/<rev>/`. When `$OSC_BUILD_ROOT` is set, it writes them to `$OSC_BUILD_ROOT/out/<rev>/`.

## Flashing

On a new board, write both images over a WCH-LinkE on J201 with [wlink](https://github.com/ch32-rs/wlink). Run it from the folder that `scripts/build-image.sh` wrote. The bootloader goes into system flash at `0x1FFF0000` and the app goes to `0x08000000`:

```sh
wlink flash --address 0x1FFF0000 osc-dev-v006-boot.bin
wlink flash --address 0x08000000 osc-dev-v006-app.bin
```

`wlink flash osc-dev-v006-app.elf` also writes the app, from its ELF and with no address. The boot ELF links at the alias address 0, so the bootloader is always written from its `.bin`.

The first boot also sets the USER option byte with wlink. The `wlink unprotect` command rewrites it from `0xF7` to `0xFF`, which sets `RST_MODE=11` ([board reference, First boot](../docs/board-reference.md#first-boot)).

When the board runs the bootloader, a new app image can be installed over the bus with [osc-bus](https://github.com/OpenServoCore/osc-bus) through the [osc-host-ch32](https://github.com/OpenServoCore/osc-host-ch32) USB adapter:

```sh
osc-bus flash osc-dev-v006-app.bin --rate 1000000
```

The bootloader accepts only an app image with the same compatibility key. The key is `[board] compat` in `board.toml`.

## Feature flags

The features of `osc-dev-v006-app` build the measurement images. None is on by default. Each feature except `defmt` has a flag in `scripts/build-image.sh`. The flag builds that image beside the release images.

| Feature | Script flag | What it adds |
|---------|-------------|--------------|
| `defmt` | - | defmt logging over RTT. |
| `bench` | `--bench` | Probe counters that a debug probe can read. The timing records are one example. The `budgets` test of [osc-bench](https://github.com/OpenServoCore/osc-bench) checks them against the budget table. The wire and the control table do not change. |
| `bench-telcost` | `--telcost` | The cost of each telemetry step, with no bus record. Includes `bench`. |
| `bench-window` | `--window` | More timing records. gamma(k) is the longest time that the bodies of k ticks in a row took, for k = 2, 4, 10 and 20. The records also count the ticks that took 30 us or more. The entry lateness is the longest time that another context held a tick off. Includes `bench`. |
| `experiment` | `--experiment` | The experiment image that the [notebooks](https://github.com/OpenServoCore/notebooks) capture with. |
| `margin` | `--margin` | The loop-margin stimulus ([kernel sec 2.7](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/osc-servo-kernel.md)). A host uses it to read the margins of the control loops. Includes `bench`. |

## Concepts

**The board config, `board.toml`, describes the board.** It holds the pins, the sense chain, the protection limits and the configuration defaults. A comment gives the reason for each value. The build scripts of both images read it through [osc-board-spec](https://github.com/OpenServoCore/osc-board-spec), so the app and the bootloader are built from the same file.

**The firmware crates come from their `main` branches.** `Cargo.toml` takes them from git, and `Cargo.lock` pins the revision of each.

**Measured and released images come from `scripts/build-image.sh`.** The function layout of an image depends on the path it is built from. Cargo hashes the absolute path of a path dependency outside the workspace (a local `[patch]`) into the symbol names, and rustc orders the functions by those names. The script builds every image from one fixed path, so two builds of one commit have one layout.

## Further reading

- [docs/v006-feature-budget.md](../docs/v006-feature-budget.md): what each firmware feature costs in flash, RAM, stack and CPU on this board.
- [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32): the chip layer, its `run!` macro and the V006 performance notes.
- [driver-pattern sec 2.6](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/driver-pattern.md) in osc-servo-drivers: the tables of `board.toml`, their units and the checks that the compiler runs on each value when it builds the image.
- [tinyboot](https://github.com/OpenServoCore/tinyboot): the bootloader.

## License

The firmware is licensed under either of [Apache License, Version 2.0](../LICENSE-APACHE) or [MIT license](../LICENSE-MIT) at your option.
