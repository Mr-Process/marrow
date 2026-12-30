<div align="center">

<img src="docs/banner.svg" alt="marrow — The good stuff from the inside of std." width="100%">

[![version](https://img.shields.io/badge/version-0.2.0-7c3aed?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-7c3aed?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-a78bfa?style=flat-square)](https://novaterraventures.digital/marrow/)

**The good stuff from the inside of std.**


Site: https://novaterraventures.digital/marrow/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

Two small, tested helpers built on the [Blood](https://github.com/anomalyco/blood) standard library. `marrow` shows `std.iter.filter_map_fold` and the `std.bytes` builder doing real work, in the smallest program that makes both readable.

![marrow running in a terminal](docs/screenshot.png)

## What it does

- `sum_even(xs)` — sums the even numbers in a slice using `std.iter.filter_map_fold<u64, u64, u64>`.
- `join_csv(xs)` — builds `1,2,3,...` in a fresh `std.bytes.Bytes` and returns its text.
- `canonical_uuid(text)` — parses a UUID with `std.Uuid.parse` and returns its lowercase canonical form.
- `main` — runs all three over fixed inputs and prints the lines below.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build          # produces ./blood_std
```

## Usage

```sh
$ ./blood_std
even sum 12
csv 1,2,3,4,6
uuid 017f22e2-79b0-7cc3-98c4-dc0c0c07398f
```

## Tests

Run on 2026-12-29 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=4 executed=0 passed=4 failed=0 skipped=0 refused=0 cached=4

$ blood build
ok: built blood_std.main -> blood_std
```

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Both helpers, `main`, and two tests |
| `package.blood` | Blood package manifest |
| `docs/screenshot.png` | Captured terminal output |
| `docs/banner.svg`, `docs/logo.svg` | Project mark and banner |
| `VERSION`, `CHANGELOG.md`, `LICENSE` | Version, history and MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/marrow/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.2.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```

