# Changelog

All notable changes to the LicketySync app are recorded here. Each entry says
what changed and why.

## Unreleased

- CI: until 1.0, CI on `main` runs once a day instead of on every push, since many pushes a day would each start the whole set of jobs: `checks.yml` at 06:13 UTC, `android.yml` at 06:37 and `ios.yml` at 07:11, each also by hand. Pull requests still run the checks and the Android build, but not the iOS one, whose macOS runners are few. The cost: a break that only CI finds can sit on `main` for up to a day, and one in the iOS build shows only after a pull request is merged. A `REDUCED-CI` comment in each workflow says what to restore before 1.0.
- Dependencies and pins: the weekly refresh of 2026-12-24: every pin at its newest release published before 2026-12-17, as in core's; what is held back or left is listed. `CORE_REV` does not move.
  - `rustls` 0.23.47 to 0.23.49, by its default order of key-exchange groups, now offers secp384r1 second, before X25519, and a server takes a post-quantum group whenever the dialer lists one, whatever the dialer's order. The core crates at `CORE_REV` were tested with 0.23.47; core's tests of 0.23.49 came with its own refresh (core `d5b83a6`).
  - `block-buffer` 0.12.2 fixes GHSA-5pq6-3fh2-3h7f (low): `get_pos` could be called from outside the crate on an uninitialised block. `cookie` 0.18.4 no longer lets a path or domain that is set add cookie attributes, nor a name count as `__Host-` or `__Secure-` that only decoding or trimming made so.
  - `aws-lc-rs` 1.20.0 and `aws-lc-sys` 0.48.0 (AWS-LC 5.12.0 to 5.16.0), which wipe copies of key material; `fs_extra` leaves with them. `serde`, `serde_core` and `serde_derive` 1.0.230, past the yanked 1.0.229 (the derive builds on `syn` 3), and `tokio` 1.54.2; `mobile/Cargo.toml` asks for both.
  - The rest of `Cargo.lock`: `autocfg` 1.5.2, `cc` 1.14.0, `combine` 4.6.10, `cpufeatures` 0.3.2, `ctor` 1.0.15 with `link-section` 0.19.5, `ctutils` 0.4.9, `erased-serde` 0.4.12, `find-msvc-tools` 0.1.18, `getrandom` 0.4.4, `hashlink` 0.12.3, `hybrid-array` 0.4.16, `hyper` 1.13.1, `hyper-util` 0.1.22, `indexmap` 2.15.0, `jobserver` 0.1.36, `memchr` 2.8.4, `mio` 1.2.6, `polling` 3.12.0, `r-efi` 7.2.0, `rand` 0.10.5, `rustc-hash` 2.1.5, `siphasher` 1.0.5, `socket2` 0.6.7, `sync_wrapper` 1.0.3 and `tracing` 0.1.45 with its core and attributes; never built for the phones: `chrono` 0.4.46, the `jiff` 1.1.1 crates, `unicode-segmentation` 1.14.0, `version-compare` 0.2.2, `zlib-rs` 0.6.10, and, new beneath `polling` and `dirs-sys` on Windows, `windows-sys` and `windows-link` 0.101.0.
  - CI actions, pinned by commit: gradle/actions `v6.5.0`, taiki-e/install-action `v2.91.3` and dtolnay/rust-toolchain's current `v1`. The Gradle wrapper 9.9.3 to 9.9.4, with the distribution's SHA-256 from services.gradle.org; the wrapper jar is unchanged. `ci/pins.env`: cargo-deny 0.22.3, cargo-vet 0.10.5 and Semgrep 1.189.0 with its image's digest, at core's values, and XcodeGen 2.49.1 with its archive's SHA-256.
  - Held back as younger than 7 days: `async-io` 2.7.0, `block-buffer` 0.12.3, `cc` 1.15.0, `cipher` 0.5.3, `field-offset` 0.3.7, `libc` 0.2.192, `plist` 1.11.0, `rustix` 1.1.7, `smallvec` 1.16.7, `thiserror` 2.0.24, `tokio` 1.55.0, `toml_edit` 0.25.22 and `uuid` 1.30.0. Held for the reasons the refresh of 2026-12-09 gives, below: Tauri (now 2.13.1) with its command line, the libp2p crates and `wasm-bindgen`, and the Android Gradle plugin, Kotlin 2.5.0 and `androidx.lifecycle:lifecycle-process`, which need `gradle/verification-metadata.xml` recorded again.
  - cargo-vet: each moved crate's exemption moves with it, and its note says what the diff holds and whether it was read for this refresh or for core's. `aws-lc-sys`, `windows-sys` and the crates that are never built (`chrono`, the `jiff` crates, `zlib-rs`) moved without their diffs being read, and the notes of `hyper-util`, `r-efi` and `unicode-segmentation` name the parts not read. `cpufeatures`, `getrandom`, `sync_wrapper`, `tracing-core`, `unicode-segmentation` and `windows-link`, which imported audits covered at their old versions, get exemptions.
