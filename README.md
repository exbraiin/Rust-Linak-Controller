# Rust LINAK Controller

Control a compatible LINAK standing desk from the command line over Bluetooth Low Energy — written in Rust for a small, fast, dependency-light footprint.

<p align="center">
  <img src="https://img.shields.io/badge/rust-2024%20edition-orange?logo=rust" alt="Rust 2024 edition">
  <img src="https://img.shields.io/badge/Bluetooth-BLE-0082FC?logo=bluetooth" alt="Bluetooth Low Energy">
  <img src="https://img.shields.io/badge/status-experimental-yellow" alt="Experimental status">
</p>

> [!WARNING]
> This tool directly controls a motorized desk. Keep the desk area clear, supervise movement, and stop using the program if the desk behaves unexpectedly. Use only with hardware you are authorized to control.

## Features

- Discover nearby Bluetooth peripherals and print their addresses.
- Connect to a desk by Bluetooth MAC address.
- Move the desk to a target height between **820 mm and 1250 mm**.
- Read the current height while the desk is moving.
- Stop automatically once the target is reached.
- Run interactively or provide the target height as a command-line argument.

## Requirements

- Rust and Cargo with support for the Rust 2024 edition.
- A working Bluetooth adapter and operating-system Bluetooth permissions.
- A compatible LINAK desk exposing the expected BLE characteristics.

## Installation

Clone the repository and build the release binary:

```bash
git clone https://github.com/<your-username>/Rust-Linak-Controller.git
cd Rust-Linak-Controller
cargo build --release
```

The executable is created in `target/release` (`r_linak.exe` on Windows).

## Usage

### 1. Find the desk

Run the program without arguments to scan for nearby BLE devices:

```bash
cargo run --release
```

Copy the desk's Bluetooth MAC address from the output.

### 2. Move interactively

Pass the MAC address, then enter a target height when prompted:

```bash
cargo run --release -- AA:BB:CC:DD:EE:FF
```

The accepted range is `820`–`1250` millimetres.

### 3. Move directly to a target

Pass both the MAC address and target height:

```bash
cargo run --release -- AA:BB:CC:DD:EE:FF 1050
```

The same command can be run with the compiled binary:

```bash
./target/release/r_linak AA:BB:CC:DD:EE:FF 1050
```

## How it works

The controller scans for BLE peripherals, connects to the selected device, discovers its services, and communicates through the desk's movement and height characteristics. It repeatedly reads the current height and sends an up or down command until the target is within a small tolerance, then sends a stop command and disconnects.

The current implementation uses these LINAK BLE characteristic UUIDs:

| Purpose | UUID |
| --- | --- |
| Height read | `99fa0021-338a-1024-8a49-009c0215f78a` |
| Movement control | `99fa0002-338a-1024-8a49-009c0215f78a` |

Because desk firmware and controller hardware can vary, compatibility is not guaranteed for every LINAK model.

## Troubleshooting

- **No devices appear:** make sure Bluetooth is enabled, the desk is powered on, and your OS has granted the application Bluetooth access.
- **The desk is not found:** move closer to the desk and confirm the address exactly as reported by the scan.
- **Connection fails:** disconnect other apps that may already be using the desk and retry.
- **The reported height looks wrong:** the height conversion is tuned to the current desk protocol and may need calibration for another model.

## Development

Format and check the project with Cargo:

```bash
cargo fmt --check
cargo check
```

Build an optimized binary with:

```bash
cargo build --release
```

## Project status

This is an experimental personal project. Contributions, compatibility reports, and improvements to device discovery, calibration, and error handling are welcome.
