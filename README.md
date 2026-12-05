# mate-panel 1.29.2 — custom build (`mate-panel-custom`)

Patched **MATE Panel 1.29.2** source tree, maintained on branch
[`mate-panel-custom`](https://github.com/pasu11/mate-panel/tree/mate-panel-custom).

This branch is the stock upstream tarball `mate-panel-1.29.2` plus **two small,
self-contained patches**:

1. **cleaner Places menu** — no dead `Network` entry, no `Connect to Server` entry;
2. **builds against mate-desktop 1.28** — so the panel can be built and shipped
   on a distro that still has 1.28 libraries (no 1.29 API required).

Everything else is untouched upstream code.

| | |
| --- | --- |
| Upstream version | 1.29.2 |
| Diff vs upstream | 4 files, +18 / −19 lines |
| Extra requirement | none (works with mate-desktop ≥ 1.28.0) |
| License | GPL-2.0-or-later / LGPL-2.0-or-later (unchanged) |

---

## What changed vs. `mate-panel-1.29.2`

```text
 mate-panel/libpanel-util/panel-launch.c | 12 ++++++++++++
 mate-panel/panel-menu-items.c           | 18 ------------------
 mate-panel/panel-run-dialog.c           |  5 +++++
  meson.build                            |  2 +-
 4 files changed, 18 insertions(+), 19 deletions(-)
```

### 1. Places menu: drop `Network` and `Connect to Server`

**File:** `mate-panel/panel-menu-items.c`

The *Places* menu no longer shows:

* **Network** — the `network://` bookmark
  (`PANEL_ICON_NETWORK`, *"Browse bookmarked and local network locations"*);
* **Connect to Server** — the `caja-/nautilus-/nemo-connect-server` launcher
  (`PANEL_ACTION_CONNECT_SERVER`);
* the separator that was only there to fence off those two entries.

Reason: the `Network` entry is dead weight on systems without a `network://`
GIO backend (it just opens an empty view), and the *Connect to Server* entry
depends on a file manager's helper binary being installed. With both gone the
menu goes straight from local volumes to bookmarked remote locations and,
when installed, *Search for Files*.

The *Connect to Server* action itself is **not** removed from the panel
(`panel-action-button.c` still provides it for anyone who adds that button to
the panel); only the automatic entry in the Places menu is dropped.

### 2. Build against mate-desktop 1.28

**Files:** `meson.build`, `mate-panel/libpanel-util/panel-launch.c`,
`mate-panel/panel-run-dialog.c`

Upstream 1.29.2 hard-requires `mate-desktop-2.0 >= 1.29.1`, because it uses the
new systemd-scope helper introduced in that release:

```c
mate_start_systemd_scope (app_name, pid, ...);
```

This build lowers the requirement and makes the use of that API optional at
compile time:

* `meson.build` — `mate_desktop_dep` version floor changed
  `>= 1.29.1` → `>= 1.28.0`;
* `panel-launch.c`, `panel-run-dialog.c` — `<libmate-desktop/mate-systemd.h>`
  and every `mate_start_systemd_scope()` call are wrapped in
  `#if MATE_DESKTOP_CHECK_VERSION (1, 29, 1)`. On 1.28 the code compiles to
  `(void) app_name;` / `(void) fallback_exec;` (`(void) locale_command;` is not
  needed — the variable is used by the `g_spawn` call) and spawned processes
  simply are not placed in a dedicated systemd scope.

Result: identical panel behaviour on 1.29+ (scopes still used), and a clean
build on 1.28 (processes inherit the panel's cgroup instead of their own scope).

### Full patch set

The same changes are available as plain patch files in
[`patches/`](patches):

* [`0001-places-menu-remove-network-and-connect-to-server.patch`](patches/0001-places-menu-remove-network-and-connect-to-server.patch)
* [`0002-build-with-mate-desktop-1.28.patch`](patches/0002-build-with-mate-desktop-1.28.patch)

They apply with `patch -p1` against a clean 1.29.2 tree.

and the full commit diff is
[`master...mate-panel-custom`](https://github.com/pasu11/mate-panel/compare/master...mate-panel-custom).

---

## Building

Dependencies are the stock ones (GTK+ 3.24, mate-desktop ≥ 1.28, dconf,
libwnck, libxrandr, wayland/x11 libs, …). Disable optional docs to keep the
build lean:

```bash
meson setup build . --prefix=/usr \
  -Dhelp=disabled -Dgtk-doc=disabled -Dintrospection=disabled
ninja -C build
sudo ninja -C build install
```

The `mate-panel/mate-submodules` directory is a git submodule; fetch it first:

```bash
git submodule update --init --recursive
```

(It is only needed for the XEmbed/sniffer library shipped alongside the panel.)

Then restart the panel:

```bash
mate-panel --replace &
```

Installing overwrites the distro package (`pacman -S mate-panel` files on Arch),
so keep a note of the package version if you want to roll back.

### Release assets

Each release on this branch contains a self-contained source tarball
(`mate-panel-1.29.2-custom.tar.gz`) that already includes the submodule
sources, so it can be unpacked and built without `git submodule update`.

---

## Notes / caveats

* Tested on Arch Linux, built from this tree with `meson` + `ninja`,
  linked against mate-desktop 1.28.x.
* The systemd-scope integration is silently disabled on mate-desktop 1.28.
  If you need per-application scopes (e.g. for systemd-oomd accounting or
  `systemd-run` style unit tracking), you need mate-desktop 1.29.1+ — the
  `#if` guard re-enables the upstream code automatically.
* No upstream bug fixes are backported here beyond what 1.29.2 contains; this
  branch tracks upstream and only carries the two patches above.

## License

Same as upstream mate-panel: the panel itself is GPL-2.0-or-later, the
`libmate-panel-applet` library is LGPL-2.0-or-later. See `COPYING`,
`COPYING.LIB` and `COPYING-DOCS`.

Upstream project: <https://github.com/mate-desktop/mate-panel>