- Dependencies and pins: the app follows core's commit that gives `licketysync-net` its own yamux adapter. `CORE_REV` moves from `21cdad4` to `0a026ae`, and with it the core crates in `Cargo.lock`. `licketysync-net` now depends on `yamux` directly, so `libp2p-yamux` 0.48.0 leaves the lock and cargo-vet's exemptions (`yamux`'s stays, its note updated). No other crate's version or dependency edge moves.
- Dependencies and pins: the app follows core's refreshed commit and its tool pins. `CORE_REV` moves from `6beadae` to `21cdad4`, and with it the core crates in `Cargo.lock` (`licketysync-keys`, `-net`, `-protocol`, `-index` and `-engine`). Two changes in core move other crates: `licketysync-keys` now cuts chunks with the keyed chunker, whose PRF is AES-128, so `aes` 0.9.4 and `cpubits` 0.1.1 join the lock (`aes` 0.8.4 stays beneath Tauri's `aes-gcm`); and `licketysync-net` no longer turns on `libp2p-swarm`'s `macros` feature, so `libp2p-swarm-derive` 0.36.0 leaves it. No other crate's version or dependency edge moves.
  - `ci/pins.env`, at core's values: Rust 1.99.1 to 1.100.1, the nightly 2026-10-27 to 2026-12-02, cargo-deny 0.20.2 to 0.22.2, cargo-audit 0.22.2 to 0.23.0, cargo-machete 0.9.2 to 0.10.1, typos 1.51.1 to 1.53.0, Semgrep 1.182.0 to 1.188.0 with its image's new digest. cargo-vet, cargo-udeps, the NDK and Xcode are core's already. The workflows read every pin from `ci/pins.env`.
  - `deny.toml`: `unmaintained = "all"` and `unsound = "all"`, as in core: cargo-deny 0.22 narrowed unmaintained advisories to the workspace's direct dependencies, and unsound ones always defaulted to them, while an unmaintained or unsound crate deep in the graph is still ours to know about (TM-8). With it, glib 0.18's unsound iterator (RUSTSEC-2024-0429, beneath GTK, never built), which cargo-deny passed over, now matches the entry that already ignores it; no other advisory is found. `aes` may now be used by `licketysync-keys` (the chunker) as well as by `aes-gcm`, as core's `deny.toml` says.
  - cargo-vet: exemptions for `aes` 0.9.4 and `cpubits` 0.1.1, which the imported audits do not cover; `libp2p-swarm-derive`'s goes, and the notes of `cipher` 0.5.2 and `syn` 3.0.10 name their dependents as they now are.
