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
- `stacks: do not reenter the extra stack while a handler owns it` — every
  hardware interrupt entry, and every software interrupt entry with
  `CONFIG_ENTRY_EXTRASTACK`, built its frame at `StackPos` on the single
  extra stack. Only `stack_hop_back()` moved `StackPos`, so an entry made
  while a handler was still running on the extra stack, without having
  hopped back, overwrote that handler's frame. Windows 95 does this in a
  DOS virtual machine: it suspends `handle_08` at a trapped port read (the
  serial console's line status read) and then calls INT 15h in the same
  virtual machine, on the same stack; when `handle_08` resumed it returned
  through the overwritten frame and faulted. A flag in the low zone,
  `ExtraStackInUse`, now marks the extra stack busy: an entry sets it
  before it switches to the extra stack and clears it only after it has
  switched back and read its frame. An entry that finds the flag set runs
  on its caller's stack through `irqentry_arg`, as a classic BIOS does and
  as the `CONFIG_ENTRY_EXTRASTACK=n` software entries already do.
  `stack_hop_back()` clears the flag only while its function runs on the
  caller's stack, and it moves `StackPos` down only after it has left the
  extra stack and back before it returns to it, so code that runs on the
  extra stack, nested entries included, always finds the caller's stack
  pointer stored just below `StackPos`; `stack_hop()` stores that pointer
  before it switches. The resume entry now runs on its own 512-byte stack
  in the low zone instead of the top of the extra stack, because a program
  that resets the CPU and continues through 40h:67h may still have BIOS
  frames on the extra stack, and `on_extra_stack()` now also checks the
  upper end of the extra stack. POST, INT 18h, INT 19h and the 32-bit
  resume path (S3 resume or reboot) abandon every context that may be
  using the extra stack, so they reset `StackPos` and the flag. Entries
  that do not nest behave as before. Intended for upstream submission.

## Building

The release ROMs and their configurations are in `unemu/`; see
[`unemu/BUILD.md`](unemu/BUILD.md). The unemu PC emulator builds the same
bytes with `vendor/seabios/fetch.sh` in <https://github.com/unemu-org/unemupc>.
The upstream build instructions in `README` apply unchanged.

## Licence

SeaBIOS is licensed under the GNU LGPLv3; see `COPYING.LESSER`. The fixes in
this fork are under the same licence.
