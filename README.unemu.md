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
- `sercon: stop the receive loop on a missing UART` — `sercon_check_event()`,
  called from the INT 08h timer handler, read the receive buffer register
  while the line status register had its data-ready bit set. A port that
  answers FFh, which is what an absent UART returns and what a protected
  mode OS such as Windows 95 returns to a DOS virtual machine that does not
  own the port, has that bit set forever, so the handler never returned
  once the port had passed the presence check at the start of the call.
  The loop now stops on FFh and reads at most one receive buffer (16 bytes) per call.
  Intended for upstream submission.
- `shadow: lock shadow RAM on the unemu generic ISA boards` — these boards
  have no PCI host bridge and so no PAM registers, and SeaBIOS left
  C0000h-FFFFFh writable after POST. A protected-mode OS could then
  overwrite the shadowed video BIOS: Windows 95's display driver clears
  text memory through a window that reaches C0000h, and the next INT 10h
  in a DOS virtual machine ran the cleared bytes. `make_bios_readonly()`,
  `make_bios_writable()` and so `qemu_reboot()` now fall back to the
  boards' shadow RAM control register (write-protect mask at port 51Ch,
  identification word 5355h at port 51Eh), locking the same 16 KiB
  granules as the PAM path. The i440FX and Q35 bridges are still searched
  first, exactly as upstream does, so a PCI board keeps the PAM path
  unchanged; the fallback only reads port 51Eh and writes nothing unless
  that read returns the identification word. Emulator-specific; not for
  upstream.

## Building

The release ROMs and their configurations are in `unemu/`; see
[`unemu/BUILD.md`](unemu/BUILD.md). The unemu PC emulator builds the same
bytes with `vendor/seabios/fetch.sh` in <https://github.com/unemu-org/unemupc>.
The upstream build instructions in `README` apply unchanged.

## Licence

SeaBIOS is licensed under the GNU LGPLv3; see `COPYING.LESSER`. The fixes in
this fork are under the same licence.
