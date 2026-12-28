<p align="center">
  <img src="start-view.svg" width="112" alt="Start View">
</p>

<h1 align="center">Start View</h1>

<p align="center">The start page of the viewers and tools: the installed ones as tiles, one click starts one</p>

The start page of the viewers and tools: CAD View, PDF View, Part View, Photo View, CIQ View, FITS View,
GED View, MORSE Editor, CAN View, CAM View, Signal View, Build View, Flow View, Mosaic View, Seed View, TERM View and PC View as tiles, and the SEL tools behind one tile (SELstart), the installed ones with **Start**; a click starts
one in a window of its own.

**SELstart** is the same start page with the SEL tools only (SELforge, with the SELscope
debugger built in, SELtrace, Build View, Flow View, TERM View), built from the same sources. Start View has one tile for it, which starts
it from the script next to its own (`bin/sel-start.js`, in the packages too). The command
`sel-start` (or `start-view --set sel`) opens it without Start View, on a port of its own
(8091). The packages give it a shortcut of its own: SELstart in the Start menu (and on the
desktop when chosen) on Windows, a SELstart entry in the applications menu of the .deb; they do
not put `sel-start` on the PATH yet.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/View-Launcher-release/releases/latest); each carries everything it needs (Node.js
included):

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `start-view-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `start-view-<version>-win64.zip` | unzip anywhere, run `start-view.exe` |
| Debian, Ubuntu | `start-view_<version>_amd64.deb` | `sudo apt install ./start-view_<version>_amd64.deb`; the menu entry, `start-view` on the command line |
| any Linux | `start-view-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `start-view-<version>-macos-arm64.zip` | Start View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

The SHA-256 of every file is in the notes of the release.

