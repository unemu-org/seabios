# Building the unemu release ROMs

Release `v1.17.0-unemu5` publishes three ROMs built from this tree:

| Asset | Size | SHA-256 | Configuration | Version string |
|---|---|---|---|---|
| `seabios-isa.bin` | 131072 | `c26490bfb3d4307c2308b6e414b531db2879b2acc06c1451a5176261efcd2e73` | `unemu/config` | `1.17.0-unemupc98-isa` |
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
The ISA SeaBIOS changes only in how it locks shadow RAM after POST: on the
unemu generic ISA boards, which have no PCI host bridge and so no PAM
registers, it now write-protects the option ROM granules and F0000h-FFFFFh
through the boards' shadow RAM control (write-protect mask at port 51Ch,
identification word 5355h at port 51Eh) and unlocks it again before POST
and on reboot. PCI machines keep the PAM path, and the fallback writes
nothing unless the identification word reads back.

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
