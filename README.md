# shen-erl

`shen-erl` is an Erlang/BEAM implementation of Shen. It boots the community
ShenOSKernel 43.7 release (the default) or 43.4, unmodified, including the
portable launcher and feature extensions shared by the other maintained Shen
ports. See [KERNEL.md](KERNEL.md) for exact provenance.

The project began as a fork of Sebastian Borrazas's original Erlang port and
retains that work as its foundation. This repository independently maintains
the current runtime, compiler integration, launcher, and Shen compatibility.

## Building

Building requires Erlang/OTP 27 or newer, a C compiler, `curl`, `tar`, and
`shasum`:

```sh
make
```

The build downloads the checksum-pinned kernel archive (or uses
`SHEN_KERNEL_ARCHIVE=/path/to/ShenOSKernel-<version>.tar.gz`), compiles the
KLambda modules to BEAM, and writes `bin/shen-erl`. The launcher locates its `ebin`
directory automatically; `SHEN_ERL_ROOTDIR` remains available as an override.

## Choosing a kernel

| `SHEN_KERNEL` | Kernel |
| --- | --- |
| `43.7` (default) | ShenOSKernel 43.7 |
| `43.4` | ShenOSKernel 43.4 |

```sh
make                      # 43.7
make SHEN_KERNEL=43.4     # or: SHEN_KERNEL=43.4 make
```

The kernel is compiled into `ebin/`, so `SHEN_KERNEL` is a build variable only:
setting it when running `bin/shen-erl` has no effect, and `(version)` reports
the kernel the build used. Each `make` rebuilds the kernel modules for the
selected version, so pass the same value to `make ct` and `make shen-tests`
(without it they rebuild with the default). An unknown version stops the build
and lists the supported ones.

To add a kernel release:

1. Add `kernels/<version>/pin.mk` with the SHA-256 of
   `ShenOSKernel-<version>.tar.gz`. This is the list of supported versions.
2. Diff its `klambda/` against the previous release, and update the module list
   in the `Makefile` and `src/shen_erl_kl_compiler.erl`, and any override in
   `src/shen_erl_kl_overrides.erl`, as the diff requires.
3. Set `DEFAULT_KERNEL` in the `Makefile` (and the fallback in
   `test/shen_erl_interop_SUITE.erl`) if it becomes the default, then run
   `make ct` and `make shen-tests` for every supported version.

## Running

The launcher follows the standard Shen command line shared by the maintained
ports:

```sh
bin/shen-erl --version
bin/shen-erl eval -e '(+ 2 3)'
bin/shen-erl script program.shen
bin/shen-erl                 # REPL; EOF exits cleanly
```

Run `bin/shen-erl --help` for the complete launcher help.

## Erlang interop

Shen code can call Erlang directly:

```shen
(erl.apply string uppercase ["abc"])        \\ "ABC"
(erl.apply file read_file ["missing"])      \\ [error enoent]
(erl.send (erl.apply erlang self []) [ping "x"])
(erl.receive 1000)                          \\ [ping "x"], or timeout
```

| Function | Arity | Meaning |
| --- | --- | --- |
| `(erl.apply Mod Fun Args)` | 3 | `Mod:Fun(Args...)`; `Mod` and `Fun` are symbols |
| `(erl.send Dest Msg)` | 2 | `Dest ! Msg`; returns `Msg` |
| `(erl.receive Timeout)` | 1 | next message, waiting up to `Timeout` ms (or `infinity`); `timeout` if none |
| `(erl.tuple [X ...])` | 1 | an Erlang tuple, for APIs that take one |

These are ordinary Shen functions, so they work with partial application and
`fn`. Values are converted at the boundary:

- **Shen to Erlang:** strings become UTF-8 binaries, and lists become lists.
  Numbers, symbols (atoms) and booleans pass through unchanged. For an API
  that needs a charlist, pass a list of code points, e.g.
  `(map (function string->n) (explode S))`.
- **Erlang to Shen:** UTF-8 binaries become strings, and other binaries become
  byte lists. Lists become lists. Tuples become lists (`{ok, X}` becomes
  `[ok X]`), so this direction loses the tuple type. Maps, pids, references
  and funs stay opaque. You can pass them back to Erlang.

An Erlang exception inside `erl.apply` becomes an ordinary Shen error, which
`trap-error` can catch. The functions have no type signatures, because their
results are untyped. Under `(tc +)`, `declare` the specific uses you need.

