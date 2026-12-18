# Installation and Sideloading

Fire TV sticks running Vega OS get Moonfin from the [Amazon Appstore](https://www.amazon.com/Moonfin/dp/B0H76BG3DW), and Xbox consoles from the [Microsoft Store](https://apps.microsoft.com/detail/9plb327dd51d). Samsung and LG don't carry it in their TV app stores, so there it is installed by **sideloading**: putting the app on the TV yourself. That sounds technical, but on the TVs it comes down to a few clicks with the right tool. This page gives the easiest route for each device first, then the alternatives.

Once it's installed, [Getting Started](Getting-Started) walks you through connecting to your server.

## Which TV do I have?

| Brand | Works on | Where to check |
|---|---|---|
| **Samsung** (Tizen) | 2017 models and newer, Tizen 3.0 and up. 2016 models (Tizen 2.4) stop at [3.1.1](https://github.com/Moonfin-Client/Smart-TV/releases/tag/3.1.1) | Settings > Support > About This TV. The model year is the letter in the model code, and the Tizen version is shown in the Software Version line on newer sets |
| **LG** (webOS) | 2016 models and newer, webOS 3.0 and up | Settings > General > About This TV (or Support > TV Information). Look for the webOS version |
| **Fire TV** (Vega OS) | Fire TV sticks that run Vega OS: the Fire TV Stick 4K Select, the Fire TV Stick HD (2026) and the Fire TV Stick 4K (3rd generation) | Settings > My Fire TV > About. A Vega stick shows a Vega OS version there. Older sticks and Fire TV cubes run Fire OS and get the Moonfin Android TV app from the same Amazon Appstore listing instead |
| **Xbox** | Xbox One, One S, One X, Series S and Series X | Any current console. 4K and HDR need a One S or newer and a 4K set |

Retro games need webOS 5 or Tizen 5 and newer. Everything else works on the whole range.

## Which file do I need?

All files are on the [Releases page](https://github.com/Moonfin-Client/Smart-TV/releases/latest) under **Assets**.

| Your TV | File |
|---|---|
| Samsung, 2017 or newer | `Moonfin_Tizen_Regular_v<version>.wgt` |
| Samsung, 2017 or newer, if the Regular icon looks stretched or letterboxed on your home bar | `Moonfin_Tizen_Oblong_v<version>.wgt` |
| LG, any supported model | `Moonfin_webOS_v<version>.ipk` |
| Fire TV stick on Vega OS | `Moonfin_Vega_v<version>.vpkg` |
| Xbox | `Moonfin_Xbox_v<version>.zip`, the package with the dependencies a console needs. Most people get it from the [Microsoft Store](https://apps.microsoft.com/detail/9plb327dd51d) instead |

Regular and Oblong are the same app with a different launcher icon shape. Start with Regular. Every Samsung and LG file works on every supported model of its brand: it carries one build of the app for newer TVs and one for older ones, and the TV runs the one that suits it.

## LG (webOS)

### Easiest: the Homebrew Channel

If your TV already has the **Homebrew Channel**, the community app store for LG TVs, Moonfin is in its catalog and updates through it like any other app. Open the Homebrew Channel, find Moonfin under Multimedia, and press Install. No root is needed for Moonfin itself. The catalog lists it for webOS 5.0 and newer.

Don't have the Homebrew Channel? It comes with rooting an LG TV, which is a bigger step than installing one app. The next route needs no rooting.

### Simple: Developer Mode plus Dev Manager Desktop

This is LG's official way to put your own apps on the TV, made painless by a free desktop program.

1. **Make an LG developer account** at [webostv.developer.lge.com](https://webostv.developer.lge.com/). It's free, any LG account works.
2. **On the TV**, open the LG Content Store, search for **Developer Mode**, install it and open it.
3. Sign in with the developer account. Turn **Dev Mode Status** on. The TV restarts.
4. Open Developer Mode again and turn **Key Server** on. Leave this screen open, you'll need the **IP address** and the **passphrase** it shows.
5. **On your computer**, download [Dev Manager Desktop](https://github.com/webosbrew/dev-manager-desktop/releases) (Windows, Mac and Linux). Open it, click **Add Device**, type the TV's IP address and the passphrase, and let it fetch the key.
6. Select the TV, open the **Apps** tab, click **Install** and choose the `Moonfin_webOS_v<version>.ipk` you downloaded. Moonfin appears on the TV's home bar a few seconds later.

**Developer Mode runs on a timer.** The Developer Mode app shows what's left under **Remain Session**. When it runs out, the TV turns Developer Mode off and removes the apps you installed with it, and an expired session can't be extended. Moonfin renews the session every time you open it while the TV is online (Settings > Account > **Keep Developer Mode Active**, on by default), so it stays as long as you open Moonfin before the timer runs out. If the TV will sit unused longer than that, press **Extend** in the Developer Mode app or renew it from Dev Manager Desktop. The Homebrew Channel route doesn't have this problem, which is why rooted TVs prefer it.

### Command line: the webOS CLI

For people who like a terminal. Install [Node.js](https://nodejs.org/) first, then:

```bash
npm install -g @webos-tools/cli
ares-setup-device          # answer the questions: a name like tv, the TV's IP address, the passphrase from the Developer Mode app
ares-install --device tv Moonfin_webOS_v<version>.ipk
```

Developer Mode on the TV has to be on and Key Server enabled, as in the previous section.

## Samsung (Tizen)

### Easiest: Apps2Samsung

[Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) is a free Windows program by [@PatrickSt1991](https://github.com/PatrickSt1991) that signs the package for your TV and installs it, so you don't need Samsung's developer tools or an account.

1. **Turn on Developer Mode on the TV.** Open the **Apps** screen from the home bar, then press **1, 2, 3, 4, 5** on the remote, one after the other. A Developer Mode window pops up. Turn it **On** and type the **IP address of your Windows PC** (the one that will run Apps2Samsung). Press OK.
2. **Restart the TV** properly: hold the power button until it turns off and comes back, or unplug it for a moment. Developer Mode only takes effect after that.
3. **On the PC**, download Apps2Samsung from its Releases page and open it. Type the TV's IP address (Settings > General > Network > Network Status on the TV), pick the `.wgt` file you downloaded, and press Install.
4. Moonfin shows up in the TV's Apps screen.

The PC and the TV have to be on the same network. If the TV isn't found, check the IP you typed into the TV's Developer Mode window matches the PC, and that the TV was fully restarted after turning Developer Mode on.

Samsung Developer Mode doesn't run on a timer. Once installed, Moonfin stays.

### Alternative: Samsung's own tools

The [Tizen extension for VS Code](https://samsungtizenos.com/) (Samsung retired Tizen Studio) includes a Certificate Manager and a Device Manager that can install a `.wgt` too. It needs a Samsung account and a certificate made for your TV. That's the developer route, described on [Building from Source](Building-from-Source#putting-a-build-on-your-tv).

## Fire TV (Vega OS)

Moonfin is in the [Amazon Appstore](https://www.amazon.com/Moonfin/dp/B0H76BG3DW), so on the stick you can search for it and install it like any other app.

The rest of this section is for sideloading the `.vpkg` from the Releases page instead. A Vega stick takes it the way Amazon's own developers put apps on one: the stick goes into Developer Mode and a computer installs the package over Wi-Fi with Amazon's Vega tools. It takes a free Amazon developer account and about fifteen minutes the first time.

What you need:

- A computer running **macOS or Ubuntu Linux**. Amazon's installer doesn't run on Windows.
- A free [Amazon developer account](https://developer.amazon.com/). The stick's Developer Mode is unlocked by signing in to it.
- The stick and the computer on the same network.

### Install the Vega tools

Follow Amazon's [Install Vega Developer Tools](https://developer.amazon.com/docs/vega/0.24/install-vega-sdk) page. The installer wants `curl`, `jq`, `tar` and Node.js 18 or newer, and about 20 GB of disk. When it's done, `vega --version` in a terminal prints a version.

### Turn on Developer Mode on the stick

This is done once. The stick reboots at the end, and the only way back out of Developer Mode is a factory reset, so there's no harm in leaving it on.

1. On the stick, go to **Settings > My Fire TV > About** and select the line with the stick's name (Fire TV Stick 4K Select, for example).
2. Press the **centre button** on the remote **seven times**. A "You are now a developer" notice pops up.
3. Press **Back**. **Developer options** has appeared in the My Fire TV list. Open it, select **Developer Mode**, then **Continue**. The stick shows a 6 digit code.
4. On the computer, sign in to your developer account:

   ```bash
   vega devmode login
   ```

   A browser window opens for the sign in. Allow the access it asks for.
5. Enter the code from the TV:

   ```bash
   vega devmode enable-device --code <the 6 digit code>
   ```

   The stick reboots. Afterwards **Settings > My Fire TV > Developer options > Developer Mode** says Enabled.

### Install Moonfin

1. On the stick, go to **Settings > My Fire TV > Developer options > Connection Mode** and choose **TCP/IP**. Note the stick's IP address from **Settings > My Fire TV > About > Network**.
2. On the computer:

   ```bash
   vega exec vda connect <stick ip>:5555
   vega device install-app --packagePath Moonfin_Vega_v<version>.vpkg
   ```

   The first command prints "connected to", the second prints "success".
3. Moonfin shows up on the stick's home screen under your apps, and `vega device launch-app --appName org.moonfin.androidtv.main` opens it from the computer if you'd rather not hunt for the tile.

If the connect step can't find the stick, check that Connection Mode is on TCP/IP, that the computer and the stick share a network, and that nothing on the computer blocks port 5555.

## Xbox

Moonfin is in the [Microsoft Store](https://apps.microsoft.com/detail/9plb327dd51d), so on the console you can search for it and install it like any other app.

The rest of this section is for sideloading the `.zip` from the Releases page instead. An Xbox takes the app the way Microsoft's own developers put apps on one: the console goes into Developer Mode and a browser on a computer uploads the package through the console's Device Portal. Developer Mode is a retail console feature, turned on with the free Xbox Dev Mode Activation app from the Store, and it needs a Microsoft Partner Center developer account.

What you need:

- A console in Developer Mode and a computer on the same network.
- `Moonfin_Xbox_v<version>.zip` from the Releases page, unpacked. It holds the package, `Moonfin_Xbox_v<version>.msix`, and a `Dependencies` folder with the five `.appx` files a console needs the first time.

### Install Moonfin

1. On the console, open **Dev Home**, go to **Remote Access** and turn on the **Device Portal**. It shows the console's address, like `https://192.168.1.20:11443`.
2. Open that address in a browser on the computer and accept the certificate warning, which is the console's own certificate.
3. On the portal's Home page, under **My games & apps**, click **Add** and choose the `.msix`.
4. Tick **Allow me to select framework packages** and click **Next**. Without the tick the portal never asks for the dependencies and the install fails with error `0x80073cf3`, saying the package depends on a framework that was not found.
5. The page now says **Choose any necessary dependencies**. Click **Choose File** and pick the five `.appx` files from the `Dependencies` folder, together or one at a time, or drag them onto the dashed box. Each one you add is listed above it. Then click **Start**. The install takes about a minute.
6. Moonfin appears on the console's home screen under Games & apps. Sign in to your server as on any other TV.

If the portal answers with error `0x80073cf3` even though the five `.appx` files were added, install `Dependencies/Microsoft.UI.Xaml.2.8.appx` on its own first (Add, choose it as the package, Next, Start) and then install Moonfin again. See [Common Problems](Common-Problems#xbox).

A later build installs the same way. The dependencies are already on the console, so the tick in step 4 isn't needed again, and your sign in and settings stay.

The console draws every app's interface at 1080p and scales it to the TV, so on a 4K set text and posters look a little softer than the TV's own apps. That is how Xbox runs apps, Plex and Jellyfin look the same, and video is not affected: it goes through the console's own player at 4K and in HDR.

## After installing

Open Moonfin and follow [Getting Started](Getting-Started). If your server already has the Moonbase plugin, your settings from another device come back on their own once you sign in.

## Updating

- Moonfin checks GitHub once a day and shows the new version when there is one. You can turn that notice off under Settings > About > **Update Notifications**, and Settings > About > **Check for Updates** looks right away.
- **Samsung and LG** update from inside Moonfin. The new version panel offers **Download Update**, shows the progress, then changes to **Restart to Update**. Moonfin closes and opens again on the new version, with your servers, sign-ins and settings kept. Every update is signed, and the TV checks it before using it.
- To stay on the version you have, close the panel. It won't ask again about that version, and **Check for Updates** brings it back if you change your mind. To go back to an older version, install that version's file from the Releases page the way you did the first time.
- An in-app update brings the new version's code, translations, images, fonts and engines. A few releases change parts of the app that an in-app update can't replace, like its permissions, its background service or its startup page. For those the panel only offers the release notes, and you install the new file the way you did the first time. **Going from 3.1.1 or older to 3.2.0 is one of those**, because the app was rebuilt. That one install goes on over the old app and keeps your servers, sign-ins and settings, and in-app updates work again after it.
- **Homebrew Channel** installs can also update from inside the Homebrew Channel.
- On a Fire TV stick, an Appstore install updates through the Appstore. A sideloaded one updates with the same `vega device install-app` command, which installs the new version over the old one and keeps your sign-ins.

## Notes

- Packaged apps aren't subject to the browser rules (CORS) that get in the way when running Moonfin from a plain web server, which is why the app comes as a package rather than a website.
- Every platform keeps your settings on the device. With the Moonbase server plugin they also sync between devices.
