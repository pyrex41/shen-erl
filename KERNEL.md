# Kernel provenance

`shen-erl` supports two community **ShenOSKernel** releases from
[`Shen-Language/shen-sources`](https://github.com/Shen-Language/shen-sources),
each used wholesale and unmodified: **43.7** (the default) and **43.4**. Select
one at build time with `SHEN_KERNEL=<version>` (see the README).

## Where the build gets it

`scripts/fetch-kernel.sh` (driven by the `Makefile`) downloads the release
asset `ShenOSKernel-<version>.tar.gz` and verifies it against the checksum in
`kernels/<version>/pin.mk` before unpacking anything:

| Version | Tag | Commit | Asset SHA-256 |
| --- | --- | --- | --- |
| 43.7 | `shen-43.7` (tag object `4112f674`) | `7b1d1305a4acab575cffda344c6048b14b0e37c7` | `55911dd95b719aa0eaeff8fbd926fcbbb9cfafab04dc01f6e283750b9461e487` |
| 43.4 | `shen-43.4` (tag object `40fd3358`) | `f34b307b490880eedcfe1f5e5d3cc24ca3d2602e` | `15e7972e6bf0cd65d37c2eba85750b8839d2dbadda41027eae0c88e5017a2756` |

The assets are at
`https://github.com/Shen-Language/shen-sources/releases/download/shen-<version>/ShenOSKernel-<version>.tar.gz`.

To build offline, point `SHEN_KERNEL_ARCHIVE` at a local copy of the selected
version's tarball:

```sh
SHEN_KERNEL_ARCHIVE=/path/to/ShenOSKernel-43.7.tar.gz make
```

The local archive must match that version's SHA-256. If the download or the
local archive fails the checksum, the build stops.

## Lineage

`shen-erl` moved from ShenOSKernel 43.2 to 43.4, and then added 43.7 beside it.

Between 43.4 and 43.7 the change that touches a port override is in `dict.kl`:
the new `shen.dict-index` changes which bucket a key goes in. The port replaces
`dict.kl`'s `shen.dict->`, `shen.<-dict` and `shen.dict-rm` with ETS-backed
versions, and nothing outside `dict.kl` uses the bucket functions, so both
kernels share the same overrides. Dictionary iteration order is the ETS table's
on both. The other changes (macro expansion, and the namespaces and
programmable-pattern-matching extensions, which are compiled but not booted)
need no port code.

What matters to this port on both kernels:

- Every `.kl` file contains only `defun`s. `init.kl` defines
  `shen.initialise`, which builds the global environment. Boot loads all
  modules, then calls `(shen.initialise)`, registers the port's own
  functions, and initialises the features and expand-dynamic extensions
  (`shen_erl_kl_compiler:load_funs/0`).
- Properties live in a `dict.kl` dictionary held in `*property-vector*`.
  Arities and lambda forms are the `arity` and `shen.lambda-form` properties;
  there is no `shen.*lambdatable*`. Port functions (`erl.*`, `json.*`,
  `js.*`) are registered there so that `fn`, `arity` and partial application
  see them. The dictionary primitives are overridden by ETS-backed versions in
  `shen_erl_kl_overrides`.
- Public 43.1 character stream functions are exported with callable metadata.
  This port remains byte-oriented, so `char-stream?` returns `false` and the
  public character operations report a catchable unsupported-stream error;
  `read-byte` and `write-byte` retain the port's existing behavior.
- The REPL entry point is `shen.repl`. Standard input returns -1 at EOF, so
  a final line without a trailing newline is still read. The REPL loop is in
  Erlang (`shen_erl_kl_compiler:repl_loop/0`) and, like Shen/JIT, only its own
  read treats EOF on the first byte of a line as the end of the session
  (it prints a newline and exits 0). A program evaluated at the REPL that
  reads standard input sees ordinary EOF: `read-byte` returns -1, and `read`
  and `lineread` raise `error: empty stream`.

The port does not override `macroexpand`, `shen.macroexpand-h`, the reader or
`shen.try-parse`, so the 42.1 source-form handler changes need no port code.

## What is built

`kl/<version>/` receives these files from `klambda/`:

- The kernel proper: `core`, `declarations`, `dict`, `init`, `load`,
  `macros`, `prolog`, `reader`, `sequent`, `sys`, `t-star`, `toplevel`,
  `track`, `types`, `writer`, `yacc`.
- Booted extensions: `extension-features`, `extension-expand-dynamic`,
  `extension-launcher`.
- Compiled but not booted: `extension-namespaces`,
  `extension-programmable-pattern-matching`, `extension-type-annotations`.

The precompiled standard library (`klambda/stlib.kl`) is not built or booted.
Running `stlib.initialise` on every launch would add about three seconds to
start-up on BEAM. shen-scheme 0.50 does boot it, so StLib functions such as
`expt` (and 43.7's `read-data` and `eval-data`) are undefined here, and StLib's
names (for example `g`) are not protected as system functions.

`make shen-tests` copies the selected release's `tests/` directory to
`test/shen` and runs its `runme.shen`.
