# Building from Source

This page takes you from a clean computer to Moonfin packages you can put on a Samsung or LG TV. You don't need Samsung's development kit to build, and LG's packaging tool comes from npm. Windows, macOS and Linux all work.

For ready-made packages instead, see [Installation and Sideloading](Installation-and-Sideloading).

## What you need

| Tool | Version | Notes |
|---|---|---|
| Node.js | The current LTS release (20.19 or newer) | Comes with npm. The builds run on `lts/*` in CI |
| Git | Any recent version | To get the code |
| The webOS CLI | Any recent version (CI uses 3.2.5) | For LG packages: `npm install -g @webos-tools/cli` |
| A terminal | Terminal on macOS and Linux, PowerShell on Windows | |

That's the whole list for packages to sideload with Apps2Samsung or onto an LG. Signing a Samsung package yourself, Fire TV and Xbox need more, which their sections below cover.

## Step 1: Install Node.js and Git

- **Windows:** download the LTS installer from [nodejs.org](https://nodejs.org/) and run it with the defaults. Then install [Git for Windows](https://git-scm.com/download/win). Open a new PowerShell window afterwards.
- **macOS:** with Homebrew, `brew install node git`. Or use the installers from the same two sites.
- **Linux:** your distribution's `nodejs`, `npm` and `git` packages, as long as Node is 20.19 or newer. `nvm` or `fnm` are the easy way to get a current LTS on older distributions.

Check it worked:

```bash
node --version
npm --version
git --version
```

## Step 2: Get the code and install

```bash
git clone https://github.com/Moonfin-Client/Smart-TV.git
cd Smart-TV
npm install
```

This one install covers every platform. It also patches the renderer (`scripts/patch-renderer.mjs`) and copies the book reader and subtitle workers into `public/`. That takes a minute or two the first time and needs internet.

## Step 3: Build

```bash
# Samsung, unsigned, for Apps2Samsung
npm run package:tizen -- --unsigned

# LG
npm run package:webos

# Fire TV (Vega OS), needs the Vega SDK on the PATH for the package step
npm run package:vega

# Xbox, on Windows with the Visual Studio Build Tools and their UWP workload
npm run package:xbox
```

The packages land in `out/`:

- Samsung: `Moonfin_Tizen_Regular_v<version>.wgt`. The Oblong file on the Releases page is the same package with `packaging/tizen/icon-oblong.png` as its launcher icon, which the release workflow swaps in.
- LG: `Moonfin_webOS_v<version>.ipk`
- Fire TV: `Moonfin_Vega_v<version>.vpkg`
- Xbox: `Moonfin_Xbox_v<version>.msix`, with the dependencies a console needs under `xbox/shell/Moonfin.Xbox/AppPackages/`

They are built the same way as the files on the [Releases page](https://github.com/Moonfin-Client/Smart-TV/releases). The released Samsung files are unsigned like `--unsigned` makes them, which is what Apps2Samsung expects. See [Installation and Sideloading](Installation-and-Sideloading) for which variant a TV needs.

Each Samsung and LG package carries two bundles of the app, and the boot page (`scripts/bootPage.mjs`) picks one at launch: the modern one on Chrome 94 and newer (Tizen 7 and up, webOS 23 and up), and an ES5 one below that, down to Chrome 38 (webOS 3 and Tizen 3).

The packages carry Moonfin's own app ids (`org.moonfin.webos`, `MoonfinApp.moonfin`, `org.moonfin.androidtv` and `Moonfin.Xbox`), so they install over an installed Moonfin and keep its sign-in and settings. For a build that sits next to it instead, see the test builds under Advanced below.

## Putting a build on your TV

### LG

The Developer Mode app on the TV has to be on with Key Server enabled (steps under [Installation and Sideloading](Installation-and-Sideloading#simple-developer-mode-plus-dev-manager-desktop)). Then, once per TV:

```bash
ares-setup-device
```

Answer the questions: name the device `tv`, give the TV's IP address, and paste the passphrase from the Developer Mode app. After that, every build goes on with:

```bash
ares-install --device tv out/Moonfin_webOS_v<version>.ipk
ares-launch --device tv org.moonfin.webos
```

### Samsung

The simplest way is to feed the `.wgt` you built with `--unsigned` to **Apps2Samsung**, exactly as with a downloaded release. No Samsung tooling needed.

To install from the command line instead, you need Samsung's tooling and a certificate for your TV:

1. Install the [Tizen extension for VS Code](https://samsungtizenos.com/) (Tizen Studio is retired but an existing install works too). It brings the `tizen` and `sdb` commands and the Certificate Manager.
2. Turn on Developer Mode on the TV with your computer's IP (Apps screen, press 1 2 3 4 5), restart the TV, then connect: `sdb connect <tv ip>`. `sdb devices` should list it.
3. Make a certificate with Certificate Manager while the TV is connected, so it can fill in the TV's device id (DUID). Sign in with a Samsung account when asked. Name the profile `Moonfin`, which is the profile the build signs with.
4. Build and sign, then install and launch:

```bash
npm run package:tizen
tizen install -n out/Moonfin_Tizen_Regular_v<version>.wgt -t <device name>
tizen run -p MoonfinApp.moonfin -t <device name>
```

Two things that cost people time: `tizen install -t` wants the **device name** from the third column of `sdb devices` (something like `UN32H5000FFXZA`), not the `ip:port` from the first column. And retail TVs refuse most `sdb shell` commands, so the line `successfully launched pid = N` is the only confirmation you get from the tools. Look at the TV.

### Fire TV (Vega OS)

The app is built for Vega, made ready to run from `file:///pkg/assets`, then copied into the React Native shell under `vega/shell/` and packaged with Amazon's Vega SDK. The SDK only supports Ubuntu 20.04 to 24.04 and macOS, so on another distribution run it inside an Ubuntu container (distrobox works). Install it with `curl -fsSL https://sdk-installer.vega.labcollab.net/get_vvm.sh | bash` and `source ~/vega/env`. The virtual device can't run WebView apps on Linux, so a stick is the only way to test.

1. On the stick: Settings > My Fire TV > About, press select seven times on the device name, then Developer options > Developer Mode. Run `vega devmode login` and `vega devmode enable-device --code <the six digits>`. Turning Developer Mode off again needs a factory reset.
2. Developer Options > Connection Mode > TCP/IP, then `vega exec vda connect <stick ip>:5555` and `export VEGA_SERIAL=<stick ip>:5555`.
3. Build, install and launch:

```bash
MOONFIN_FLAVOR=release node vega/build.mjs --launch
```

An install replaces the Moonfin on the stick, so `--install` and `--launch` want `MOONFIN_FLAVOR=release` spelled out. `MOONFIN_FLAVOR=test` installs `org.moonfin.solidtv` beside it instead. `node vega/build.mjs --no-vpkg` stops once the app is in `vega/shell/assets/`, which is all a machine without the SDK can do. Logs come from `vega exec vda shell 'loggingctl log -v org.moonfin.androidtv -f'`, though only the shell's own console reaches it, not the page's. A Debug build (`--debug`) exposes Chrome DevTools on port 9229 through `vega exec vda forward tcp:9229 tcp:9229`, but Debug builds abort after about eight minutes on screen, so test playback on Release.

### Xbox

The app is built for Xbox into the UWP host under `xbox/shell/Moonfin.Xbox/www/`, which serves it to a WebView2 from the package, and the host is built into an `.msix` with MSBuild. That last step needs Windows with the [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/) and their Universal Windows Platform workload. `node xbox/build.mjs --no-msix` stops once the web app is in place, which works on any system.

The package is signed with the certificate in `MOONFIN_XBOX_PFX` (password in `MOONFIN_XBOX_PFX_PASSWORD`), or with a throwaway one the script makes and keeps in `xbox/.cert`, which is all sideloading needs.

1. Put the console in Developer Mode (the Xbox Dev Mode Activation app from the Store, with a Partner Center developer account) and turn on the Device Portal under Dev Home > Remote Access. Note the address it shows.
2. Build, install and launch in one go:

```bash
MOONFIN_FLAVOR=release node xbox/build.mjs --debug --install <console ip>
```

An install replaces the Moonfin on the console, so `--install` wants `MOONFIN_FLAVOR=release` spelled out, and `MOONFIN_FLAVOR=test` installs `Moonfin.Xbox.SolidTV` beside it instead. `--debug` makes a Debug build whose version counts up on every install, so it goes on over the copy already there and the sign in survives, and it exposes the page to Edge's remote DevTools through the Device Portal. `node xbox/console.cjs <console ip> install|launch|close|press|screenshot` drives a console by itself. `--tester` makes the Release package to hand to testers, `--store` the upload for the Microsoft Store, and `--dev-url <url>` a Debug package that loads the app from a dev server (`PLATFORM=xbox TARGET=modern npx vite --host`) instead of the package, so changes show on the console as they are saved.

### Looking inside the app on a TV

- **LG:** on a TV in Developer Mode, `ares-inspect --device tv --app org.moonfin.webos --open` opens the app in the Web Inspector.
- **Samsung:** a retail set can still be inspected. With the app closed, `TV=<tv ip> tools/samsung.sh MoonfinApp.moonfin` debug-launches it and forwards its DevTools port to `localhost:9222`. The script runs `sdb` from `~/tizen-studio/tools/`.
- `tools/cdp.mjs` drives the app over its DevTools port with `eval`, `keys`, `logs`, `shot`, `profile`, `trace` and `bench`, for example `CDP=http://localhost:9222 node tools/cdp.mjs eval "document.title"`. Chrome 38 only takes ES5 in `eval`.
- The app sets `window.__moonfin` with `getActivePage`, `getStore`, `auth`, `router` and `renderer`, for poking at its state from DevTools.

## Development server

```bash
npm run dev                             # serves the app with the webOS platform code
PLATFORM=tizen TARGET=modern npx vite   # the same with Tizen's
```

Open the address it prints in a desktop browser. The platform is selected through `PLATFORM`, so the dev server runs the same platform code the packaged app uses. See [Development](Development) for how that abstraction works.

A browser dev server is subject to CORS restrictions that packaged `.wgt` and `.ipk` builds aren't, so some server requests behave differently there than on a TV. Focus behavior, performance and video don't fully reproduce on a desktop either. Test on real hardware before calling something done.

## Checks before a pull request

```bash
npm run check
```

That runs every `*.check.mjs` under `src` and `scripts`. CI also builds the ES5 bundles and parses every file in them (`node scripts/check-legacy-js.mjs dist/webos-legacy dist/tizen-legacy`), which fails on any syntax the oldest TVs can't read.

<details>
<summary><b>Advanced:</b> the two bundles, and test builds</summary>

The bundles a package carries also build on their own:

```bash
npm run build:webos          # dist/webos-legacy, ES5 for Chrome 38
npm run build:webos:modern   # dist/webos-modern
npm run build:tizen          # dist/tizen-modern, for Tizen 7 and newer
npm run build:tizen:legacy   # dist/tizen-legacy, for Tizen sets older than 7
```

`NOMIN=1` skips minification, for readable stack traces on the TV. `npm run fonts` regenerates the font atlases after a font or character set change, and `npm run icons` the WebP icons.

`MOONFIN_FLAVOR=test` builds side-by-side ids instead of Moonfin's own (`org.moonfin.solidtv` on webOS and Vega, `MnfnSolid1.Moonfin` on Tizen, `Moonfin.Xbox.SolidTV` on Xbox), with "SolidTV" in the title, so a test build sits next to an installed Moonfin. `MOONFIN_FLAVOR=test npm run package:webos` makes `out/org.moonfin.solidtv_<version>_all.ipk`, and `MOONFIN_FLAVOR=test npm run package:tizen` makes `out/MoonfinSolidTV.wgt`. webOS ties a service to its app's id, so the test ipk goes without the Luna service, and with it the TLS fallback, the relaunch after an update and the Developer Mode renewal.

</details>

<details>
<summary><b>Advanced:</b> signing the Samsung package with your own certificate</summary>

Only needed if you want the build itself to produce a signed package, to install with Samsung's tools. It requires the Tizen CLI and a signing profile created with the Certificate Manager.

```bash
npm run package:tizen
```

Without `--unsigned`, packaging signs with the Tizen CLI profile named `Moonfin`. If your setup differs, point it at the right places:

| Variable | Purpose |
| --- | --- |
| `TIZEN_SIGN_PROFILE` | Signing profile name (default `Moonfin`) |
| `TIZEN_CLI` | Full path to the `tizen` command (default `~/tizen-studio/tools/ide/bin/tizen`) |

There's no fallback. Without the CLI or the profile the signing step fails, and `--unsigned` is the way to a package without them.

</details>

<details>
<summary><b>Advanced:</b> the Homebrew Channel manifest</summary>

`npm run package:webos` also writes `out/org.moonfin.webos.manifest.json` with the new version and the SHA-256 of the `.ipk`. The release workflow uploads it with every release, and it's what the webOS Homebrew Channel catalog reads.

</details>

<details>
<summary><b>Advanced:</b> in-app updates</summary>

Samsung and LG packages get the in-app update loader when two variables are set: `MOONFIN_OTA_URL`, where the release files are downloaded from (the release tag goes after it), and `MOONFIN_OTA_PUBLIC_KEY`, the PEM file the TV checks updates against. With `MOONFIN_OTA_SIGNING_KEY` set to the matching private key, packaging also writes `moonfin-ota-tizen.json` and `.bin`, or the webOS pair, to `out/`. Without the variables, or without the public key file, a package comes out without the loader.

The release workflow sets the URL to the repository's release downloads and the public key to `scripts/ota/public.pem`, and on tagged builds it signs with the `MOONFIN_OTA_SIGNING_KEY` secret and attaches the update files to the draft release. TVs only see an update once the release is published.

An update replaces the app's code, its translations, and the images, fonts and other files that changed. One `.bin` holds both bundles, every language and every packaged file, and a TV keeps only the bundle it runs, its own language and the files that differ from its package. A TV takes an update only when the rest of its package, the manifests and permissions, the service, the boot page and the update loader, is the same as in the release that made it. Anything else needs the new file installed, and so does the first move from a Moonfin version made before the SolidTV rebuild, whose loader can't take these updates. `npm run check ota` runs the update checks.

</details>

## Troubleshooting

**`ClassNotFoundException: org.tizen.ncli.ide.shell.Main`, or a path containing `\\..\..\..\sdk.info`**

The Tizen CLI works out where it's installed from the path it was started with, and looks for `sdk.info` relative to that. If it's started by name rather than by full path, it searches from the wrong folder and can't load its own libraries. The build always calls it by full path, `~/tizen-studio/tools/ide/bin/tizen` unless `TIZEN_CLI` says otherwise, so if your Tizen tooling is somewhere else, setting `TIZEN_CLI` to its full path will fix it. You can also skip it entirely with `--unsigned`, since the CLI is only used for signing.

**`npm run package:tizen` fails at the signing step**

It signs with the Tizen CLI and the `Moonfin` profile unless told not to. For normal sideloading with Apps2Samsung you want `npm run package:tizen -- --unsigned`, which needs neither.

**`There is no <x> target` from `tizen install`**

You passed the `ip:port` from `sdb devices`. Pass the device name from the third column instead.

**`ares-install` says the device is unreachable**

Key Server is off in the Developer Mode app, or the passphrase changed after the TV restarted. Run `ares-setup-device` again with the current passphrase.

**Build fails on Windows**

Make sure you are building from current `main`. The build scripts set their platform through Node and packaging calls the webOS and Tizen tools the Windows way, so PowerShell works as it is. If `ares-package` or `tizen` isn't found, install the webOS CLI globally with npm and point `TIZEN_CLI` at `tizen.bat`.
