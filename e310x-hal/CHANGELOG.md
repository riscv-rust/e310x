# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

## [v0.13.0] - 2026-12-21

### Changed

- Bump dependency versions (heapless, embedded-io)
- Bump MSRV to 1.81.0 required by `riscv`
- Update `e310x` dependency and adapt code
- Add interrupt managing methods to `e310x-hal::gpio` module
- Add interrupt managing methods to `e310x-hal::i2c` module
- Add interrupt managing methods to `e310x-hal::serial` module
- Add interrupt managing methods to `e310x-hal::spi` module
- Add embedded-hal-async digital module support to `e310x-hal::gpio` module
- Add embedded-hal-async delay module support to `e310x-hal`
- Add embassy-time-driver support to `e310x-hal`
- Add embedded-hal-async i2c module support to `e310x-hal::i2c` module
- Add embedded-io-async serial module support to `e310x-hal::serial` module
- Add embedded-hal-async spi module support to `e310x-hal::spi` module

## [v0.12.0] - 2024-12-10

### Changed

- Fix `StatefulOutputPin::is_set_high`. It now reads from `output_val`
- UART traits are implemented now from `embedded-hal-nb` 1.0.0
- Update `embedded-hal` to 1.0.0
- Update `riscv` to 0.12.1
- Remove `virq` feature. Now interrupts are handled by `e310x`
- Apply clippy changes
- Use `portable-atomic` with `zaamo` feature to use native `amo*` operations.
- Official target is now `riscv32imc-unknown-none-elf`, as it does not fully support the A extension.
- Update `e310x` dependency and adapt code
- Bump MSRV to 1.76.0

## [v0.10.0] - 2023-03-28

### Added

- Added Pulse Width Modulation interface implementing `embedded_hal::Pwm`
- Added `interrupt` module for vectored interrupt handlers. This module is only active if feature `virq` is selected.

### Changed

- Refactored `e310x-hal::spi` module, splitting the abstraction into `SpiBus` and `SpiExclusiveDevice/SpiSharedDevice` to allow multiple devices on a single SPI bus to co-exist
- Update `e310x` dependency to version 0.11
- Update `riscv` dependency to version 0.10

### Removed

- removed interrupt linking definitions, they are now provided by `e310x` via `svd2rust`

## [v0.9.4] - 2022-07-10

### Changed

- Fixed code still using old `riscv::interrupt::Nr`

## [v0.9.3] - 2021-08-15

### Changed

- Fixed `e310x-hal::delay::Delay` call typo to `delay_ms`

## [v0.9.2] - 2021-07-17

### Changed

- Fixed `e310x-hal::delay::Delay` timing typo with extra 0

## [v0.9.1] - 2021-07-15

### Added

- Added implementation of `embedded_hal::blocking::delay::DelayUs` for `e310x-hal::delay::Delay` using `MTIME`
