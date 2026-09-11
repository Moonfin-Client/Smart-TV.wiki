# Installation and Sideloading

Samsung and LG don't carry Moonfin in their TV app stores, so it is installed by **sideloading**: putting the app on the TV yourself. That sounds technical, but on both brands it comes down to a few clicks with the right tool. This page gives the easiest route for each TV first, then the alternatives.

Once it's installed, [Getting Started](Getting-Started) walks you through connecting to your server.

## Which TV do I have?

| Brand | Works on | Where to check |
|---|---|---|
| **Samsung** (Tizen) | 2016 models and newer | Settings > Support > About This TV. The model year is the letter in the model code, and the Tizen version is shown in the Software Version line on newer sets |
| **LG** (webOS) | 2016 models and newer, webOS 3.0 and up | Settings > General > About This TV (or Support > TV Information). Look for the webOS version |

Retro games need webOS 5 or Tizen 5 and newer. Everything else works on the whole range.

## Which file do I need?

All files are on the [Releases page](https://github.com/Moonfin-Client/Smart-TV/releases/latest) under **Assets**.

| Your TV | File |
|---|---|
| Samsung, 2017 or newer | `Moonfin_Tizen_Regular_<version>.wgt` |
| Samsung, 2017 or newer, if the Regular icon looks stretched or letterboxed on your home bar | `Moonfin_Tizen_Oblong_<version>.wgt` |
| Samsung from 2016 (Tizen 2.4) | `Moonfin_Tizen_Legacy_<version>.wgt` |
| LG, any supported model | `Moonfin_webOS_<version>.ipk` |

Regular and Oblong are the same app with a different launcher icon shape. Start with Regular. Legacy is only for the 2016 sets and leaves out Smart Hub Preview.

## LG (webOS)

### Easiest: the Homebrew Channel

If your TV already has the **Homebrew Channel**, the community app store for LG TVs, Moonfin is in its catalogue and updates through it like any other app. Open the Homebrew Channel, find Moonfin under Multimedia, and press Install. No root is needed for Moonfin itself. The catalogue lists it for webOS 5.0 and newer.

Don't have the Homebrew Channel? It comes with rooting an LG TV, which is a bigger step than installing one app. The next route needs no rooting.

### Simple: Developer Mode plus Dev Manager Desktop

This is LG's official way to put your own apps on the TV, made painless by a free desktop program.

1. **Make an LG developer account** at [webostv.developer.lge.com](https://webostv.developer.lge.com/). It's free, any LG account works.
2. **On the TV**, open the LG Content Store, search for **Developer Mode**, install it and open it.
3. Sign in with the developer account. Turn **Dev Mode Status** on. The TV restarts.
4. Open Developer Mode again and turn **Key Server** on. Leave this screen open, you'll need the **IP address** and the **passphrase** it shows.
5. **On your computer**, download [Dev Manager Desktop](https://github.com/webosbrew/dev-manager-desktop/releases) (Windows, Mac and Linux). Open it, click **Add Device**, type the TV's IP address and the passphrase, and let it fetch the key.
6. Select the TV, open the **Apps** tab, click **Install** and choose the `Moonfin_webOS_<version>.ipk` you downloaded. Moonfin appears on the TV's home bar a few seconds later.

**The 50 hour rule.** Developer Mode runs on a timer. When it runs out the TV turns Developer Mode off and removes the apps you installed with it. Open the Developer Mode app now and then and press **Extend**, or renew it from Dev Manager Desktop. The Homebrew Channel route doesn't have this problem, which is why rooted TVs prefer it.

### Command line: the webOS CLI

For people who like a terminal. Install [Node.js](https://nodejs.org/) first, then:

```bash
npm install -g @webos-tools/cli
ares-setup-device          # answer the questions: a name like tv, the TV's IP address, the passphrase from the Developer Mode app
ares-install --device tv Moonfin_webOS_<version>.ipk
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

## After installing

Open Moonfin and follow [Getting Started](Getting-Started). If your server already has the Moonbase plugin, your settings from another device come back on their own once you sign in.

## Updating

- Moonfin checks GitHub once a day and shows **A new version is available** when there is one. You can turn that notice off under Settings > About > **Update Notifications**.
- The TV app can't update itself. Download the new file and install it exactly the way you did the first time. Your servers, sign-ins and settings are kept.
- **Homebrew Channel** installs update from inside the Homebrew Channel.
- On LG with Developer Mode, updating is also a good moment to press **Extend**.

## Notes

- Packaged apps aren't subject to the browser rules (CORS) that get in the way when running Moonfin from a plain web server, which is why the app comes as a package rather than a website.
- Both platforms keep your settings on the TV. With the Moonbase server plugin they also sync between devices.
