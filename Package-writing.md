<img src="img/banner/packages.jpg" alt="WRITE PACKAGES" width="1000">
This is how packages for **ZETA** get made on HaliadeSYS: the recipe, the
toolchain, the rules the packager enforces for you, and the flow from
"upstream released something" to "installed on the system".

## The two repositories

Everything lives in two git repos:

| Repo | Contains | Consumed by |
|---|---|---|
| `zeta-constructs` | payload tarballs + the `package.lua` currently being staged | zeta downloads payloads from its raw URLs |
| `zeta-index` | one `packages/<name>/package.lua` per package, plus the generated `packages/index.lua` | `zeta -Localize`, `zeta -Provide`, dependency resolution |

A **recipe** is a local file (mine live in `~/haliade-work/recipes/`) that
`zeta-makepkg` consumes to *produce* the pair: a payload tarball in
constructs and a `package.lua` you copy into the index. Recipes are not
committed anywhere by default, the manifest that ships is the record.

Packages can also live **outside** both repos: the `python` package points
at `zeta-nemesis`, `pip-generator` points at `declarative-plugins`. The
manifest in the index just carries a raw URL, it does not care which repo
serves it. Keep versions in sync by hand across such mirrors.

## Recipe anatomy

A recipe is a Lua table. An annotated real one (meson build):

```lua
return {
  name           = "power-profiles-daemon",
  version        = "0.30",
  summary        = "Makes power profiles management available over D-Bus (laptops)",
  url            = "https://gitlab.freedesktop.org/upower/power-profiles-daemon/-/archive/0.30/power-profiles-daemon-0.30.tar.gz",
  sha256         = "90f2c95024861d9f4062abedd514084939224e7a49edd468f001af7260ec8e6c",
  deps           = { "glib", "systemd-libs", "polkit", "libgudev", "python-gobject" },
  build_system   = "meson",
  configure_args = { "--buildtype=release", "--libdir=/usr/lib", "-Dtests=false", "-Dgtk_doc=false" },
  test           = "test -x ${DESTDIR}/usr/libexec/power-profiles-daemon"
    .. " && grep -q switch-profile ${DESTDIR}/usr/share/polkit-1/actions/power-profiles-daemon.policy",
}
```

| Field | Notes |
|---|---|
| `url` | upstream **source** tarball (not the constructs payload) |
| `sha256` | of exactly that file, take it from PyPI/gitlab/github digests, don't guess |
| `deps` | zeta package names; the closure check polices this (below) |
| `archive_format` | only `gz` or `xz` are accepted; the recipe validator refuses anything else |
| `build_system` | `meson`, `autotools`, or `custom` |
| `configure_args` | passed to meson/autotools setup |
| `build_script` | for `custom`: a shell script beside the recipe, run from the extracted source root with `$DESTDIR` set |
| `test` | shell chain run against the staged tree before packaging, treat it as the contract |

The source is extracted into a work dir; if the tarball has a single
top-level directory, the build script runs *inside* it.

## Building

```sh
env PATH=/home/gretagen/.local/bin:/usr/bin:/bin \
    PKG_CONFIG_PATH=/home/gretagen/haliade-work/pkgconfig \
    zeta-makepkg ~/haliade-work/recipes/<name>.recipe \
    --output ~/zeta-constructs \
    --repo https://raw.githubusercontent.com/gretagen/zeta-constructs/refs/heads/main \
    --no-index --force
```

The pipeline is: fetch → extract → build into a stage → **clean_stage** →
test → dependency-closure check → tarball + `package.lua` in the output
dir.

Two rules learned the hard way:

* **`--libdir=/usr/lib`, always.** Meson defaults to `lib64` on this host,
  but the distro (and every `pkg-config` search path) is `/usr/lib`.
* For `custom` builds, install with `install -m 755`/`cp -a` into
  `$DESTDIR/usr/...` ,never touch the real root from a build.

## clean_stage: the packager is init-agnostic, like it or not

Before testing, the toolchain **purges init files from the stage**:

* directories: `usr/lib/systemd`, `etc/systemd`, `etc/init.d`, `etc/rc.d`,
  `lib/rc`, `usr/lib/rc`, `etc/runlevels`
* files: `*.service`, `*.timer`, `*.socket`, `*.path`, `*.mount`,
  `*.target`, `*.automount`, `*.device`, `*.slice`, `*.scope`
* **exemption**: `.service` files containing a `[D-BUS Service]` header are
  dbus activation files and survive (a non-systemd system still needs
  those)

So a package can never enable, start, or even *mention* an init. Daemon
packages ship the binary; **the service file is local config** the admin
writes under `/etc/dinit.d/`, e.g.:

```
# /etc/dinit.d/connmand — mirrors OpenRC: no daemonize, after dbus.
type = process
command = /usr/sbin/connmand -n
smooth-recovery = yes
log-type = buffer
depends-on: dbus
```

then symlink into `/etc/dinit.d/boot.d/` to enable. This keeps every
package portable across iniswap (dinit ↔ systemd ↔ shepherd ↔ runit ↔
openrc).

Upstream systemd units in the build are not an error to fix — pass
`-Dsystemdsystemunitdir=no` (or equivalent) so they never get generated,
rather than fighting the purge.

## deps and the dependency closure

After the test, `zeta-makepkg` reads every ELF `NEEDED` entry in the payload
and requires each to map to a **declared** dep:

```
error dependency closure check failed -- undeclared providers: libgudev-1.0.so.0 (provided by undeclared libgudev)
```