## JSON

`json.parse` and `json.stringify` use OTP's `json` module. Parsed JSON is
ordinary Shen data:

| JSON | Shen |
| --- | --- |
| object | `[json.object [Key \| Value] ...]`: string keys, in document order |
| array | list |
| string | string |
| number | number (integers stay integers) |
| `true` / `false` | `true` / `false` |
| `null` | the symbol `null` |

The `json.object` tag keeps `{}` distinct from `[]`, and it keeps an object
distinct from an array of pairs. `json.stringify` accepts the same
representation. It also accepts symbols as object keys, and it encodes symbols
other than `null`, `true` and `false` as strings. Its output is compact
JSON. Invalid input raises a Shen error.

```shen
(json.parse "[1, 2.5, null]")                    \\ [1 2.5 null]
(json.stringify [json.object [name | "shen"]])   \\ "{\"name\":\"shen\"}"
(json.get Obj "key")                             \\ value, or an error if missing
(json.get Array 0)                               \\ elements are counted from 0
(json.object? X)
```

### ShenScript compatibility

`(js.get Obj Key)` and `(js.truthy? X)` are provided for specs written
against ShenScript's JSON interop. `js.get` works like `json.get`, but it
returns the symbol `undefined` for a missing key or index.
`js.truthy?` follows JavaScript truthiness: `false`, `null`, `undefined`, `0`
and `""` are falsy. Everything else is truthy, including empty arrays and
objects.

## Erlang tests

Erlang tests can be run locally with `make ct`, or through Docker:

```sh
make docker-test
# also run dialyzer
make docker-dialyze
```

## Shen tests

```sh
make shen-tests
```

This runs the kernel test suite shipped with the selected release
(`make shen-tests SHEN_KERNEL=43.4` for 43.4).

## Optional Nix environment

Nix is optional; the normal shen-erl build and launcher commands continue to work
with tools installed by any method. For a pinned development toolchain:

```sh
nix develop
```

The flake also exports `packages.toolchain` for composition by
[Bifrost](https://github.com/pyrex41/bifrost):

```sh
nix shell .#toolchain
```

If direnv is installed, `direnv allow` opts this checkout into the same dev
shell automatically. Nothing activates until that explicit authorization, and
Nix is never required at runtime.

## Reviewing a kernel with Bifrost

Run these optional maintainer commands from the repository root with the
standard Bifrost CLI, shen-compose 0.4.0, and two verified upstream source
trees. Set PREVIOUS to the baseline (for example 43.7) and CANDIDATE
to the new release. No kernel version is encoded in the profile.

```sh
bifrost kernel review --previous "$PREVIOUS" --kernel "$CANDIDATE" .
out=$(mktemp -d)
bifrost kernel compose --kernel "$CANDIDATE" --out "$out" .
bifrost kernel check --kernel "$CANDIDATE" --out "$out" .
```

The [upgrade layer](port/bifrost/upgrade.shen)
anchors checks to **symbol?**, **boolean?**, **integer?**.
Compare these predicates with `src/shen_erl_kl_overrides.erl`. Review flagged definitions before accepting an upgrade.
The generated `$out/shen-erl/sys.shen` contains only the added checks.
Load it in a fresh session of the rebuilt port and require a successful exit and
`BIFROST-PASS shen-erl` followed by the expected runtime version.
To enforce both checks automatically, add `--runner ./shen --runner-arg script`
before the final dot in the check command for a launcher using `shen script FILE`.
Adjust the executable and arguments to match your launcher.
Composition alone does not switch the bundled kernel or certify the port.

## Bifrost upgrade adapter

Use a clean committed checkout and a Bifrost CLI with `kernel upgrade`.
The [adapter](bifrost-upgrade.json) runs in a separate clone.
Use the normal Erlang build environment. The new pin references the verified archive. The build compiles it to BEAM and runs make shen-tests.

Set VERSION and SHA256 from the trusted upstream release. Commit values are
full upstream Git IDs. Suite counts are reviewed totals for the selected
release. SHEN_SUITE_COUNTS is a quoted pair of kernel and extension counts.

```sh
bifrost kernel upgrade "$VERSION" --sha256 "$SHA256" --execute \
  --out "$(mktemp -d)/candidate" .
```

Inspect the staged diff under the reported clone path. Only add `--pr`
when the local Git and gh accounts should publish the passing change.
