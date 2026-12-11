# libtailscale (Decenza fork)

This is `skialpine/libtailscale`, a fork of Tailscale's `libtailscale` maintained
**only** to serve [Decenza](https://github.com/Kulitorum/Decenza) (the Qt/C++
DE1 espresso controller). It embeds `tsnet` as a statically-linked C-ABI Go
library so Decenza can join a tailnet and expose its local MCP server publicly
over Funnel, without shelling out to a separate `tailscaled` process. See the
upstream `README.md` for what the library does; this file is about what's
different in this fork and why.

## Branch strategy

- **`main`** is *intended* to mirror upstream Tailscale's `libtailscale`
  history, kept clean so it's easy to pull upstream updates (`git fetch
  upstream && git merge upstream/main` or similar) without fighting
  Decenza-specific commits. Occasionally a fork commit gets merged into `main`
  via PR (e.g. PR #1, `66c63af`, the Android netmon-interface-getter fix) when
  it's the kind of thing upstream might plausibly want too — that's fine, but
  it's the exception, not the rule.

  **It does not currently hold.** As of 2026-09-11 `main` is 4 commits ahead
  of `upstream/main` with fork-only work: `f470665` (the original fork
  commit), `e97d912`, and the `f9667b5`/`14c1f78` strip-and-revert pair. So
  `main` is not a clean upstream mirror and a naive `git merge upstream/main`
  into it will not be a fast-forward. Sync upstream into `decenza-main`
  directly (that is what was done for the 2026-09-11 merge) rather than
  treating `main` as an upstream staging area, or first rebase those four
  commits off `main`.

- There is **no `upstream` remote by default** in a fresh clone — only
  `origin` (`skialpine/libtailscale`). Add it with
  `git remote add upstream https://github.com/tailscale/libtailscale.git`.
  Note the side effect: with both remotes present, bare `gh` commands resolve
  to `tailscale/libtailscale` and fail with `HTTP 404: workflow release.yml
  not found on the default branch`. Pass `--repo skialpine/libtailscale` to
  every `gh` invocation.