Fix by adding the provider package to `deps`. Scripts (python/shell) are
invisible to this check — declare their needs explicitly anyway (e.g.
`python-gobject` for `powerprofilesctl`).

### The lib-only trap

Many older packages in the index shipped **only the `.so`** — no headers,
no `.pc`. The package works at runtime but nothing can *build* against it:

```
Package 'libseat', required by 'wlroots-0.20', not found
```

If a build dies on a missing `.pc`/header, check the provider's payload:

```sh
tar -tzf ~/zeta-constructs/packages/<name>/<name>-<ver>.tar.gz | grep -cE "\.pc$|include/"
```

Zero means repack it: same upstream, full `make/meson install` (or manual
`install` of header + generated `.pc`), **version bumped as `X.Y.Z-2`**
(seatd 0.9.3 → 0.9.3-2, nettle → 1.0-2). Also pin backends explicitly when
auto-detection differs from the old payload (`-Dlibseat-logind=systemd`
vs `auto` picking elogind), the dep list must stay truthful.

## The test contract

`test` is a shell string against the stage; `${DESTDIR}` is the stage root.
Three tiers, from cheapest to fancier:

1. **Structural**: `test -x`, `test -f`, `grep -q` for the strings that
   matter (a renamed flag, a path the runtime depends on).
2. **Staged functional runs**, possible when the program resolves its
   assets relative to itself (zeta's launcher finds
   `../lib/zeta/zeta.lua`, so `${DESTDIR}/usr/bin/zeta -Help` runs *from
   the stage*).
3. **Behavioral unit tests**, embed a `lua -e` program that `require`s the
   staged module and drives it against a fake host API. The
   pip-generator tests, for instance, fake `sync.shell`/`shell_output`/
   `read_file`/`change` and assert the exact commands a plan would run
   (`pip install --break-system-packages requests==2.31.0`), that removals
   never touch undeclared packages, that upgrades don't uninstall what the
   add just pinned. Note the escaping rules: the program sits in a shell
   single-quoted argument, so it may not contain `'`; long strings
   (`[[...]]`) keep package.lua readable.

For python payloads, `ast.parse(open("...").read())` is a litter-free
syntax check (`py_compile` writes `__pycache__` into the stage; `/dev/null`
as target is refused since 3.14).

## Python packages

* Use the **sdist** (`.tar.gz`): the extractor only understands tar
  archives; a `.whl` (zip) hard-errors.
* A pure-python "build" is often just file copying: `src/pip` →
  `usr/lib/python3.X/site-packages/`, plus a hand-assembled
  `<name>-<ver>.dist-info/`, `METADATA` copied from the sdist's own
  `PKG-INFO`, plus `WHEEL`, `entry_points.txt`, and a `RECORD` you can
  generate with a few lines of python (`sha256` urlsafe-base64, no padding).
* pip reads its own version through `importlib.metadata`, so the
  dist-info is not optional.
* Console scripts = a `#!/usr/bin/python3` shim importing
  `pkg._internal.cli.main:main` (check `[project.scripts]` in pyproject
  for the exact set).
* The system interpreter carries a PEP 668 `EXTERNALLY-MANAGED` marker:
  declarative/system installs need `--break-system-packages` (accepted by
  both `install` and `uninstall`).

## Publishing flow

1. Build (above). `package.lua` lands next to the tarball in constructs.
2. Move the manifest to the index and drop the constructs copy:

   ```sh
   mkdir -p ~/zeta-index/packages/<name>
   cp ~/zeta-constructs/packages/<name>/package.lua ~/zeta-index/packages/<name>/
   rm ~/zeta-constructs/packages/<name>/package.lua
   zeta-makepkg --index --output ~/zeta-index    # regenerates index.lua
   ```

3. Commit **`git add -A` before `git pull --rebase`** — the rebase refuses
   to run with unstaged changes, and `index.lua` regenerations conflict
   easily. Push both repos (`git@github.com:gretagen/...`).
4. Install: `doas zeta -Provide <name>` — or `-ReProvide` when the ledger
   says it is already provided (upgrades). Then smoke-test for real:
   binary runs, `--version`/help output, and where meaningful, the actual
   feature (`zeta -List` after upgrading zeta itself, `powerprofilesctl
   set` after packaging PPD).

### Version etiquette

* Normal update: bump the third digit (0.18.2 → 0.18.3).
* Re-pack of the *same* upstream (adding a dev payload, fixing contents):
  append `-2` (0.9.3 → 0.9.3-2).
* Never change a shipped tarball under an existing name+version — the
  sha in the index would lie.

## Pitfalls appendix

| Symptom | Cause / fix |
|---|---|
| meson puts things in `usr/lib64` | missing `--libdir=/usr/lib` |
| `recipe "x": archive_format must be "gz" or "xz"` | validator whitelist; `.tar.zst` was packed externally, use gz |
| `Package 'foo', required by 'bar', not found` | lib-only trap — repack provider with dev payload (`-2`) |
| closure: `undeclared providers: libX.so.0` | add the provider to `deps` |
| `clean_stage: removed N blocked file(s)` | you shipped init files; convert them to build options (`-Dsystemdsystemunitdir=no`) |
| `cannot pull with rebase: You have unstaged changes` | `git add -A` + commit first, then rebase |
| push rejected `fetch first` | the index/constructs remote moves often; pull --rebase, retry |
| extract fails on a `.whl` | toolchain is tar-only; take the sdist |
| `FileExistsError: /dev/null is a non-regular file` | py_compile on 3.14; use `ast.parse` |
| works as root, fails as user (or vice versa) | origin caches in `/var/tmp/zeta` are per-UID; match how the user invokes zeta |
