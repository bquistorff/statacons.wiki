

This page walks through the smallest possible example of using a **frameset**
(a `.dtas` file) as a build target in `statacons`. It assumes you are already
comfortable with plain `.dta` targets (see [Getting Started](Getting-Started))
and just want to see framesets in action.

The example below is a annotated version of the "legacy" fixture in
the project's own test suite
([`frames/tests/code/dtas_legacy_producer.do`](https://github.com/bquistorff/statacons/blob/main/frames/tests/code/dtas_legacy_producer.do),
[`dtas_legacy_consumer.do`](https://github.com/bquistorff/statacons/blob/main/frames/tests/code/dtas_legacy_consumer.do),
and
[`SConstruct-legacy`](https://github.com/bquistorff/statacons/blob/main/frames/tests/SConstruct-legacy)).

## What is a frameset?

A Stata **frame** is a block of data held in memory alongside your usual
(default) dataset -- see Stata's own `help frames`. A **frameset** is a single
file on disk, with extension `.dtas`, that bundles several frames together.
You create one with `frames save ..., frames(name1 name2 ...)` and reopen one
with `frames use "file.dtas"`.

Framesets are useful anywhere you would otherwise juggle several small
companion `.dta` files that only make sense together -- for example, a main
dataset plus a lookup table it links to. `statacons` can treat a `.dtas` file
as a single build target or dependency, just like a `.dta` file.

## Prerequisites

- Stata 18 or newer (frames themselves need 18+; `statacons` also needs 18+
  to compute a frameset-aware signature -- see the note on `frameset_signing`
  below).
- `pystatacons` >= 3.1.0:
  ```
  pip install --upgrade pystatacons
  ```
- The `complete_datasignature` ado-file available on your `adopath` (installed
  the same way as the rest of the `statacons` ado files -- see
  [Getting Started](Getting-Started) / [Manual installation](Manual-installation)).

If you are on Stata < 18, `statacons` falls back to a plain MD5 checksum of
the `.dtas` file (no frame-by-frame awareness) and prints a one-time-per-run
warning. This is controlled by the `frameset_signing` option in
`config_project.ini` -- `auto` falls back to MD5 with that warning (the default if `frameset_signing` is not specified);
`enabled` raises a hard error instead, forcing Stata 18+ across the team;
`disabled` always uses MD5, with no version check and no warning. The default

## Step 1: the producer -- build the frameset

`code/dtas_producer.do`:

```stata
sysuse auto, clear
frame put * if foreign == 1, into(foreign_cars)
frame put * if foreign == 0, into(domestic_cars)
frames save "outputs/myset.dtas", frames(default foreign_cars domestic_cars) replace
```

This splits Stata's built-in `auto` dataset into two frames (`foreign_cars`,
`domestic_cars`) and saves all three frames -- including `default`, which
still holds the full, unsplit dataset -- into a single frameset file.

## Step 2: the consumer -- read the frameset back

`code/dtas_consumer.do`:

```stata
frames use "outputs/myset.dtas", clear
frame change foreign_cars
keep make price
save "outputs/foreign_from_dtas.dta", replace
```

This reopens the frameset, switches to the `foreign_cars` frame, and saves a
plain `.dta` derived from just that frame. From here on, `foreign_from_dtas.dta`
behaves exactly like any other `statacons` target -- it just happens to be
downstream of a frameset instead of a `.dta`.

## Step 3: the SConstruct

```python
import pystatacons
env = pystatacons.init_env()

env.StataBuild(
    target=['outputs/myset.dtas'],
    source='code/dtas_producer.do'
)
env.StataBuild(
    target=['outputs/foreign_from_dtas.dta'],
    source='code/dtas_consumer.do',
    depends=['outputs/myset.dtas']
)
```

Nothing here is frameset-specific -- it is the same `env.StataBuild()` pattern
you would use for any two-step `.do` file pipeline. The only thing that
changes is the file extension of the intermediate target, `.dtas` instead of
`.dta`, and `depends=` wiring the consumer to it as usual.

## Step 4: build it

```
. statacons
```

The first run builds both `outputs/myset.dtas` and
`outputs/foreign_from_dtas.dta`. Run `statacons` again with nothing changed,
and both targets are left alone -- `statacons` does not just check
timestamps, it recomputes a content-based signature for `myset.dtas` (see
below) and compares it to the signature it saw last time.

If you then edit `dtas_producer.do` so that only `domestic_cars` changes,
rerunning `statacons` rebuilds `myset.dtas`, because the frameset's aggregate
signature changed -- and since `foreign_from_dtas.dta` `depends=` on the
whole `.dtas` file, it rebuilds too, even though the frame it actually reads
(`foreign_cars`) did not change. What the frameset signature buys you is not
partial rebuilds within a single `.dtas` file, but a fast, precise
diagnostic: the signature string tells you exactly which frame moved, which
is invaluable when you are trying to figure out *why* something rebuilt.

## What's actually happening: custom datasignatures

`statacons` does not decide whether to rebuild a `.dta` or `.dtas` target
using its modification timestamp or a raw MD5 of the file's bytes. Both would
cause spurious rebuilds -- re-saving a dataset with different compression, or
just touching the file, changes its bytes and its timestamp without changing
any actual data. Instead, `statacons` calls a Stata ado-file,
`complete_datasignature`, which builds a signature from the *data itself*
(plus, optionally, its metadata), and feeds that string to SCons as the
file's content signature. This is what the "custom datasignature" setting
(`use_custom_datasignature` in `config_project.ini`) controls.

### A plain `.dta`: one signature string

For a single dataset, `complete_datasignature` extends Stata's own
`datasignature` command. Loading `sysuse auto` and running each variant gives:

```
. datasignature
  74:12(71728):3831085005:1395876116

. complete_datasignature, nometa
74:12(71728):3831085005:1395876116

. complete_datasignature, labels_formats_only
74:12(71728):3831085005:1395876116:1009621514

. complete_datasignature
74:12(71728):3831085005:1395876116:2333556200
```

- `nometa` is identical to plain `datasignature` -- data only, no metadata.
- `labels_formats_only` adds a checksum of variable formats, variable labels,
  and value labels.
- The bare command (the default, `use_custom_datasignature = Strict`) adds a
  checksum of *all* metadata: formats, labels, notes, and characteristics.

Either way, a plain `.dta` gets exactly **one** signature string.

### A frameset `.dtas`: one signature string per frame, concatenated

For a `.dtas` file, `complete_datasignature, frameset_file("...")` opens the
frameset, signs each frame **individually** using the same logic as above
(alphabetically by frame name), and joins the results into one string:
`frame1=sig1|frame2=sig2|...`. Signing `myset.dtas` from Step 1 gives:

```
. complete_datasignature, frameset_file("outputs/myset.dtas")
default=74:12(71728):3831085005:1395876116:2333556200|domestic_cars=52:12(71728):2227214138:832291364:2333556200|foreign_cars=22:12(71728):1586896015:563518958:2333556200
```

Two things worth noticing:

1. **The `default` slot matches the plain-`.dta` signature above exactly**
   (`74:12(71728):3831085005:1395876116:2333556200`). That's because
   `default` still holds the complete, unmodified `auto` dataset -- a frame's
   slot in a frameset signature is computed exactly the same way a plain
   `.dta` file's signature would be.
2. Frames are sorted alphabetically (`default`, `domestic_cars`,
   `foreign_cars`) regardless of the order they were created or listed in
   `frames save`, so the signature is stable across equivalent workflows.

### Changing one frame only moves its slot

This is the property that makes frameset-aware signing worth having. Starting
from the signature above, bump one price in `domestic_cars` only and re-save:

```stata
frames use "outputs/myset.dtas", clear
frame change domestic_cars
replace price = price + 1 in 1
frames save "outputs/myset.dtas", frames(default foreign_cars domestic_cars) replace
```

```
. complete_datasignature, frameset_file("outputs/myset.dtas")
default=74:12(71728):3831085005:1395876116:2333556200|domestic_cars=52:12(71728):282606446:3114486380:2333556200|foreign_cars=22:12(71728):1586896015:563518958:2333556200
```

Compare the two signatures side by side:

```
before: default=...2333556200|domestic_cars=52:12(71728):2227214138:832291364:2333556200|foreign_cars=...
after:  default=...2333556200|domestic_cars=52:12(71728):282606446:3114486380:2333556200|foreign_cars=...
```

`default` and `foreign_cars` are byte-for-byte identical; only the
`domestic_cars` slot moved. If a downstream target only truly depended on
`foreign_cars`, this is exactly the diagnostic you would read to confirm
"nothing that matters to me changed" -- even though the frameset's overall
signature (and hence its SCons-visible signature) did change, and any target
that `depends=` on the whole `.dtas` file will still rebuild.

## Where to go next

- The fuller test suite this example is drawn from --
  [`frames/tests/README-tests.md`](https://github.com/bquistorff/statacons/blob/main/frames/tests/README-tests.md) --
  walks through edge cases: linked (`frlink`) and alias (`fralias`) frames,
  malformed `.dtas` files, single-frame and empty framesets, and interactive
  vs. batch behavior.
- `help complete_datasignature` (or the `.sthlp` in `code/ado/plus/c/` /
  the package's `ado/c/` directory) documents every option, including
  `skip_char()` for excluding specific characteristics (such as
  timestamp-like ones) from the signature.
- [Troubleshooting](Troubleshooting) if `complete_datasignature` errors out
  or `statacons` seems to be signing the wrong thing.

---