- **`decenza-main`** is the actual fork trunk. All Decenza-specific work
  happens here: Android build targets, status accessor exports, the release
  pipeline, and the build-tag trimming below. It branched off upstream history
  at `f470665` ("Decenza fork: status exports, Android build, release
  pipeline"). This branch was previously named `android-netmon-getter` before
  it accreted general fork-trunk responsibilities beyond that one feature —
  renamed 2026-07-20 to stop that name being misleading.
- Tagged releases (`decenza-v*`) are cut from `decenza-main`.
- **Track upstream; don't drift from it.** This is fork policy, set by the
  owner on 2026-12-11. The fork picked up many security issues during a period
  when it didn't track upstream. So merge `upstream/main` into `decenza-main`
  (merge, not rebase: `decenza-main` is published and the `decenza-v*` tags
  point into it). Take upstream's side of every conflict, including its
  `tailscale.com` and `go` pins. Keep fork code only where upstream's side
  alone would break a fork feature, and say so in the merge commit. For
  example, the 2026-12-11 merge kept the union of `tailscale_test.go`'s
  imports, because upstream's side dropped ones
  `TestLocalAPIGoesThroughOmitAuthHelper` needs. Being ahead of upstream's
  pins is a deliberate, recorded exception (see "Version as seen by
  Tailscale" below), never a default.

## Consumed by Decenza as

`cmake/tsnet.cmake` in the Decenza-Desktop repo downloads a `decenza-v*`
release's prebuilt artifacts (macOS `libtailscale.a`, iOS
`libtailscale.xcframework`, Android per-ABI `.so`s) — no Go toolchain needed
to build Decenza itself. `TSNET_TAG` there pins the exact release; bump it
(and the per-artifact SHA-256 hashes from that release's `manifest.json`)
whenever a new tag is cut here.

Decenza only ever exercises **tsnet Mode A**: embedded Tailscale + Funnel,
through `tailscale.go`'s exported C API —
`TsnetNewServer/Start/Up/Close/Listen/Dial/Loopback`,
`TsnetSetAuthKey/SetControlURL/SetEphemeral/SetHostname`,
`TsnetEnableFunnelToLocalhostPlaintextHttp1`, and the status accessors this
fork added (`TsnetGetCertDomain`, `TsnetGetAuthURL`, `TsnetGetBackendState`).
It does **not** use Tailscale SSH, Taildrop, subnet routes, exit nodes, App
Connectors, or MagicDNS/peer resolution — it only needs to expose *itself*
publicly, not resolve or route to other tailnet devices.

## Build tags (`TS_OMIT_TAGS` in the Makefile)

tailscale.com uses a `feature/buildfeatures` system: each optional subsystem
has an `_enabled.go`/`_disabled.go` pair gated by a `ts_omit_<name>` build
tag, letting embedders dead-code-eliminate what they don't use.

**`ts_omit_ssh` — load-bearing crash fix, not just a size optimization.**
Added 2026-07-20 after a Decenza crash: `ipn/ipnlocal/ssh.go`'s
`getSSHUsernames` shells out to `dscl` via `exec.Command`, and it's wired up
as a **C2N (control-to-node) HTTP handler** — the Tailscale coordination
server can trigger it at an arbitrary, remotely-initiated moment (e.g.
someone opening the admin console's SSH panel for the tailnet), completely
independent of anything the embedding app does locally. Decenza ships debug
builds with ASan auto-enabled (see Decenza's `CMakeLists.txt`), and `fork()`
without an immediate `exec()` in a multithreaded, ASan-instrumented process is
unsafe — a worker thread can be holding ASan's allocator lock at the instant
of `fork()`, and the child inherits it permanently locked. That produced
exactly this crash signature: `EXC_BREAKPOINT`/`SIGKILL`, "BUG IN CLIENT OF
LIBPLATFORM: os_unfair_lock is corrupt", "crashed on child side of fork
pre-exec". `-tags ts_omit_ssh` makes the C2N handler return `501` without
ever calling `exec`. Verified by diffing `strings` output of an archive built
with vs. without the tag — the `"dscl"` string is only present without it.
**Do not remove this tag without re-verifying `dscl` isn't reachable another
way.**

**Everything else in `TS_OMIT_TAGS` is a size optimization**, confirmed via
`go list -deps -json` against the actual dependency graph (not guessed from
feature names) — each either self-gates its own import chain the same way
`ssh` does, or is checked via `buildfeatures.Has*` inside always-linked core
files with no other reachable caller in a tsnet build:
`ts_omit_identityfederation`, `ts_omit_oauthkey`, `ts_omit_dns`,
`ts_omit_appconnectors`, `ts_omit_useroutes`, `ts_omit_advertiseroutes`,
`ts_omit_useexitnode`, `ts_omit_advertiseexitnode`, `ts_omit_cloud`,
`ts_omit_clientupdate`, `ts_omit_outboundproxy`. Net effect: macOS
`libtailscale.a` 55M → 49M unstripped.

**`ts_omit_dns` needs a real runtime check.** It's high-confidence
architecturally (net/dns/* isn't wired into tsnet's userspace engine) but
touches real surface area. Run a full connect+Funnel cycle on a build using
this tag before treating it as settled.

**Do not add these, ever:**
- `ts_omit_serve` — breaks Funnel outright. `TsnetEnableFunnelToLocalhostPlaintextHttp1`
  directly builds `ipn.ServeConfig{AllowFunnel: ...}`; this is the entire
  reason this library exists.
- `ts_omit_useproxy` — needed to reach Tailscale's control/DERP servers
  through corporate/system HTTP proxies.

**Investigated but deliberately left alone** (real but unverified risk, per
an earlier audit — don't add without dedicated testing):
`ts_omit_peerapiclient`/`ts_omit_peerapiserver` (PeerAPI — should be
orthogonal to Serve/Funnel but not proven), `ts_omit_portmapper` (NAT-PMP/PCP/
UPnP — likely dead weight since Funnel ingress is TLS-terminated through
Tailscale's network rather than this node's own NAT-mapped port, but affects
general DERP/peer connection quality too), `ts_omit_synology` (touches
`ipn/ipnlocal/cert.go`, which is central to Funnel's cert issuance — don't
touch without confirming the Synology branch is truly side-only),
`ts_omit_bakedroots` (embedded CA root fallback in `tlsdial.go` — a fallback
specifically for TLS, which is exactly what Funnel needs; don't drop without
confirming every target platform's system root store is always sufficient),
`ts_omit_unixsocketidentity` (low risk, low value, unverified).

**Most of the other 68 `ts_omit_*` tags upstream defines are no-ops for a
tsnet build** — features like `taildrop`, `aws`, `kube`, `tap`, `tpm`,
`wakeonlan`, `drive`, `posture`, `relayserver`, `capture`, `osrouter`,
`portlist`, `sdnotify` etc. are only reachable through
`tailscale.com/feature/condregister`, which `tsnet.go` never imports at all —
adding their tags would add tag-list noise with zero binary-size benefit.
Re-derive this with `go list -deps -json` against the pinned `tailscale.com`
version before trusting it again after a version bump; buildfeatures wiring
can change between releases.

## LocalAPI `OmitAuth` — second instance of the fork-under-ASan crash

`ts_omit_ssh` above fixed one `exec.Command` reachable on macOS. It was not the
only one. `local.Client.DoLocalRequest` attaches a Basic-Auth header on every
LocalAPI request unless `OmitAuth` is set, and on darwin that lookup resolves
to `safesocket_darwin.go`'s `readMacosSameUserProof()`, which runs
`lsof -n -a -u<uid> -c IPNExtension -F`. One fork+exec **per LocalAPI request**
— and `TsnetGetAuthURL`/`TsnetGetBackendState` are polled by Decenza during
connect, so it fired repeatedly. Same signature as the `dscl` crash:
`EXC_BREAKPOINT`/`SIGKILL`, "BUG IN CLIENT OF LIBPLATFORM: os_unfair_lock is
corrupt", "crashed on child side of fork pre-exec".

It was pure waste even when it didn't crash. That lookup exists so a
non-sandboxed CLI can find the **Mac App Store Tailscale GUI's** random
LocalAPI port and token. tsnet serves its own LocalAPI over an in-process
`memnet` listener and sets no `RequiredPassword` on that handler, so the token
is never checked; on a Mac with no Tailscale GUI installed `lsof` matches
nothing and the lookup fails anyway. `lsof -u` walks every fd of every process
the user owns.

Fixed by setting `OmitAuth` on the shared `*local.Client`. What justifies that
is the `RequiredPassword` point above — the token is never checked — and not
upstream's blessing. `OmitAuth`'s own doc comment describes something narrower
than our case: "meant for when Dial is set and the LocalAPI is being proxied
**to a different operating system, such as in integration tests**." Ours is
in-process and same-OS. Same mechanism, different scenario; don't cite that
comment as upstream having sanctioned this use.

**Routing our own call sites through a helper is NOT sufficient, and believing
it was is the mistake this section exists to prevent.** `tsnet.Server.Up`
obtains the same shared client itself and issues `WatchIPNBus`, `Status` and
`SetServeConfig` on it — and `Up` runs *before* anything polls status. The
first version of this fix converted only the three call sites in `tailscale.go`
and measured **zero** improvement: 6 `lsof` forks before, 6 after (see below).
So `OmitAuth` is primed by `(*server).primeLocalClient()` from `TsnetStart` and
`TsnetUp`, before the server can service any request. The `sync.Once` alone
would also be a genuine data race — it orders callers of `Do` against each
other, and tsnet's readers never call it. Priming is what supplies the
ordering; the Once only guarantees a single write.

**Verified at runtime, by measurement.** The `strings`-diff technique used for
`dscl` proves nothing here — this is a runtime fix, `safesocket_darwin.go` is
still linked and `"lsof"` is still in the archive. Instead, put a recording
shim named `lsof` first on `PATH` and run `go test -run TestConn`, which drives
a full `tailscale_up()` cycle against the in-process test control server:

| tree | `lsof` forks |
|---|---|
| before any fix | 6 |
| helper only, no priming | 6 |
| helper + priming | **0** |

Re-measured 2026-12-11 on tailscale.com v1.106.3 and again on v1.106.4: **0**.
The check is still meaningful because `safesocket_darwin.go:312` still runs
`exec.Command("lsof", ...)`, which resolves through `PATH` and so hits the shim.

`TestLocalAPIGoesThroughOmitAuthHelper` in `tailscale_test.go` is the
regression guard for the source side: it parses **every non-test `.go` file in
the package** (not just `tailscale.go` — package `main` has others, and build
tags are deliberately not evaluated) and fails on any `LocalClient()` reached
outside the helper, including via a method value or a package-level `var`.
Note its limit: it cannot see tsnet's own calls, which is exactly why the
priming exists. A green run is not proof the forks are gone; the shim is.

**Audit result, so this doesn't get re-derived from scratch.** Last run
2026-12-11 against `tailscale.com v1.106.4`; the result was identical at
v1.106.3. Every file actually compiled into the macOS artifact was scanned for
`exec.Command`, `exec.CommandContext`, `exec.LookPath`, `syscall.StartProcess`
and `syscall.ForkExec`. That is `GOOS=darwin go list -deps` with
`TS_OMIT_TAGS`: 557 packages, 2682 files. Line numbers below are for v1.106.4.

There are 19 hits: 1 fixed, 3 near-misses and 15 guarded. Not counted:
`os/exec`'s own sources, including `os/exec_posix.go`'s
`syscall.StartProcess`. That is the shared primitive every `exec.Command`
already routes through, not a distinct site. **None of the 19 is reachable on
macOS.** The fixed one is `safesocket/safesocket_darwin.go:312` (`lsof`; see
above). The three near-misses are worth knowing about:

- `safesocket/unixsocket.go:77` runs `launchctl list com.tailscale.tailscaled`
  and *is* darwin-active — the GOOS guard passes. It is unreachable only
  because its sole caller is `safesocket.Listen`, which tsnet never calls (it
  uses `memnet.Listen`). If anything ever routes through `safesocket.Listen`,
  this forks.
- `net/dns/manager_darwin.go:192` runs `/usr/sbin/scutil`. It sits in a
  darwin-only file, by absolute path, so no guard and no missing binary stands
  in its way. It is unreachable for two independent reasons:
  - Its only constructor, darwin's `NewOSConfigurator`, has one caller,
    `dns.CleanUp`. Nothing compiled calls `CleanUp`, and `CleanUp` returns
    immediately under `ts_omit_dns`.
  - tsnet leaves `wgengine.Config.DNS` nil, so the engine uses
    `dns.NewNoopManager()`.

  The site is identical in v1.104.2. An earlier run of this audit missed it,
  so don't trust a hit list you didn't regenerate.
- `util/osuser/user.go:58` (the `execGetent` var) runs `getent passwd` with no
  GOOS guard excluding darwin. Its only caller here is `LookupByUsername` from
  `ipn/ipnlocal`. That tries `os/user` first, and on macOS there is no
  `getent`: `exec.Command` does `LookPath` at construction, fails, and `Start`
  returns without forking. Fragile-by-luck, not guarded.

The 15 guarded sites:

- **Linux (7):** `hostinfo.go:504` (`getenforce`), `local.go:1305`
  (`systemctl`), `direct.go:100/107/116` (`systemctl`; both
  `restartResolved` callers sit behind the linux-only `isResolvedRunning`)
  and `direct.go:334/351` (`restorecon`).
- **Linux/freebsd (1):** `util/osuser/user.go:62` (`execId`, running `id`),
  via `GetGroupIds`'s GOOS check. Unlike `getent`, macOS *does* ship
  `/usr/bin/id`, so this one would fork if that guard ever loosened.
- **Freebsd (1):** `ip_forward.go:287` (`sysctl`).
- **Illumos/solaris (1):** `ip_forward.go:309` (`ipadm`).
- **Linux/freebsd/openbsd (1):** `logpolicy.go:392` (`mv`).
- **Synology (1):** `synology.go:28`, behind `distro.Get() == Synology`.
- **devMode flag (3):** `assets.go:80/85/121` (`pnpm`/`node`/`git`), gated
  by `devMode` (`TS_DEBUG_WEB_CLIENT_DEV`) rather than by GOOS at all.

**None is Windows-guarded.** An earlier version of this paragraph said
"windows" and omitted illumos/solaris, which is the kind of unchecked detail
this file exists to stop. Re-run the audit after every `tailscale.com` bump,
patch releases included.

## Do not reintroduce: `-s -w` symbol stripping

Tried in `f9667b5` ("Strip Go symbol table + DWARF (-s -w) from all builds"),
reverted same-day in `14c1f78` with no explanation recorded. Re-measured
2026-07-20: stripping saves real space in isolation (55M → 27M unstripped
vs. stripped, no omit tags) but the actual reason for the revert wasn't
"didn't save space" — do not re-add without first finding out *why* it broke
last time (crash symbolication on the Decenza side is the leading suspect,
since this archive links directly into an app that ships crash reports).

## CI gotcha: the macOS release job doesn't route through the Makefile

`release.yml`'s `macos` job builds a universal (arm64+amd64) binary via two
raw `go build` invocations + `lipo`, because the Makefile's `libtailscale.a`
target only builds for the host arch. This means it does **not**
automatically pick up `-tags` changes made to the Makefile — the `ts_omit_ssh`
crash fix itself would have silently missed the one platform it was fixing,
had this not been caught. Fixed by adding `make print-tags` (prints
`TS_OMIT_TAGS`) and having the macOS job read `TAGS="$(make print-tags)"`
instead of duplicating the tag list. **If you add a new `-tags` flag to any
Makefile target, verify `release.yml`'s macOS job still gets it** — either it
already does (via `print-tags`) or you've introduced the same drift again.
The `ios` and `ios-sim` and `android` release jobs call `make c-archive-ios`/
`make android` directly and pick up Makefile changes automatically; no
equivalent gotcha there.

**`MACOS_TARGET` is now load-bearing in `release.yml`, in the opposite
direction.** Upstream `59d4bb8` changed the Makefile's `MACOS_TARGET := 15.0`
to `?=`, so an environment variable now overrides it. `release.yml` sets
`MACOS_TARGET` as a workflow-level `env:`, which previously the Makefile
ignored and which is now what actually wins for every `make` call in every
release job. Both are `14.4`: `929feb2` lowered them together from 15.0. The
two values agree today, so nothing changed — but the
comment above that line ("Keep in sync with the Makefile MACOS_TARGET") is no
longer merely advisory: **editing the Makefile default alone now silently has
no effect in CI**, because the workflow env var overrides it. Change both, or
delete the workflow env var and let the Makefile be the single source.

### Apple runner and toolchain: match Decenza

**The Apple jobs run on `runs-on: xcode-27`, the runner Decenza's own Apple
jobs use.** Decenza's runs on it report runner group "GitHub Actions", which
means GitHub-hosted, not a Decenza-org runner. GitHub retired `macos-14` on
2026-11-02. `decenza-v1.106.4-1` was the first tag pushed after that: its
macOS and iOS jobs were rejected in under a second ("The configuration
'macos-14-arm64-us-default' is not supported"), the release job was skipped,
and **that tag has no GitHub Release.** Android built fine, which is why this
didn't look like a total failure.

On top of the runner, `release.yml` mirrors Decenza's
`.github/actions/setup-xcode`:

- **It pins `XCODE_VERSION: "27.2"`** with `xcode-select`, because Decenza
  learned not to trust an image's default Xcode. Keep it in sync with
  Decenza's `XCODE_VERSION`: that is the Xcode that links these archives.
- **It `unset`s the image's pre-exported `*_DEPLOYMENT_TARGET` variables**
  before building. Decenza found that newer clang rejects conflicting ones.
  Every target here comes from explicit flags instead.

**Targets match Decenza's `CMakeLists.txt`.**

- **macOS:** `MACOS_TARGET` 14.4, universal arm64 + x86_64 via `lipo`. Xcode
  27 still cross-compiles x86_64 for a 14.4 target. The x86_64 default-drop
  applies only from a macOS 27.0 deployment target up.
- **iOS:** `IOS_TARGET` 18.0, set in the Makefile only, so it has a single
  source.

Upstream's `swift/script/clangwrap-ios*.sh` hardcoded `-m…-version-min=12.0`.
They now read `${IOS_TARGET:-12.0}`, so upstream's 12.0 still applies if
`IOS_TARGET` is unset. That edit to an upstream file is a conflict surface: if
a merge takes upstream's side of it, iOS silently drops back to 12.0. Check
`vtool -show-build` on the iOS archive after a merge that touches those
scripts.

**`IOS_TARGET` also has to go through `CGO_CFLAGS`/`CGO_LDFLAGS`**
(`IOS_CGO_FLAGS`/`IOS_SIM_CGO_FLAGS` in the Makefile), and not just the
wrapper's environment. Go's build cache keys cgo objects on `CC` and the
`CGO_*` flags. It can't see an env var read *inside* the `CC` wrapper, so a
changed target reused stale objects. Measured: a 12.0 build right after an
18.0 build gave 11 objects at 18.0 and 4 at 12.0. `actions/setup-go` restores
that cache in CI. The wrapper and the CGO flags pass the identical flag, and
clang accepts the duplicate silently.

Verified 2026-12-11 on Xcode 27.2 (27B52) locally, the same build as CI's
pin:

- `make c-archive-ios c-archive-ios-sim` builds the device arm64 slice and
  the simulator arm64 + x86_64 slices, with no warnings. Every object has
  `minos 18.0`.
- The macOS job's two `go build`s + `lipo` give an x86_64 + arm64 archive
  with every object at `minos 14.4`, except Go's own `go.o` at 13.0. That
  minimum comes from the Go toolchain, not our flags, and is harmless.

Other workflows (`test.yml`, `swift.yml`, `ruby.yml`, `sourcepkg.yml`) are
upstream's own CI for the Go test suite and the Swift/Ruby/Python language
bindings — none of them build the macOS/iOS/Android release artifacts Decenza
consumes, so they don't need `TS_OMIT_TAGS` and weren't touched by any of the
above.

## Version as seen by Tailscale (TS-2026-012, TS-2026-013)

Tailscale's bulletin TS-2026-012 ("libtailscale before 0.2.0:
`tailscale_getremoteaddr` could return another peer's address under load")
is fixed by upstream `258321b` ("frame the listener fd-passing records"),
merged into `decenza-main` on 2026-10-14 together with the bump to
`tailscale.com v1.104.1`. `TestGetRemoteAddr` is the regression test.

TS-2026-013 (2026-10-21, leaked keys for eight eMudhra TLS intermediates)
raised the floor to **1.104.2**, and its fix is the **Go toolchain**, not
tailscale.com code: Go 1.27.3 adds `distrustedSPKIHashes` to
`crypto/x509/verify.go` and checks it in `root_darwin.go`, `root_windows.go`
and the generic `Verify` path. 1.104.1 → 1.104.2 changes no code we compile
(only `net/dns`, omitted by `ts_omit_dns`). What matters is the `go` directive:
`release.yml` builds with `go-version-file: go.mod`, so `decenza-v1.104.1-1`
shipped Go 1.27.1 and is still vulnerable. Check a release with
`strings <archive> | grep -E '^go1\.'`.

Adopted on `decenza-main` 2026-10-24 (`go 1.27.3`, `tailscale.com v1.104.2`)
ahead of upstream, which was still on 1.104.1. Upstream caught up and passed
it (`da5e102`, `tailscale.com v1.106.3`, `go 1.27.4`). The 2026-12-11 merge
took upstream's `go.mod`/`go.sum` verbatim, which ended that divergence.

**Current divergence (2026-12-11): `tailscale.com v1.106.4`, one patch ahead
of upstream's v1.106.3**, by the owner's explicit choice. This is not a
security floor. In the code we compile, 1.106.3 → 1.106.4 only adds a
`Protocol` field to peer status. The field reports whether a WireGuard session
used the hybrid post-quantum handshake. `go get` also moved
`github.com/tailscale/wireguard-go` to `v0.0.0-20261204003109-5d2f71d36889`:
the other half of that reporting, plus a Linux TUN GSO checksum fix tsnet's
netstack doesn't use. The `go` directive is unchanged at 1.27.4. So
`go.mod`/`go.sum` differ from upstream's in exactly those two modules. On the
next upstream merge, take upstream's if it is at or above ours.

**There is no libtailscale version string reported to control, so "report
at least 0.2.0" cannot be done literally.** Upstream has no git tags; the
`0.2.0` in `python/setup.py`, `ruby/lib/tailscale/version.rb` and
`sourcepkg/Makefile.src` is binding-package metadata that never reaches the
Go code. What a node actually sends is `hostinfo.SetApp("libtailscale")`
(`tailscale.go`) plus `IPNVersion = version.Long()`, i.e. the embedded
`tailscale.com` module version. Tailscale therefore identifies affected
nodes by the embedded tailscale.com version, and the only way to stop being
flagged is to ship a build whose `go.mod` pins a version at or above the
current bulletin floor (1.104.2 as of TS-2026-013).

## Cutting a release

1. Land changes on `decenza-main`, verify `make libtailscale.a` (or whichever
   target) and `make test-go` locally first — see "Local builds" below.
2. `git tag decenza-v<tailscale-version>-<n>` (increment `n` for a re-release
   at the same tailscale.com version; see `git tag -l` for the existing
   sequence) and `git push origin <tag>`.
3. `release.yml` triggers on `decenza-v*` tag push, builds macOS/iOS/Android,
   and publishes a GitHub Release with `SHA256SUMS.txt` + `manifest.json`.
4. Confirm the run actually published a Release before touching Decenza. The
   release job needs all three platform jobs, so a failed or cancelled one
   means no Release at all, even if the others passed. `decenza-v1.106.4-1` is
   an example; see "Apple runner and toolchain" above.
5. In Decenza-Desktop, bump `TSNET_TAG` in `cmake/tsnet.cmake` to the new tag
   and update the three per-platform SHA-256 hashes from the release's
   `manifest.json`.

## Local builds: the Makefile handles it (diagnosed 2026-09-11)

**`make libtailscale.a` and `make test-go` both work bare** — the Makefile sets
`GOTOOLCHAIN` and `SDKROOT` itself, inside an `ifndef CI` block so GitHub
Actions (which always sets `CI=true`) keeps using exactly what the workflow
pins. `make print-env` shows what it applied; it prints empty under `CI=true`.
The rest of this section is *why*, for when it stops working.

Two independent reasons a bare `make` / `go test` would otherwise fail on a
current macOS box. Neither is caused by anything in this fork, and CI is
unaffected — `release.yml` installs the Go named by `go.mod`
(`go-version-file`) and runs on a GitHub-hosted runner whose Xcode and SDK are
consistent with each other.

**1. Go toolchain — affects every target.** `go.mod`'s `go` directive has no
`toolchain` line, so it is a *minimum* and a newer local Go is used instead.
When `go.mod` said `go 1.25.5`, Go 1.27 failed to compile the then-pinned
`github.com/go-json-experiment/json` (`v0.0.0-20250813024750-ebf49471dced`):

    undefined: json.SkipFunc
    undefined: json.DiscardUnknownMembers

Fixed by the Makefile setting `GOTOOLCHAIN`, read out of `go.mod`'s own `go`
directive rather than hardcoded, so it cannot drift from the real pin. Note
what was deliberately *not* done: adding a `toolchain` line to `go.mod`.
Keeping `go.mod`/`go.sum` as close to upstream's as possible is what makes it
cheap to confirm after a merge that the `tailscale.com` pin didn't move and the
`ts_omit_*` / `exec.Command` audits still hold. The only sanctioned divergence
is a deliberate, recorded run-ahead of upstream's pins (see "Version as seen by
Tailscale" above). Don't diverge for a local convenience.

`make libtailscale.a` does not depend on `go.mod`, so after a version bump it
happily reports "up to date" for the old archive. `rm libtailscale.a` first.

**2. Xcode/CLT SDK split — affects linking executables only, i.e. `go test`.**
*The split described below no longer exists on the dev Mac.* As of 2026-12-11
`/Applications/Xcode.app` is Xcode 27.2 (`ld-27106.1`, `MacOSX27.2` SDK), the
same Xcode CI pins. The derived `SDKROOT` is now just harmless, but keep it:
the next Xcode/CLT skew will reintroduce the problem. Original diagnosis:
`xcode-select -p` pointed at `/Applications/Xcode.app`, which shipped `ld-1267`
(Jun 2026) and SDKs only up to `MacOSX26.5`. But `xcrun --show-sdk-path`
resolves to the *Command Line Tools* SDK, `MacOSX27.0`, whose `.tbd` stubs
declare `arm64e.x1` slices that the older `ld` cannot parse:

    ld: multiple errors: tapi error: malformed file
    .../MacOSX27.0.sdk/usr/lib/libresolv.9.tbd:4:20: error: unknown architecture
                       arm64e.x1-macos, arm64e.x1-maccatalyst ]

So the build mixes Xcode's old linker with the CLT's newer SDK. Fixed by the
Makefile setting `SDKROOT` to the SDK belonging to whichever developer dir
`xcode-select -p` reports, pairing the linker with its own SDK. It is derived,
not hardcoded to `/Applications/Xcode.app`: if the active dir is the Command
Line Tools that path doesn't exist and nothing is set, which is correct — the
CLT's `ld` and SDK already match each other.

This affects `go test` and anything else that links a Mach-O executable.
`-buildmode=c-archive` does **not** link, so `make libtailscale.a` needs only
`GOTOOLCHAIN` — which is why a release can be cut without ever noticing this.

**Verified 2026-12-11 on arm64 with no env vars exported at all**
(`tailscale.com v1.106.4`, go1.27.4):
- `make libtailscale.a` produces a 54114176-byte archive.
- `make test-go` reports `ok github.com/tailscale/libtailscale` with no `ld`
  warnings.

The archive was 50368736 bytes at v1.104.x. The ~3.7 MB of growth came in with
1.106, and nobody has yet checked whether a new `ts_omit_*` tag would recover
it. All 12 tags in `TS_OMIT_TAGS` still exist in v1.106.4.

`make test` is `test-go` plus `test-ruby` and `test-swift`. `test-ruby` runs
`bundle exec rake test` whenever `bundle` is on `PATH`. It fails with
`Bundler::GemNotFound` (`rake-compiler`, `minitest`) until you run
`cd ruby && bundle install`. That failure is a local Ruby setup issue, not a
Go or merge problem. For the library itself, `make test-go` is the target.

`make test-go` is deliberately **untagged**, matching `test.yml`'s
`go test -v ./...`. Building `./...` with `TS_OMIT_TAGS` does not compile — `tsnetctest`
and `tstestcontrol` reach `tailscale.com/ssh/tailssh`, which under
`ts_omit_ssh` fails with `*ipnlocal.LocalBackend does not implement
ipnLocalBackend (missing method GetSSH_HostKeys)`. The tagged configuration is
what the release jobs build, and that is where it gets exercised.

If you invoke `go test` / `go build` by hand rather than through `make`, you
also want `MACOSX_DEPLOYMENT_TARGET=14.4` (the Makefile's `MACOS_TARGET`) and the matching
`-mmacos-version-min` CGO flags, or the link emits `ld: warning: object file
... was built for newer 'macOS' version (27.0) than being linked`. The `make`
targets set those themselves.

Two alternatives, neither taken: `sudo xcode-select -s
/Library/Developer/CommandLineTools` pairs the *newer* `ld-27037.1` with the
`MacOSX27.0` SDK and needs no env vars, but it's a global switch that also
changes what Decenza's own Qt builds compile against; or update Xcode so its
`ld` and SDK catch up to the CLT's.