The manual as PDF:
[View-Launcher-manual.pdf](https://github.com/ArkadiuszRaj/View-Launcher-release/releases/latest/download/View-Launcher-manual.pdf),
[View-Launcher-podrecznik.pdf](https://github.com/ArkadiuszRaj/View-Launcher-release/releases/latest/download/View-Launcher-podrecznik.pdf).

## Updates

Start View looks for a newer release of itself and offers it in its status bar and in **File › Update Start View**: it fetches it, checks it, installs it and starts it again on the same address. On Windows the installer can replace the files only once Start View is closed: it closes (other windows of it too, asked if open), runs `setup.exe /S` and starts again; its steps in `%LOCALAPPDATA%\start-view\start-view-upgrade.log`. The applications offer their own new versions as well (`upgrade/`: the same code in each), and Start View updates them from their tiles.

## Running it

```sh
start-view                  # opens the browser on the start page
start-view --app            # in a window of its own (Edge, Chrome, Chromium; else the browser)
start-view --no-open        # only the server: open the printed address yourself
start-view --host 0.0.0.0   # the page for the whole LAN: the applications linked from it
start-view --port 0         # on any free port (default: always 8090)
sel-start                   # SELstart: the SEL tools only, on port 8091 (the same options)
```

The page is always at <http://127.0.0.1:8090/>; a second `start-view` only opens it. Started
from the menu, it closes 15 s after its last window.

The page needs the **key** of the user who runs it (`~/.cache/start-view/key`,
`%LOCALAPPDATA%\start-view\key`, readable by that user only): `start-view` opens the page
with it (`/?k=…`), and the browser keeps it, so a bookmark of the bare address works there
afterwards. Without it the server answers nothing but the page's files: not another user of
the computer, not a web page (the requests of other sites and other host names are refused
as well), not a program that took the port first (a second start checks that the server
there knows the key). Deleting the file makes a new key at the next start.

## Using it

The window follows the family's interface manifest (`src/view-shell/docs/manifest-interfejsu.md`): the menu
bar **File**, **View**, **Help**, the tiles, the rail with the **Program** panel (a paragraph on what a program is and what it
does, from the tile's ⓘ) and the **Help** panel (the manual,
`docs/manual.md` and `docs/podrecznik.md`, **F1**), the status bar; by mouse and by finger
alike (44 px targets on a touch screen, the tooltip also for a held finger).

![The window of Start View](img/window.png)

- **a tile** per application: its icon, name, version and where it was found, what it opens;
  the keys **1** to **9** start (or open) the tiles in order
- **Start**: the application is started on a free port and opens its own page, in an app
  window when the start page runs in one (`--app`), else in the browser. It lives on its
  own from then on: it stops when its window is closed (15 s later), and survives the start
  page, which remembers it (`running.json`) and shows it running when opened again
- **Open** (once it runs): its own window in front (Windows), else its page in an app window of Edge, Chrome or Chromium, never a browser tab; **Stop**: ends it (its pages stop working);
  the log button: what it printed since it started (`~/.cache/start-view/logs/<name>.log`)
- **PC View** is a server, not a page of its own: when its systemd service runs (the `.deb`
  installs one on `:8080`), the tile says *running as a service* and **Open** goes there;
  else **Start** runs it for the start page, which opens its page and ends it when it ends
- an application that is **not installed** is greyed out, with the way to get it: its
  package, or the checkout built next to this one; **On GitHub** opens its latest release
  (else its repository)
- **Download** (when its repository has a release, made by `tools/mk_release.sh`): the
  package of the latest release for this system, the AppImage (Linux), the zip (Windows) or
  the tar.gz (macOS), fetched into `~/.local/share/start-view/apps/<command>/` (Windows:
  `%LOCALAPPDATA%\start-view\apps\<command>\`), kept only when its SHA-256 is the one of the
  release notes; no installation and no administrator. On macOS a release with the
  application's `<command>-<version>-macos-<arch>.zip` is installed from it instead:
  `<Name>.app` into `/Applications` (`~/Applications` when you may not write there), the
  program in its own window, not a page in the browser. One fetched before and older than the
  latest release gets **Update to x.y**, and so does one put in place by its installer (the
  Windows `setup.exe`, run again silently, for this user only; the `.deb` in `/opt/<command>`,
  by `pkexec apt-get`, the desktop asking for the password; the macOS application, from the
  `.zip` again), once it is stopped; one
  installed otherwise (a checkout, the PATH, an AppImage of yours) only a *x.y released* link. The release is looked for first in `<repository>-release` (a public
  repository of the releases only, where `tools/mk_release.sh` publishes when it exists: no
  token needed), read from GitHub's web pages as a browser reads them (View-Shell's
  `upgrade/server/web.ts`: the redirect of `releases/latest` gives the tag, `releases.atom` the
  notes with the SHA-256 table, the packages come from `releases/download/<tag>/<file>`), not
  from api.github.com, whose 60 questions an hour per address without a token ran out for every
  program behind one router; the answers are kept in `~/.cache/start-view/releases.json` and
  believed for 4 minutes and looked at again every 5 minutes (a new release reaches an open page
  by itself), F5 (⟳) and About's Check for updates ask at once. Only when there is no `<repository>-release`
  the repository itself is asked, by the API and only with a token (its limit, 5000 an hour, the
  only one said on the tiles), private for now: the token is `GITHUB_TOKEN`
  (or `GH_TOKEN`), `githubToken` of `apps.json`, else that of `gh auth token` (`gh auth
  login`). A fine-grained token needs only *Contents: read-only* of the repositories. Not
  offered on the page for the LAN
- **File › Update Start View** (and the button in the status bar, when its own repository has a newer release):
  the start page updates itself the way it was installed and starts again on the same port;
  the open pages reload. The AppImage: the new one fetched and renamed over it (the same
  path). The `.deb`: installed with `pkexec apt-get` (the desktop asks for the password;
  without pkexec the page gives the `sudo apt install` command). The Windows installer: its
  `setup.exe` run silently once the old server is gone. macOS: the new tar.gz unpacked and its
  `install.sh` run (for `/opt/start-view` through osascript: macOS asks for the password; none
  for `~/.local/opt/start-view`). Every package is checked against the
  SHA-256 of the release notes. A checkout (or a zip unpacked by hand) is not replaced: the
  status bar only says *Start View x.y released*. Applications started by the page that it
  would stop anyway (PC View run for it) stop with the update
- **File › Look for the applications again** (F5), **File › Add a folder of checkouts…** (one
  more folder of `checkouts` in `apps.json`)
- **View › Theme**, **View › Language**: light or dark, English or Polish (the browser's at
  first); both kept by the server (`prefs.json` in its cache folder, View-Shell's
  `server/prefs.ts`), so they stay after a start on another port or in another browser profile
- **Help › About Start View**: the version, how it was installed, the configuration
- the status bar: where the applications open, the update of Start View, the configuration
  file

### Where the applications are looked for

For each application, in this order, the first one found:

1. `command` in `apps.json` (below)
2. macOS: `<Name>.app` in `/Applications`, then in `~/Applications`
3. the command in `PATH` (`cad-viewer`, `selforge`, …: the `.deb` installs it in `/usr/bin`)
4. `/opt/<command>/bin/<command>` (the `.deb`; on macOS the `install.sh` of the tar.gz, or
   with `--user` `~/.local/opt/<command>/bin/<command>`)
5. Windows: the installer's `%LOCALAPPDATA%\Programs\<command>`
6. the package fetched from the GitHub Release (**Download**, above)
7. a checkout next to this one (and in the folders of `checkouts` in `apps.json`), built:
   `../CAD-View/bin/cad-viewer.js` with its `dist/`, run with the Node.js of the start page
8. Linux: `<command>-*.AppImage` in `~/Applications`, `~/.local/bin`, `~/bin`, `~/Downloads`
   (one in `~/Downloads` is not run before a click: its version is read from its name)

The version shown is the application's own `--version`. The look-up is repeated on every
refresh of the page (the ⟳ button), so an application installed meanwhile appears.

### Configuration (optional)

`~/.local/share/start-view/apps.json` (Windows: `%APPDATA%\start-view\apps.json`):

```json
{
  "checkouts": ["/home/arek/src"],
  "apps": {
    "pc-view": { "url": "http://nas.local:8080/" },
    "cad-viewer": { "command": "/srv/cad-view/bin/cad-viewer" },
    "selforge": { "command": ["/usr/bin/node", "/srv/SELforge/bin/selforge.js"], "args": ["--token", "x"] },
    "photo-viewer": { "hidden": true }
  },
  "githubToken": "github_pat_…"
}
```

- `checkouts`: more folders that hold the checkouts (`CAD-View`, `SELforge`, …)
- `command`: the program (or the program and its first arguments) of an application, before
  any look-up; `args`: more arguments, after the port and the address
- `url`: an application that already runs (a service on another computer): the tile only
  links to it
- `hidden`: not on the page (written by a tile's Hide the tile and View › Tiles too)
- `githubToken`: for the releases of the private repositories, when neither `GITHUB_TOKEN`
  nor `gh` gives one

### The page for the LAN

With `--host 0.0.0.0` (or an address of the computer) the start page is served to the
network and behaves as a server: the applications are started without a browser
(`--no-open`), bound to the same address, and the tiles link to them (`/go/<command>`,
which also starts one that is not running: a bookmark); **Stop** ends one, and all of them
end with the start page. The key is needed there too: `start-view` prints the address with
it (`listening on http://…:8090/?k=…`), to be opened once in each browser of the LAN. The
page goes over the network unencrypted, the key and SELforge's token with it, and the
applications are then reachable from the network too: use it on a trusted LAN only
(SELforge gives a shell).

## Development

`npm run dev` (vite on 4600, the server on 4610), `npm test` (unit tests), `npm run build`,
then `npm run test:e2e` (the window in Chromium with a mouse and on a tablet; `playwright-core`
and its Chromium, else the newest installed in `~/.cache/ms-playwright`, or
`VIEW_CHROMIUM=<path>`, `START_VIEW_CHROMIUM=<path>`) and `npm run screenshots` (the manual's
images in `docs/img`, run twice: the Help panel shows the previous ones). The code shared by the
family (the window, `shell/`; the update, `upgrade/`; the interface manifest) is the submodule
`src/view-shell/` (the View-Shell repository): after a clone, `git submodule update --init`.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences: its THIRD-PARTY-NOTICES.


The interface manifest of every program of the family (the menus, the toolbars, the zones of the window, touch): src/view-shell/docs/manifest-interfejsu.md (the View-Shell repository).
