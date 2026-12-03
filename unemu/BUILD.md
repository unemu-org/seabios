# Building the unemu release ROMs

Release `v1.17.0-unemu6` publishes three ROMs built from this tree:

| Asset | Size | SHA-256 | Configuration | Version string |
|---|---|---|---|---|
| `seabios-isa.bin` | 131072 | `8a82992bdd89304511c05b8d1b80063aa8a1a379520d2b02e9cda7f47f803119` | `unemu/config` | `1.17.0-unemupc98-isa` |
| `seavgabios-stdvga.bin` | 32768 | `b4488542de4482bfd722f24ea746aa76e31e6889d787ea26189d16bfd7f72561` | `unemu/vgaconfig` | `1.17.0-unemupc-stdvga` |
| `seavgabios-bochs.bin` | 39424 | `080a46fa66f9e8ccfbfd668812a40a4841c9ccf77817081f8a8f677936cfdf32` | `unemu/vgaconfig-bochs` | `1.17.0-unemupc-bochs` |

`seabios-isa.bin` is SeaBIOS for QEMU-style firmware on an ISA board without
PCI (fw_cfg, serial console on COM1, debug console at port 402h, floppy and
ISA ATA boot). `seavgabios-stdvga.bin` is SeaVGABIOS for a standard VGA with no
PCI ROM header and no VBE. `seavgabios-bochs.bin` is SeaVGABIOS for the Bochs
VBE DISPI interface (ports 1CEh/1CFh) with no PCI ROM header: the linear
framebuffer stays at the fixed E0000000h, and the VBE functions report
version 3.0. It falls back to standard VGA when the DISPI interface is absent.

Both SeaVGABIOS ROMs are byte for byte the same as in `v1.17.0-unemu4`.
The ISA SeaBIOS changes only in how it uses its interrupt stack: a low-zone
flag records that the extra stack is in use, interrupt entries that find it
taken run on the caller's stack instead, `stack_hop_back` keeps the caller
stack anchor valid while it still runs on the extra stack, resume runs on
its own 512-byte stack, and POST, INT 18h, INT 19h and resume reset the
extra-stack state. A supervisor that suspends a BIOS interrupt handler and
makes another BIOS call in the same context (Windows 95 DOS boxes do) no
longer overwrites the suspended frame. The shadow RAM lock of
`v1.17.0-unemu5` is unchanged.

To rebuild all three from the release source archive, extract it and run,
from the top of the tree:

    bash unemu/build.sh <output directory>

The script builds each ROM in a clean copy of the tree (without `unemu/`),
with a fixed version string, and checks the SHA-256 values above.

The published ROMs were built with i686-elf GCC 15.2.0 and GNU binutils 2.46
from nixpkgs (the `firmware` development shell of
<https://github.com/unemu-org/unemupc>, `vendor/seabios/fetch.sh`), on
macOS arm64; five independent builds were byte-identical. Other compiler
versions may produce different bytes.
