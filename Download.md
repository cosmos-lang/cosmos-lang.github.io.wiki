# Installation

Download the [latest release](https://github.com/cosmos-lang/cosmos-lang.github.io/files/11320145/cosmos-0.4.0.zip).

## Building

1. Install Swi-Prolog (v7+).
2. Type `make` on Windows or `make unix` on Linux.

This should work on any system that can run Swi-Prolog.

You may have to set COSM_PATH manually and use `make base` on some systems. Otherwise, Cosmos is cross-platform.

You can test that the installation has succeeded.

```
$ cosmos -v
"Cosmos 0.xx - (Pl)"
```
