# Building the unemu release ROMs

Release `v1.17.0-unemu4` publishes three ROMs built from this tree:

| Asset | Size | SHA-256 | Configuration | Version string |
|---|---|---|---|---|
| `seabios-isa.bin` | 131072 | `c93805908ce514f97d4c38cdee319a17e7690ad5d879c243d5cc7cc6328dd789` | `unemu/config` | `1.17.0-unemupc98-isa` |
| `seavgabios-stdvga.bin` | 32768 | `b4488542de4482bfd722f24ea746aa76e31e6889d787ea26189d16bfd7f72561` | `unemu/vgaconfig` | `1.17.0-unemupc-stdvga` |
| `seavgabios-bochs.bin` | 39424 | `080a46fa66f9e8ccfbfd668812a40a4841c9ccf77817081f8a8f677936cfdf32` | `unemu/vgaconfig-bochs` | `1.17.0-unemupc-bochs` |

`seabios-isa.bin` is SeaBIOS for QEMU-style firmware on an ISA board without
PCI (fw_cfg, serial console on COM1, debug console at port 402h, floppy and
ISA ATA boot). `seavgabios-stdvga.bin` is SeaVGABIOS for a standard VGA with no
PCI ROM header and no VBE. `seavgabios-bochs.bin` is SeaVGABIOS for the Bochs
VBE DISPI interface (ports 1CEh/1CFh) with no PCI ROM header: the linear
framebuffer stays at the fixed E0000000h, and the VBE functions report
version 3.0. It falls back to standard VGA when the DISPI interface is absent.

The ISA SeaBIOS is byte for byte the same as in `v1.17.0-unemu3`. Both
SeaVGABIOS ROMs change only in how they find the current video mode: when
the standard video mode byte of the BIOS data area (0449h) names a standard
mode that differs from the mode in SeaVGABIOS's own BIOS data area fields,
they trust the standard byte. A multitasking OS such as Windows 95 keeps
the standard byte per DOS session but not SeaVGABIOS's own fields, so a
DOS session in text mode could otherwise be drawn as the desktop's VBE mode.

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
