# Installation

You can install Bunsan using one of the following methods:

## Using Cargo

If you have Rust installed on your system, you can globally install Bunsan via:

```bash
cargo install bunsan
```

---

## Pre-built Binaries
You can download pre-built binaries for Bunsan from the [Releases](https://github.com/ronnakamoto/bunsan/releases) page. We provide binaries for:

Linux (x86_64)
Windows (x86_64)
macOS (x86_64 / Intel)
macOS (arm64 / Apple Silicon)

Download the appropriate binary for your system and make it executable (on Unix-based systems):

```bash
chmod +x bunsan-*
```

----

## Building from Source

Clone the repository:

```
git clone https://github.com/ronnakamoto/bunsan.git
cd bunsan
```

Build the project:

```
cargo build --release
```

The compiled binary will be available at `target/release/bunsan`.
