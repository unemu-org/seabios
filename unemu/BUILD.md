# Building the unemu release ROMs

Release `v1.17.0-unemu3` publishes three ROMs built from this tree:

| Asset | Size | SHA-256 | Configuration | Version string |
|---|---|---|---|---|
| `seabios-isa.bin` | 131072 | `c93805908ce514f97d4c38cdee319a17e7690ad5d879c243d5cc7cc6328dd789` | `unemu/config` | `1.17.0-unemupc98-isa` |
| `seavgabios-stdvga.bin` | 32768 | `1adc6c0fa72b93c5d0659575c992b1bf6f64fd451c444b2a735e22f0a3d6e925` | `unemu/vgaconfig` | `1.17.0-unemupc-stdvga` |
| `seavgabios-bochs.bin` | 39424 | `404d99b010bdf2ba09ef3caaccba7c7578bdec73456fb333e4f7408704d762c2` | `unemu/vgaconfig-bochs` | `1.17.0-unemupc-bochs` |

`seabios-isa.bin` is SeaBIOS for QEMU-style firmware on an ISA board without
PCI (fw_cfg, serial console on COM1, debug console at port 402h, floppy and
ISA ATA boot). `seavgabios-stdvga.bin` is SeaVGABIOS for a standard VGA with no
PCI ROM header and no VBE. `seavgabios-bochs.bin` is SeaVGABIOS for the Bochs
VBE DISPI interface (ports 1CEh/1CFh) with no PCI ROM header: the linear
framebuffer stays at the fixed E0000000h, and the VBE functions report
version 3.0. It falls back to standard VGA when the DISPI interface is absent.

Both SeaVGABIOS ROMs are byte for byte the same as in `v1.17.0-unemu2`.
The ISA SeaBIOS changes only in the serial console: the receive loop run
from the timer interrupt stops when the line status register reads FFh
and reads at most one receive buffer per tick, so a port that a protected
mode OS has taken over can no longer hang the timer interrupt.

To rebuild all three from the release source archive, extract it and run,
from the top of the tree:

    bash unemu/build.sh <output directory>

The script builds each ROM in a clean copy of the tree (without `unemu/`),
with a fixed version string, and checks the SHA-256 values above.

The published ROMs were built with i686-elf GCC 15.2.0 and GNU binutils 2.46
from nixpkgs (the `firmware` development shell of
<https://github.com/unemu-org/unemupc>, `vendor/seabios/fetch.sh`), on
macOS arm64; two independent builds were byte-identical. Other compiler
versions may produce different bytes.
