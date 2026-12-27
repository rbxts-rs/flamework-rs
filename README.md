# flamework-rs

Flamework's TypeScript transformer (v2, `@flamework-experimental/transformer`) ported to Rust, as a plugin compiled into
[rbxts-rs](#dependencies) (roblox-ts in Rust, on tsrs), plus `rbxtsc-fw`: the `rbxtsc` command line with Flamework
compiled in, the binary a Flamework project builds with.

- `crates/flamework_rs`: the plugin (ids, decorators and metadata, user macros and intrinsics, guards, the serializer,
  components, `flamework.build`, the include JSON) and the byte-exact libraries its output depends on.
- `crates/rbxtsc_fw`: the `rbxtsc-fw` binary. It takes roblox-ts's `build` arguments and returns its exit codes;
  Flamework is on for a project whose tsconfig lists `@flamework-experimental/transformer` in
  `compilerOptions.plugins`.

**Status:** a personal port, provided as is; fork it if it is useful to you. Every part of the TS transformer is ported,
networking included. It follows TypeScript 7.1 (through tsrs) and its own build order rather than reproducing the TS
transformer's output: what a build does at run time (evaluation order, what is reflected, what guards accept) is the TS
transformer's, except for the items marked On purpose below, while generated text, the order of some artefacts and
property order (TypeScript 7.1's, which can reach a serializer's field order and layout) differ, see
[Differences from the TS transformer](#differences-from-the-ts-transformer).

**Performance** (0.1.4, Windows x64 desktop, medians): a clean build of a real 656-file Flamework project takes 1.15 s
against 27.9 s for stock roblox-ts with the TS transformer, with a peak memory of 282 MiB against 1390 MiB; a watch
rebuild after an edit to its most-imported file takes 0.67 s against 13.2 s. Every release's tables are in rbxts-rs's
[bench/RESULTS.md](https://github.com/rbxts-rs/rbxts-rs/blob/main/bench/RESULTS.md#per-release).

**Starting a new project:** [rbxts-rs/flamework-template](https://github.com/rbxts-rs/flamework-template), a minimal
game on Flamework v2 and rbxts-rs. Its `compiler/` folder runs `rbxtsc-fw` on each platform:
- **Windows x64:** it downloads the release's prebuilt binary.
- **Linux and macOS (x64 and arm64):** releases have no prebuilt binary for them, so it builds `rbxtsc-fw` from source
  with Rust (`RBXTSC_BUILD=1`, or `node compiler/rbxtsc.mjs --build`), a few minutes once per compiler version. That
  needs rustup, a C and C++ compiler, and CMake on Linux and macOS (the template's `compiler/README.md`, "Building with
  Rust").
- **Checked so far:** on Linux x64, a clean container with only those installed builds the template's compiler from
  source and then the project, with output identical to Windows. macOS (x64 and arm64) is cross-compiled and linked
  here; the macOS builds have not been run on a Mac yet.

**Licence:** MIT (`LICENSE`). Parts are ports of Flamework, hashids, uuid, glob, minimatch and brace-expansion; their
notices are in `THIRD-PARTY-NOTICES.md`.

## Dependencies

rbxts-rs (the compiler and its plugin API, `rbxts_plugin`) and tsrs are git dependencies in the root `Cargo.toml`:
rbxts-rs pinned by its release tag (`tag = "v0.1.8"`), as a project's `compiler/` pins `rbxts_cli`, so the lock's
source strings match that `compiler/`'s lock; tsrs by rev. The tsrs URL and rev must be exactly the ones rbxts-rs's own
`Cargo.toml` names at the pinned rbxts-rs tag: Cargo does not enforce one copy of a git dependency, so a mismatch
builds a second tsrs and fails only later, with E0308 on a tsrs type. `bash tools/check-deps.sh` fails when any
`tsrs_*` or `rbxts_*` crate is in the graph twice; run it after changing a dependency, a `[patch]` or `Cargo.lock`.
`Cargo.lock` started as a copy of rbxts-rs's.

`DESIGN §n` in the code and docs refers to rbxts-rs's `docs/design.md`.

## Build and test

The toolchain comes from `rust-toolchain.toml`. Dev builds are optimised (a debug checker is unusably slow).

```sh
cargo build --locked
cargo test --locked
bash tools/check-deps.sh
```

The end-to-end tests (`e2e`, `guards_e2e`, `macros`, `macros_env`, `serializer_e2e`) build fixtures with the real
compiler. They need the built Flamework v2 packages (a checkout of its monorepo with `packages/core/out` built:
`FLAMEWORK_RS_MONOREPO`) and the `@rbxts` packages `compiler-types`, `t` and `types` (a `node_modules/@rbxts` folder:
`FLAMEWORK_RS_RBXTS`; its `compiler-types` must declare `Iterable` with TypeScript 7's three type parameters, and its
`types` must have the `vector` library). Without them they are skipped, saying so; so is the unit test that checks the
embedded JSON schemas against the transformer's (`FLAMEWORK_RS_MONOREPO`). To set both for every `cargo test` on one
machine, put them in an uncommitted `.cargo/config.toml` (git-ignored):

```toml
[env]
FLAMEWORK_RS_MONOREPO = "<monorepo>"
FLAMEWORK_RS_RBXTS = "<project>/node_modules/@rbxts"
```

`diagnostics` is the TS transformer tests' failure assertions as one table (`tests/diagnostics/cases.json`, built on
the TS tests' own fixture in `tests/diagnostics/fixture`): each case's build must fail with the TS transformer's
message. The file says how a case is written, marked or left to another test.

## Releases

A release is a git tag `v<version>` with a Windows x64 zip of `rbxtsc-fw.exe` on
[GitHub Releases](https://github.com/rbxts-rs/flamework-rs/releases); on other platforms, build the tag with Cargo
([Install](#install)). Versions are exact, never ranges. A project made from the Flamework template installs nothing by
hand: the template carries a per-project `compiler/` (rbxts-rs's per-project compiler, with Flamework compiled in)
whose launcher downloads the release binary, or builds it.

**0.1.6** pairs with `@flamework-experimental` 2.0.0-beta.1 and is built on rbxts-rs v0.1.8 (tsrs 7.1.0, TypeScript 7.1.2). Every
`@flamework-experimental` package must be that exact version: `rbxtsc-fw` refuses packages built by another Flamework
version.

## Install

Outside a project's `compiler/`, `rbxtsc-fw` is installed with Cargo from a release tag, one folder per version
(`<tools>` is any folder of yours):

```sh
cargo +1.100.0 install --locked --git https://github.com/rbxts-rs/flamework-rs --tag v0.1.6 rbxtsc_fw --root <tools>/fw-0.1.6
```

`--rev <commit>` instead of `--tag` builds an unreleased commit. `--locked` makes Cargo use the repository's
`Cargo.lock`; without it, `cargo install` ignores the lock and resolves the dependencies again. `cargo install --git`
builds with the toolchain of the folder it runs in, not the tag's `rust-toolchain.toml`: with an older default
toolchain, name the tag's (`cargo +1.100.0 install ...`). `cargo install` builds with the release profile (fat LTO, one
codegen unit), so it builds slowly.

That gives `<tools>/fw-0.1.6/bin/rbxtsc-fw` (`.exe` on Windows); its `--build-info` ends with
`flamework-rs-version: 0.1.6`. The plain compiler from rbxts-rs (no Flamework) goes in a folder of its own the same way,
for example `<tools>/rbxtsc-0.1.8/`.

- **A project** points its `package.json` build script at the folder of the release that pairs with its
  `@flamework-experimental/*` version (`"build": "<tools>/fw-0.1.6/bin/rbxtsc-fw build"`).
- **Upgrading** is changing that path and the npm packages together, to the folder of the new release.
- **Cleaning up** an old version is deleting its folder, or `cargo uninstall rbxtsc_fw --root <dir>`.
- **Where the build goes:** `cargo install` builds in a temporary target directory, removed afterwards, unless
  `CARGO_TARGET_DIR` is set. A build in a checkout goes to `target/` (or `--target-dir`, or `[build] target-dir` in
  `.cargo/config.toml`), which `cargo clean` removes. Cargo's git and registry caches under `~/.cargo` (`git`,
  `registry`) are safe to delete; they are downloaded again when needed.
- The dev profile is optimised (`opt-level = 3`), so a checkout's `cargo build` gives a usable compiler too.

## Developing against a local rbxts-rs

To build against a local rbxts-rs checkout instead of the pinned tag, override the git source with path dependencies
in an uncommitted `.cargo/config.toml` (git-ignored), one line per rbxts-rs crate in `Cargo.lock`:

```toml
[patch."https://github.com/rbxts-rs/rbxts-rs"]
rbxts_cli = { path = "<rbxts-rs>/crates/rbxts_cli" }
rbxts_luau = { path = "<rbxts-rs>/crates/rbxts_luau" }
rbxts_luau_check = { path = "<rbxts-rs>/crates/rbxts_luau_check" }
rbxts_plugin = { path = "<rbxts-rs>/crates/rbxts_plugin" }
rbxts_project = { path = "<rbxts-rs>/crates/rbxts_project" }
rbxts_transform = { path = "<rbxts-rs>/crates/rbxts_transform" }
```

After adding it, run `cargo update -p rbxts_cli -p rbxts_luau -p rbxts_luau_check -p rbxts_plugin -p rbxts_project -p
rbxts_transform`: without that, if the checkout's crate versions differ from the locked ones, Cargo prints "patch was
not used" and silently builds the pinned rbxts-rs. Either way, check that `rbxtsc-fw --build-info` names the local
checkout's commit. While the patch is on, Cargo rewrites `Cargo.lock` for the path sources, so `--locked` fails: build
without it, and restore `Cargo.lock` (`git checkout Cargo.lock`) when you remove the patch. The local checkout must name
the same tsrs as this workspace (`tools/check-deps.sh`). When the change is released in rbxts-rs, move the tag in
`Cargo.toml` to that release and update the lock with `cargo update -p rbxts_plugin` (which moves every crate of that
source); every other entry stays as rbxts-rs's own lock has it at that tag.

## Comparing with the TS transformer

The TS transformer's output (TypeScript 5 roblox-ts with Flamework's TS transformer) stays as a test oracle, not a
target: `tools/parity.cjs` and `tools/compare.cjs --normalize` show what a change touched, and every remaining
difference should be one of the [Differences from the TS transformer](#differences-from-the-ts-transformer).
`tools/parity.cjs` builds a whole project with `rbxtsc-fw` and compares the output, file by file and byte for byte,
with a reference build of the same project:

```sh
node tools/parity.cjs <rbxtsc-fw exe> <project dir> <reference out dir> <work dir> [--report FILE] [--diff N] [--save-out DIR]
```

It copies the project into the work dir (without its `out`, `include` and build infos; links are kept as junctions),
builds it, and prints `build exit N` and `identical A, differing B, only ours C, only ref D` (`tools/compare.cjs`, also
usable on its own). The options are described at the top of `tools/parity.cjs`.

With `--normalize` (both tools), Luau files are compared with their generated locals renamed to canonical names
(`tools/normalize.cjs`, also usable on its own: `node tools/normalize.cjs <file.luau> [<source.ts>]`). The generated
locals are named differently from the TS transformer's (Differences), so this is the comparison to make against its
reference; it also checks that a change touched generated names only. What is renamed: a name the file declares
(`local`, a `for` variable, a parameter, `local function`) that is not an identifier of the file's source
(`parity.cjs` finds the sources under the project's `src`, `--src` to change it; `compare.cjs` takes `--src DIR`),
wherever it stands as a name. The compiler never names a generated local after an identifier of the source, so the
user's own locals keep their names. Keywords, field names, table constructors' keys, `self`, globals (names the file
never declares, such as `Vector3`), strings and comments stay as written. A renamed name becomes `<class>#<n>`: its
class is its name without a trailing number (`buf_2` is `buf`), and `n` counts the class's renamed names in the order
they first occur in the file; a renamed `_`-class name (`_`, `_1`, …) that is only declared, never used, becomes `_#`.
Two files normalise alike exactly when one is the other with renamed names consistently swapped within their classes
(and never-used `_`-class names swapped freely): a changed constant, a different order, a global, a renamed user
local, or a use that reads another local still differs. The whole file is one scope, which is stricter than Luau's.
Without a source (`compare.cjs` without `--src`, a file no source maps to), every declared name is renamed, so a
user's local renamed consistently goes unnoticed.

## Wire identity

`tools/wirediff` checks that two builds put the same bytes on the wire, on behaviour rather than on the Luau text: a
`wire-harvest` build (`cargo build -p rbxtsc_fw --features wire-harvest`, with `FLAMEWORK_RS_WIRE_DIR` set) writes every
serializer, network decoder and packed call site as a standalone Luau module, and
`node tools/wirediff/wirediff.cjs <old harvest> <new harvest>` runs both builds' modules on Lune with the same seeded
values (`tools/wirediff/README.md`).

## Differences from the TS transformer

flamework-rs's output differs from the TS transformer's (TypeScript 5) in the ways below. Unless an item says
otherwise, only the generated text or an artefact's order differs, not what the build does.

Text and order:

- **The names of Flamework's generated locals** (`buf`, `value_2`, a guard's `v_Tree`, …): each is named when it is
  built, as the compiler approves it (never a name the file uses), so the numbers after a name differ from the TS
  printer's. `--normalize` (above) hides these names and nothing else.
- **The Luau of serializers and packed network calls** (`createSerializer`, the network decoders, a packed send's or
  callback's packing): flamework-rs builds it as Luau directly, where the TS transformer built TypeScript for roblox-ts
  to compile, so the text is flamework-rs's own: no roblox-ts macro comments or temporaries (a set's size is counted
  into its own local), no copies of parameters, 1-based indexes written as such, fewer parentheses. The wire format,
  the checks and their messages are the same; `--normalize` does not hide this, so compare those files on behaviour
  ([Wire identity](#wire-identity)).
- **Where a file keeps its slots** (a serializer's guards, literal lists and indexes and enum tables, and the dedup
  guards of `createGuard` calls in the main chunk): in locals ahead of the top-level statement, which the compiler
  moves into one table (`_spill.guard`) when the main chunk would pass Luau's 200 locals. The TS transformer kept 16
  of them in locals and the rest in fields of the file's table (`codec.guard_1`), and put the main chunk's dedup
  guards past 16 in a function with their guard.
- **The order things are recorded in within a file:** a file's new ids (`flamework.build`'s `identifiers` and the
  counters of `short` / `tiny` / `obfuscated` ids), its `Flamework.env` inputs and its glob and path uses (their entries
  in `flamework.build` and `include/flamework/globs.json`, and the order of the glob warnings; path warnings stay in
  source position order) follow the order the compiler's hooks run in (roblox-ts lowers a call chain from its innermost
  call, so a module's `.registerProvidersGlob` calls come in source order, and a class's metadata after its members),
  not the TS transformer's walk. Files still come in program order, so the output is the same for any checker count;
  `full` ids are paths and do not move, and a clean build's new salt changes `short` ids anyway.
- **Property order is TypeScript 7.1's** (`Cx::properties_of_type`): a class's or interface's own members first, as
  declared, then each base's, in the order of the `extends` clause, as that base lists them; keys without a declaration
  (a `Record` over literal keys: `Record<"b" | "a", V>` is `a, b`) go by name. In a guard, `Pick<T, K>`, `Omit` and
  `Partial<T>` follow the position of `T`'s declarations; in a serializer, `Partial<T>` and `Readonly<T>` keep `T`'s order,
  and `Pick` and `Omit` go by key.
  The TS transformer has TypeScript 5's order (its checker's, which for mapped keys follows the order it first made
  their literal types and shifts with unrelated edits). So the key order of guards (`t.interface`, a component's
  `attributes` guard) and the order of a macro type's `getFields` differ, checking and listing the same keys; and for
  some type shapes (interfaces extending others, redeclared members, spreads, object rests, late-bound keys) so do a
  serializer's field order and its layout hash, so a buffer written by one compiler's build is not read by the other's.
  A TypeScript 7.1 quirk: a `Record` over a numeric enum lists its keys in code-unit order (`1, 10, 2`). Up to 0.1.5
  (TypeScript 7.1.0-beta), inherited members were sorted by their position in their files instead, so a type that
  extends one with a base of its own, or several, can have another layout than there. A component's `links` and
  `instanceShape` children, and the attributes of a component whose attributes type is a union, can be listed in
  another order too, with the same entries.
- **Guard text of a union** (`t.union(...)`, a literal union): the members are listed in the order TypeScript 7 gives
  a union's constituents.
- **The order of a class's hoisted serializer helpers** (the codecs, `createSerializer` locals and helpers that the
  members of one class hoist), and the order in which its networking calls claim the locals they may leave ahead of
  their statements: they follow roblox-ts's compile order of the members (instance properties, constructor, methods, statics), not source
  order. Each helper is still defined before the code that uses it.
- **The order of a network's members.** The keys of a mapped type over `keyof T` (`incomingIds`, `outgoingIds`,
  `namespaceIds`, and the decoders built for them) are listed by a key of each, where the TS transformer lists them in
  the order its checker first made their literal types. Remotes are matched by name, so a server and a client built
  by the two compilers work together.
- **Which serializer functions are built one field at a time** (each field's code in a `do` block, a running size):
  flamework-rs decides on Luau's own counts (the function's exact locals, and its registers from Luau's compiler at
  the levels the load check uses), keeping 20 of each to spare, and refuses a type only when neither form fits Luau at
  all; the TS transformer estimated roblox-ts's output and built compactly past 150 locals or 200 registers. So a
  function of roughly 150 to 180 locals is built plainly here. A send's packing is fitted the same way among the
  locals live where it lands, as the compiler counts them. The wire format is the same.
- **Where a send's packing goes.** A send that is a whole statement (`events.alpha.fire(x)`) goes in a `do` block
  with its packing, which ends the packing's locals with the statement; a returned send's packing goes ahead of its
  `return`, which ends its block. A send elsewhere in a statement (`const p = fns.add.invoke(x)`) has its packing
  ahead of the statement while it leaves at most 8 locals there (64 a function or the main chunk, and 180 live in all),
  else in a function called where the call is. The TS transformer puts every packing ahead of its statement while a
  budget of Flamework's locals (64 a function, 16 a file) has room and, past that, an expression or return statement
  in a block with it (any other send in a function).
- **A send in a `for` loop's incrementor** (`for (let i = 0; i < n; events.alpha.fire(i), i++)`): the packing is not
  seen as a closure, so the loop has no per-iteration copies of `i`. The function is called where it is made, so
  nothing can see the difference.
- **A comment at the end of a file** (after its last statement) is kept; the TS transformer drops it.

Order that depends on symbol ids (can reach a serializer's layout): a union that no written type orders (`Box<A | B>`
reaching `value: T`) orders its members by a text of each type, and an object's text spells a unique-symbol key with
the symbol's id (`__@sym@12`). Two keys whose texts agree up to the id (two unique symbols with the same name from
different modules, or a user key `"__@zeta@1"` against a real `[zeta]`) are ordered by ids that differ between the
compilers (and, in the TS transformer, with unrelated edits); give such unions a written order (a type alias of the
union) instead.

Diagnostics: with `noSemanticDiagnostics: true`, a file with both type errors and Flamework errors reports the type
errors, where the TS transformer reports the Flamework error. The build fails either way.

On purpose:

- **A packed send through `?.`** (`maybe?.alpha.fire(x)`, `box.ev?.alpha.fire(x)`, `fns?.add.invoke(x)`,
  `fns?.ask.setCallback(f)`): packed inside the compiler's nil check, so each operand ahead of a `?.` is read once,
  before the arguments, and the send goes through the values read, as JavaScript evaluates it. The TS transformer
  checks the operands, evaluates the arguments and packs, then reads the chain again for the send: an argument that
  clears an operand (`box.ev?.alpha.fire(f())` where `f` sets `box.ev = undefined`) makes its send fail, one that
  replaces it sends through the new value. A send followed by more of its chain
  (`maybe?.fns.add.invoke(x).andThen(f)`) runs the rest of the chain only when `maybe` is defined; the TS
  transformer's output fails its own type check there (TS2532). As outside a chain (and as the TS transformer), the
  members after the last `?.` (`.alpha` above) are read after the arguments when the target is plain reads (one with
  a call or a computed key in it is bound before them).
- **A file-level declaration named `Map`, `Set`, `Array`, `typeOf` or `typeIs`** (`class Map`, `function typeIs`)
  in a file with a serializer: it builds. The TS transformer refuses it, because the TypeScript it generated named
  those globals (`new Map()`, `new Set()`, `new Array(n)`, `typeOf(value)`, `typeIs(value, "number")`);
  flamework-rs's Luau never does (a map or set is read into `{}`, an array into `table.create(n)`, a type check calls
  Luau's `type` or `typeof`).
- **Obfuscated keys through an optional chain** (`maybe?.alpha.fire(x)` with `transformer.obfuscation`): the member
  name is obfuscated as outside a chain. The TS transformer leaves it as written there, so its send reaches no remote.
- **`middleware` written as a shorthand property, a method or an accessor** (`createServer({ middleware })`): a build
  error, as for any value that is not an object literal (the TS transformer fails an internal assertion).
- **A package's `flamework.build` is looked for only in the package's directory** (beside the `package.json` of the
  program's files), not in every directory up to four above each file. Every look is a build input the watcher
  watches, so a package installed and imported while watching is read on that rebuild. A `flamework.build` in a
  package's subfolder is not read: that package's ids fall back to unprefixed path ids (`@scope/name:out/...`).

Refused, where the TS transformer builds:

- **Spreading a map, an iterable function or a generator into a packed call's arguments** (`events.list.fire(...map)`):
  arrays, tuples, strings and sets are spread as roblox-ts spreads them; the rest is a build error. Spread the values
  into an array first (`[...map]`).
- **An inlined or rewritten macro call followed by more of its optional chain** (`maybe?.inlined<T>().size()`).
