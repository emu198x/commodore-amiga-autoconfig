# commodore-amiga-autoconfig

The Amiga's Zorro II autoconfig protocol, as a Rust crate you can use on its
own: the state machine an expansion board runs so that `expansion.library`
can find it at boot and map it.

| Crate | Registry |
|---|---|
| [`emu198x-commodore-amiga-autoconfig`](https://github.com/emu198x/commodore-amiga-autoconfig/tree/main/crates/emu198x-commodore-amiga-autoconfig) | [crates.io](https://crates.io/crates/emu198x-commodore-amiga-autoconfig) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Amiga machines use it.

## What it models

On reset the first unconfigured board answers in the probe window at
`$E80000-$E8007F`. The crate covers:

- **The config ROM.** Reads of the board's 64-byte ROM, where each byte is
  split across two word-aligned offsets, every bit is inverted except the
  whole `ER_TYPE` byte, and the nibble arrives in the top four bits of the
  word.
- **Base-address writes.** The low nibble goes to `$E8004A` first. The
  final write to `$E80048` maps the board.
- **The shut-up escape** at `$E8004C`.
- **RAM behind the board** once it is configured.

It ships one board type, Zorro II fast RAM, which is enough to give Exec
Zorro II memory. The host forwards the reads and writes that fall in the
probe window and in the board's mapped range. The crate owns no bus and
makes no callbacks.

This is a protocol model, not a single chip. The source names no hardware
revisions, and I have not checked whether any board or machine behaves
differently.

## Using it

```rust
use emu198x_commodore_amiga_autoconfig::{AutoconfigBoard, AutoconfigState};

// A 1 MiB Zorro II fast RAM board, waiting to be configured.
let board = AutoconfigBoard::fast_ram(1024);
assert_eq!(board.state(), AutoconfigState::Unconfigured);
assert!(board.visible_in_probe_window());
```

The [API documentation](https://docs.rs/emu198x-commodore-amiga-autoconfig)
is on docs.rs.

## How it is checked

The crate has no `tests/` directory. Its tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/commodore-amiga-autoconfig/blob/main/crates/emu198x-commodore-amiga-autoconfig/src/lib.rs).
The module documentation lists three references for the protocol: the
*Amiga Hardware Reference Manual*, third edition, chapter 7; the *Amiga
Expansion Series ZORRO II* specification of November 1987; and the AmigaOS
`libraries/configregs.i` file. The tests do not say which of them each
assertion follows.

| Area | Checked against |
|---|---|
| Config ROM reads, size codes, manufacturer ID, base-address assignment, shut-up, floating bus after configuration, state validation | The tests' own expectations. No outside source is named by the tests. |

No test here compares the crate with a reference emulator or with a
recording from a real Amiga.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Acommodore-amiga-autoconfig),
where this crate's issues carry the `chip:commodore-amiga-autoconfig` label.
This list was last checked against it on 10 December 2026.

No accuracy bugs are open against this crate.

## Uncertainties

These are places where I don't know that the crate is right.

Nothing is recorded as uncertain.

## Not modelled

- **Other board types.** Only fast RAM exists. The source says other types,
  such as SCSI, network and video boards, would share the probe state machine
  and layer on top of it.
  ([emu198x#108](https://github.com/emu198x/emu198x/issues/108))
- **Chains of several boards.** The source calls chained multi-board
  configurations a later milestone.
  ([emu198x#108](https://github.com/emu198x/emu198x/issues/108))
- **Zorro III.** The source marks the Zorro III board class as not modelled.
  The wider expansion fabric, including Zorro III, is tracked in
  [emu198x#832](https://github.com/emu198x/emu198x/issues/832).

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Amiga model and the board, include the
program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite such as vAmigaTS.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/commodore-amiga-autoconfig/blob/main/crates/emu198x-commodore-amiga-autoconfig/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
