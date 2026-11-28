# SeaBIOS for the unemu emulators

This repository is a fork of [SeaBIOS](https://www.seabios.org)
(upstream: <https://github.com/coreboot/seabios>), kept for the unemu
emulators' period PC machines. The branch `main` is an upstream release
plus the fixes listed below; nothing else is changed.

Base: upstream `rel-1.17.0` (`b52ca86e094d19b58e2304417787e96b940e39c6`).

## Fixes on top of upstream

- Probe the math coprocessor before reporting it in INT 11h and enabling IRQ13.
- `byteorder: avoid bswap so SeaBIOS runs on an 80386` — `__swab32()`
  used the `bswapl` instruction, which the 80386 lacks. It is reached from
  the QEMU fw_cfg code and from the ATA and block command code, so a build
  stopped with an invalid opcode on a real 386. The swap is now computed in
  C; with `-march=i386` gcc does not emit `bswap` for it. Intended for
  upstream submission.
- `vgasrc: bochsvga: drop modes whose depth the interface refuses` —
  `bochsvga_setup()` removed only the modes above the GETCAPS maximum width
  or depth or beyond the video memory. A Bochs VBE (DISPI) implementation
  that refuses a lower depth, for example one without the 4bpp planar modes
  102h, 104h and 106h, ignores the BPP write, yet those modes stayed listed
  and setting one reported success with the previous depth still in place.
  Each mode's depth is now written to BPP and read back at init, while
  DISPI is disabled, and refused depths are removed. Bochs and QEMU accept
  every depth in the mode table, so their mode lists do not change.
  Intended for upstream submission.

## Building

The release ROMs and their configurations are in `unemu/`; see
[`unemu/BUILD.md`](unemu/BUILD.md). The unemu PC emulator builds the same
bytes with `vendor/seabios/fetch.sh` in <https://github.com/unemu-org/unemupc>.
The upstream build instructions in `README` apply unchanged.

## Licence

SeaBIOS is licensed under the GNU LGPLv3; see `COPYING.LESSER`. The fixes in
this fork are under the same licence.