- Dependencies and pins: the weekly refresh, every pin at its newest release published at least 7 days before 2026-12-09 (on or before 2026-12-02). `serde` 1.0.229, which `Cargo.lock` held, was yanked (its `serde_core` declared a lower minimum Rust than the `serde_derive` it builds), so `cargo deny` and the daily audit would have failed on it; the only later release, 1.0.230, is a day old, so `mobile/Cargo.toml` now asks for `serde` 1.0.228 and `Cargo.lock` holds `serde`, `serde_core` and `serde_derive` 1.0.228, the newest that qualifies (with it `serde_derive` builds on `syn` 2 again).
  - CI actions, pinned by commit: actions/setup-java `v6.2.0` to `v6.3.0` (`d1374f8ac74474200d16ef8ecee22c7ae7a51880`, 2026-11-14), whose Java problem matcher is now opt-in, so compiler annotations no longer appear on pull request diffs; taiki-e/install-action `v2.90.2` to `v2.90.12` (`43dc658ea8a4fa76c68a84c0acd17c34169b6e2a`, 2026-12-01). actions/checkout `v7.0.1`, gradle/actions `v6.4.1`, Swatinem/rust-cache `v2.9.3`, actions/upload-artifact `v7.0.2`, reactivecircus/android-emulator-runner `v2.38.0` and dtolnay/rust-toolchain's `v1` head are the newest.
  - The Gradle wrapper 9.9.0 to 9.9.3 (2026-11-27), with the distribution's SHA-256 from services.gradle.org; the wrapper jar is unchanged (9.9.0 and 9.9.3 publish the same jar checksum), and 9.9.3 still runs the `kotlin-dsl` plugin 6.7.13 that `gradle/verification-metadata.xml` records.
  - `ci/pins.env`: the Tauri command line 2.12.4 to 2.12.6 (2026-11-18), the newest of the 2.12 line the crates are on; Temurin's JDK 25.0.5+8 to 25.0.5.1+2 (2026-11-18); the emulator 37.2.13 (build 16740729) to 37.3.10 (build 16970787, the SDK repository's stable channel, its archive of 2026-11-19); XcodeGen 2.46.0 to 2.49.0 (2026-11-25), with the SHA-256 of its `xcodegen.zip` from the release. The NDK (r30, 30.0.16248370, on the runner image), the platform (37), the build tools (37.0.0) and the emulator's system image (android-37.0, revision 8) are the newest. `ci/test-check-pins.sh` copies the new JDK pin into its pinned-value case.
  - `Cargo.lock` (`cargo update`, then each release newer than the cutoff held at the newest that qualifies): `aws-lc-rs` 1.18.2 to 1.19.0 and `aws-lc-sys` 0.46.0 to 0.47.0 (AWS-LC 5.12.0), `rustls` 0.23.46 to 0.23.47, `rustls-webpki` 0.103.16 to 0.103.17, `rustls-pki-types` 1.15.1 to 1.16.0, `blake3` 1.8.7 to 1.8.9 (with `constant_time_eq` 0.4.2 to 0.6.2), `sha2` 0.11.1 to 0.11.3, `zeroize` 1.9.1 to 1.9.2, `ctutils` 0.4.6 to 0.4.8, `const-oid` 0.10.2 to 0.10.3, `rand` 0.10.3 to 0.10.4, `rand_pcg` 0.10.2 to 0.10.3, `hyper` 1.12.0 to 1.13.0, `http` 1.5.0 to 1.6.0, `bytes`, `mio`, `futures-lite`, `hashbrown`, `smallvec`, `arrayvec`, `itoa`, `log`, `anyhow`, `errno`, `byteorder`, `crc32fast`, `ipnet`, `walkdir`, `uuid`, `utf8_iter` 1.0.4 to 1.1.0 (with the new `utf_types` 1.0.0), the `regex` crates, `syn` 3.0.9 to 3.0.10, `serde_with` 3.24.0 to 3.25.0, the `toml` crates, `pin-project` 1.1.13 to 1.2.0, `prost` and `prost-derive` 0.14.4 to 0.14.6, `itertools` 0.14.0 to 0.15.0 (beneath `prost-derive`), `plist`, `ctor` 1.0.13 to 1.0.14 (with `link-section` 0.19.4, for UEFI only), `cc` 1.10.0 to 1.12.0 and `find-msvc-tools`; and, locked but never built, `android_system_properties`, `bumpalo` (whose 3.20.4 fixes GHSA-j7wg-xg3h-2pr6), `zlib-rs` and the `jiff` crates, now also the 1.x line that `serde_with` 3.25.0 names as a second optional dependency. Held at the newest release that qualifies, for being newer: `block-buffer` 0.12.1, `cc` 1.12.0, `combine` 4.6.9, `ctutils` 0.4.8, `find-msvc-tools` 0.1.16, `getrandom` 0.4.3, `hashlink` 0.12.2, `hybrid-array` 0.4.15, `hyper` 1.13.0, `hyper-util` 0.1.21, the `jiff` 1.1.0 crates, `memchr` 2.8.3, `polling` 3.11.0, `rand` 0.10.4, `rustc-hash` 2.1.3, `rustls` 0.23.47, `sync_wrapper` 1.0.2 and `unicode-segmentation` 1.13.3; `serde_json` stays at 1.0.157, taken at once for its advisories.
  - Held whole: Tauri. 2.13.0 (2026-11-28) qualifies, but core's `spec/suites.md` names the Tauri versions whose cryptography it approves (`tauri` 2.12.5, `tauri-utils` 2.10.2 with `aes-gcm` 0.10.3, `tauri-codegen` 2.7.4 and `wry` 0.57.1 with `sha2` 0.10.9) and is re-read at each Tauri bump, so the Tauri crates (`tauri`, `tauri-build`, `tauri-codegen`, `tauri-macros`, `tauri-runtime`, `tauri-runtime-wry`, `tauri-utils`, `wry`, `tao`, `muda`) stay at their locked versions until that row moves; the row names exact versions, so the 2.12 line's patch releases are held as well: `tauri` 2.12.6 (2026-11-16) and 2.12.7 (2026-11-18), `tauri-utils` 2.10.3 (2026-11-16) and 2.10.4 (2026-11-18), `wry` 0.57.2 (2026-11-10), 0.57.3 (2026-11-18) and 0.57.4 (2026-11-25), and `tao` 0.37.3 (2026-11-18). 2.13 also needs Rust 1.92 (the workspace's `rust-version` is 1.90), brings `aes-gcm` 0.11, `wry` 0.58 and the gtk-rs 0.19 to 0.22 crates, and adds `ACCESS_LOCAL_NETWORK` to every debug build's manifest, which `ci/check-manifest.py` refuses. Held too: the pins this repository shares with core (Rust, the nightly, cargo-deny, cargo-audit, cargo-machete, cargo-vet, cargo-udeps, typos, Semgrep, Xcode), which follow core's `ci/pins.env`; the libp2p crates and `wasm-bindgen`, which wait for the libp2p 0.58 series; and the Android Gradle plugin 9.5.3, Kotlin 2.5.0 and `androidx.lifecycle:lifecycle-process` 2.11.1, which need `gradle/verification-metadata.xml` recorded again from an empty Gradle home with the Android SDK.
  - cargo-vet: each moved crate's exemption moves to its new version, with a note that records its diff (the new crates, a description); `bumpalo`, `byteorder`, `errno`, `rand`, `rand_pcg`, `utf8_iter` and `zeroize`, which imported audits covered at their old versions, get exemptions, and the placeholders that based imported delta audits for `hashbrown`, `ipnet`, `rustls` and `rustls-webpki` give way to exemptions of the new versions. No imported audit is assumed.
- Dependencies: two `serde_json` advisories, new in the advisory database, would fail the daily audit (`cargo audit --deny warnings`); both are fixed in 1.0.157. RUSTSEC-2026-0649: a `RawValue` deserialized from a `Map<String, Value>` was not checked, so it could hold more than one JSON value (commas, newlines) and change the JSON it is later written into. RUSTSEC-2026-0650: a `Value` parsed from input that uses the `"$serde_json::private::RawValue"` key could nest past the depth limit of 128 and overflow the stack. Both need `serde_json`'s `raw_value` feature, which `tauri` and `serialize-to-javascript` turn on in the phones' builds, but neither was reachable: nothing in the app deserializes a `RawValue` from a `Map` (Tauri and `serialize-to-javascript` make `RawValue`s only from JSON they wrote), and only two sources of JSON from outside the app's Rust code reach a `Value`, both Tauri's. One is the IPC from the webview: Tauri parses its arguments into a `Value` before the capability check, and the isolation pattern does not filter them (its hook checks only the command's name), but the webview runs only the bundled UI's scripts and Tauri's own (CSP `default-src 'self'` and the navigation guard), and the UI calls `status` with no arguments. The other is what Tauri's own Kotlin and Swift code hands back (plugin responses and channel data; the app adds no mobile plugin). `serde_json` moves from 1.0.154 to 1.0.157 in `Cargo.lock`, and `inout` from 0.2.5 to 0.2.6 for its fix of a Stacked and Tree Borrows violation in `InOutBufReserved` (GHSA-2943-gp7x-qg39, not yet in the advisory database), which was not reachable either: nothing built calls `split_reserved`, and `into_padded_blocks` is compiled only with `inout`'s `block-padding` feature, which nothing turns on (`Cargo.lock` holds no `block-padding` crate); nothing else moves. cargo-vet: both exemptions move, and their notes record the diffs; the `serde_json` note now says what the app uses it for, where it gave core's dev-only use; the notes of `core-foundation` 0.10.1, `r-efi` 5.3.0 and `version_check` 0.9.5, which named core's WebTransport feature, now name their dependents here; and those of `itoa`, `zmij`, `memchr`, `serde` and `serde_core`, which described core's dev-only `serde_json`, now name theirs.
- Dependencies: the daily audit (`cargo audit --deny warnings`) failed because `pin-project-lite` 0.2.17 is yanked: every release from 0.2.7 to 0.2.18 is, for soundness fixes in its macro's parsing (it accepted a `PinnedDrop` together with `project_replace`, which breaks the drop guarantee, and a handwritten `Drop` beside a `PinnedDrop` that cfg turns off), so 0.2.19 is the only release `tokio`'s `^0.2.11` can take. `pin-project-lite`, beneath `tokio`, `futures-util`, `hyper`, `quinn`, `tracing` and others, moves to 0.2.19 in `Cargo.lock`; nothing else moves. The app locks no `snow`, so core's RUSTSEC-2026-0626 does not reach it. cargo-vet: the exemption moves to 0.2.19, whose note records its diff from 0.2.17; no imported audit covers it.
- Dependencies: the daily audit failed on RUSTSEC-2026-0620: `curve25519-dalek`'s AVX-512 backend can compute a wrong scalar multiplication of an attacker-chosen Edwards or Ristretto point, on x86_64 only (fixed in 5.1.0). 5.0.0 is beneath `ed25519-dalek` (in core's `licketysync-keys` and in `libp2p-identity`) and selects that backend only when built with its `avx512` cfg or with the `avx512ifma` and `avx512vl` target features (which any target CPU that has them turns on), and no build of the app is, so the flaw was not reachable; updated to 5.1.0 in `Cargo.lock` all the same, so that the audit is clean. cargo-vet: the `curve25519-dalek` exemption moves to 5.1.0, which the imported audits do not cover.
- Dependencies: the daily audit failed on two advisories, fixed by updating `Cargo.lock`. RUSTSEC-2026-0592: `url` 2.5.8 and earlier overflow the stack in `Url::origin()` on nested `blob:` URLs (fixed in 2.5.9; `url` is beneath `multiaddr`, `reqwest`, `tauri` and others; `form_urlencoded` 1.2.3 comes with it). RUSTSEC-2026-0594: `cookie` 0.18.2 and earlier can repeat private-cookie nonces in a process that forks (fixed in 0.18.3; `cookie` is beneath `tauri`, `tauri-runtime` and `wry`). No built code calls `Url::origin`, `url::quirks::origin`, or the private jar's `add` or `add_original`, so neither flaw was reachable. cargo-vet: the `url` and `cookie` exemptions move to the new versions, and `form_urlencoded` 1.2.3, which the imported audits do not yet cover, gets one.
- cargo-vet: 79 exemption notes said the crate was the desktop back end's, "never built for the phones". None is built for any target: 57 are Tauri's
  Linux, macOS and Windows dependencies, which the app depends on for Android and iOS only; 9 are jni's Windows-only dependencies; 12 are in `Cargo.lock` only
  (optional dependencies of serde_with, chrono and flate2); 1 is reqwest's wasm32 dependency. Each note now says so; notes only, and cargo-vet ignores them.
- CI: the daily audit failed on RUSTSEC-2026-0543, new in the advisory database: chrono is
  unmaintained (every version; no fix). chrono is in `Cargo.lock` but never built: it is
  serde_with's optional `chrono_0_4` (serde_with is beneath `tauri-utils`), which serde_with's
  `std` and `alloc` features name only as weak dependency features (`chrono_0_4?/std`) and nothing
  turns on, and cargo locks such a dependency all the same (rust-lang/cargo#10801). cargo-audit,
  which reads the lockfile, reports it; cargo-deny, which resolves features, does not. No release of
  serde_with or `tauri-utils` drops it. `.cargo/audit.toml` now ignores the advisory; `deny.toml`
  does not, so that cargo-deny stays a second alarm should chrono ever be built for its targets.
  `ci/check-chrono.sh`, in the gate and CI, keeps the ignore from hiding a real dependency: it fails
  if any locked chrono is built for any target, with every feature of every workspace member on, as
  a normal, build or dev dependency; if cargo cannot answer with the lockfile as it is, or the
  lockfile cannot be read; and once chrono leaves `Cargo.lock`, so that the ignore goes with it.
  `ci/test-check-chrono.sh` tests it, a case for each. chrono's cargo-vet exemption no longer calls
  it the desktop back end's.
- CI: two test fixes. The peer ID test finds cargo's checkout of core by any directory name that is
  at least 7 leading digits of `CORE_REV`, not only the first 7, since cargo's abbreviation length
  is not stable; it still requires exactly one match. `ci/test-check-pins.sh` checked the count of
  its whole file list, which the four fixed files keep at 4 or more, so its "no workflow" guard
  never fired; it now checks the workflow glob alone, and a test shows the guard failing on a tree
  without workflows.
- Docs: `SECURITY.md` says how to report a vulnerability privately and points to core's policy for the
  rest, so that someone who finds a problem here need not look for the right repository first.
- Docs: the README describes the phone shell as the foundation the shells proper (desktop in phase
  3, phones in phase 4) build on, not as a spike in progress.
- CI: the fixes the first runs on main called for.
  - The peer ID test read core's vector through `cargo metadata --offline`, which needs every
    package of the lockfile, the other platforms' among them, where a build for one host downloads
    only its own, so it failed on a fresh runner. It now reads the vector from cargo's checkout of
    core at `CORE_REV`, under `$CARGO_HOME/git/checkouts/`, and still fails when a move of
    `CORE_REV` changes the vector.
  - Gradle's dependency verification refused `kotlinx-coroutines-bom-1.8.0.pom`: the metadata had
    been recorded from a warm Gradle cache, which never fetched nine BOM and parent POM files a
    fresh one does. It is now recorded from an empty Gradle home, and a build from another empty one
    passes it; the nine match Maven Central's published checksums.
  - The iOS link failed on SystemConfiguration's symbols: if-watch, beneath net's QUIC and TCP
    transports, calls it on Apple platforms, and a Rust static library does not carry the framework
    to Xcode's link. `tauri.conf.json` names it (`bundle.iOS.frameworks`), and a test holds it
    there.
  - The emulator evidence's upload is skipped when an earlier step failed before the emulator ran.
  - The emulator did not start: android-emulator-runner installs `platforms;android-<api-level>`,
    and the job passed the platform number, 37, where the SDK names the level `android-37.0` (it
    has 37.0, 37.1 and 37.2, no 37). `ci/pins.env` now pins the emulator's level as the SDK names
    it (`ANDROID_API_LEVEL`), which the runner uses for the platform and the system image alike, and
    `ci/check-pins.sh` refuses any other source for it.
- The phone shell (phase 0's spike C): `mobile/`, a Tauri 2 app for Android and iOS that shows the
  page in `ui/` and links the core crates `licketysync-keys` and `licketysync-net`, a git dependency
  on the public core repository pinned by rev to `CORE_REV` (`ci/pins.env`). The page shows
  "LicketySync", the peer ID the keys crate gives its public device test seed, and whether two
  swarms of the net crate connect over QUIC on the phone's own loopback ("QUIC loopback: ok"), which
  proves the transport and aws-lc-rs on Android. On iOS the net crate builds no swarm yet (no
  process-memory limit there), so the page reports the check as failed: there it is compile-only.
  - The page is static HTML with one script, not Leptos yet: a WebAssembly page needs
    `'wasm-unsafe-eval'` in the content security policy, and Leptos would bring trunk's
    wasm-bindgen download and over a hundred more crates to vet, for a page of three lines.
  - The shell's security settings (TM-20, TM-27, TM-29, TM-31). The boundary is the capability: one,
    for the one window, holding only the `status` command, which the build script declares so that
    Tauri refuses every other app command. Tauri's isolation pattern is defence in depth: its hook
    passes only `status`, but Tauri encrypts a message's arguments and not its command name, so a
    script in the page could resend an encrypted message under another name; the capability still
    refuses it. Also: a content security policy of `default-src 'self'`; the prototype frozen; a
    navigation guard that keeps the page on the app's own origin; Tauri's `custom-protocol` feature,
    so that every build, debug included, serves the page from the app as a release does; no plugin
    but that guard, so no updater; the page writes what the shell returns with `textContent` only.
    The page's own stylesheet hides Tauri's isolation frame, since the policy refuses the inline
    style Tauri hides it with.
  - The Android manifest asks for one permission, INTERNET (a socket needs it even on loopback),
    allows no cleartext traffic, drops the template's file provider, turns off the WebView's Safe
    Browsing lookups and metrics, and backs nothing up: `allowBackup` is off and the data extraction
    rules exclude every domain from cloud backup and from device-to-device transfer, which
    `allowBackup` no longer stops from Android 12 on. emoji2's initializer, which appcompat brings
    and which asks Google Play services for an emoji font, is removed. `ci/check-manifest.sh` holds
    each built APK's merged manifest to the permissions, components, exported flags, element kinds,
    attributes and meta-data (by parent) allowed (`ci/test-check-manifest.sh` tests it); unit tests
    read the manifest, the configuration, the capability and the page.
  - What still reaches a host, found with networking on (`ci/emulator-check.sh --network`): each
    time the WebView starts it asks Google Play services' font provider for its fonts ("Google Sans"
    at weights 400, 500 and 700, "Google Sans Flex", "Noto Color Emoji Compat"); Google Play
    services downloads any it lacks from fonts.gstatic.com (about 3 MB on a fresh device) and counts
    the bytes against the app. The page's own fonts are not the trigger, and nothing found in the
    app turns it off. CI's emulator check therefore runs in airplane mode, where the loopback check
    passes.
  - Tauri builds here for Android and iOS only: its desktop back ends need GTK and WebKitGTK. On
    the host the crate holds the functions behind the command, and its tests run there.
  - `forbid(unsafe_code)` holds for the crate's own code; the entry points Tauri's
    `mobile_entry_point` macro writes (JNI on Android, `start_app` on iOS) are foreign-function
    code that neither rustc's lint nor the project's text rules see, since another crate's macro
    expands them.
  - Tauri brings cryptography of its own, which `deny.toml` confines to it: AES-256-GCM in
    `tauri-utils` (the isolation pattern's message arguments, under a key drawn when the app
    starts) and SHA-256 in `tauri-codegen` and `wry` (the content security policy's hashes). Tauri
    on the phones also depends on reqwest, without TLS, for a development-server proxy that
    `custom-protocol` compiles out: compiled, not linked.
  - Cargo.lock starts from core's, so that the crates both share keep core's reviewed versions; the
    rest are each the newest release out for 7 days. `deny.toml` covers the phones and CI's hosts;
    cargo-audit denies warnings but three listed in `.cargo/audit.toml` (paste, unmaintained, as in
    core; proc-macro-error and glib, beneath Tauri's Linux desktop back end, which never builds).
    `supply-chain/` is core's with an exemption for each crate Tauri adds, each noted as runtime on
    the phones, on the IPC path, build-time only, desktop only, or the base of an imported delta.
  - `mobile/gen/android` is the project `cargo tauri android init` generates, with the manifest
    above, Gradle 9.9.0 and its own wrapper jar (the distribution's SHA-256 set), the Android Gradle
    plugin 9.5.1, Kotlin 2.4.21, androidx webkit 1.18.0, appcompat 1.8.0, activity-ktx 1.13.0,
    lifecycle-process 2.11.0 and material 1.14.0, and no test dependencies. Gradle's dependency
    verification is on: `gradle/verification-metadata.xml` holds the SHA-256 of each artifact as
    first downloaded (trust on first use, signatures not checked). Cross-checked once against the
    repositories' published checksum files: 740 of 767 artifacts match (Google Maven and Maven
    Central's `.sha256`, or their `.sha1` against the downloaded file), none differs. 27 could not
    be cross-checked and stay trust-on-first-use: Kotlin Multiplatform metadata jars, AARs published
    under another name than the one Gradle gives them, and gradle-kotlin-dsl-plugins. PGP
    verification for Maven Central is not on: it needs a reviewed keyring of each publisher's key.
    Still to come: an advisory feed for the Gradle components (GitHub's dependency graph submission
    or osv-scanner).
- The app's gate and CI. `gate.sh` runs core's checks but coverage, mutants, fuzzing and the
  simulator: the pins first (`ci/check-pins.sh`: `ci/pins.env` well formed, no copy of a pin in any
  workflow, which reads them all from `ci/pins.env` at run time, and every rev, compileSdk and
  targetSdk equal to its pin, each occurrence compared; a rev on every git dependency; the pins
  exported once in every job; iOS's rustup override exactly `"$RUST_STABLE"`;
  `ci/test-check-pins.sh` tests it), then fmt, clippy pedantic with `-D warnings` on the host and
  for Android, the tests, rustdoc, cargo-deny, cargo-audit, cargo-machete, cargo-vet, cargo-udeps,
  typos, core's Semgrep project rules and no-hostnames check over the app, gitleaks over the history
  and the working tree, core's check that every action is pinned by commit, and the CI scripts'
  tests. `gate.sh` says why cargo-geiger, the dep-info check and core's build-script rule do not
  apply yet. CI: `checks`, `android` (clippy for Android, both debug APKs and their merged
  manifests, and the x86_64 one on an emulator of the pinned build, API level and system image
  revision), `ios` (an unsigned simulator build with Rust pinned for Xcode's build phase too, the
  generated entitlements and Info.plist printed and uploaded; then, not blocking, a simulator
  screenshot), and `audit`, which runs cargo-audit every day. The `android` job accepts the Android
  SDK's licence on the runner. Dependabot updates cargo (not the core crates), Gradle and GitHub
  Actions with a 7-day cooldown.
