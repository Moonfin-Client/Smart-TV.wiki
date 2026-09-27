# Development

The project uses **npm workspaces** and **Enact** to share a single React codebase across both platforms while keeping platform-specific code isolated.

## Project structure

```
moonfin/
├── packages/
│   ├── app/                  # Shared application code
│   │   └── src/
│   │       ├── App/          # Main application component
│   │       ├── components/   # Reusable UI components
│   │       ├── context/      # React context providers
│   │       ├── hooks/        # Custom React hooks
│   │       ├── services/     # API and service modules
│   │       ├── views/        # Page components
│   │       ├── utils/        # Helpers and key handling
│   │       ├── theme/        # Theme loading and the injected theme stylesheet
│   │       └── styles/       # Global styles and variables
│   ├── platform-tizen/       # Samsung AVPlay, Smart Hub, Tizen storage
│   ├── platform-webos/       # Starfish/HTML5 video, Luna storage
│   ├── build-tizen/          # Tizen build scripts -> .wgt
│   ├── build-webos/          # webOS build scripts -> .ipk
│   └── cli-shim/             # Forwards enact and ares-* to the CLIs in tools/
├── tools/                    # Build CLIs, installed by postinstall (git-ignored node_modules)
├── package.json              # npm workspaces root
└── .eslintrc.js              # Shared ESLint config
```

## Platform abstraction

Shared code in `packages/app/` never imports directly from `@enact/webos`, `tizen.*`, or `webapis.*`. Platform-specific behavior is reached through runtime detection instead:

```js
import { isTizen, isWebOS, getPlatform } from './platform';
```

Services such as video, storage, and device profiles call `getPlatform()` and dynamically import the correct implementation from `platform-tizen/` or `platform-webos/` at runtime. Anything that touches a native API belongs in one of those two packages, not in `packages/app/`.

## Developer notes

- **Enact/Sandstone** provides the TV-optimized UI components and Spotlight focus navigation.
- **Tizen** uses the AVPlay API for video and `tizen.tvinputdevice` for remote keys.
- **webOS** uses a shared HTML5 video element with the `audioTracks` API, and Luna service calls for storage.
- Packaged apps (`.wgt` and `.ipk`) bypass CORS restrictions that apply to the browser dev server.
- Cross-origin cookies do not persist in either platform's webview, so API keys are used instead.
- UI changes should be tested on real TV hardware when possible. Focus behavior, performance, and video in particular do not fully reproduce in a desktop browser.

## Things that will save you some time

Behaviors that have each can cause a headache. Read them before your first change.

- **The oldest TVs run a 2014 browser.** The build targets Chrome 38 and Safari 7 (`packages/app/.browserslistrc`), which is what webOS 3 and the Tizen 2.4 WebKit are. Syntax gets transpiled and built-ins get polyfilled, but missing DOM features don't. `KeyboardEvent.key` doesn't exist there, which is why `utils/keys.js` reads `keyCode`. A grouped CSS rule with one selector those engines don't know, like `:focus-within`, is thrown out whole, so give such selectors a rule of their own.
- **Themes can't use CSS variables.** The build inlines every `var(--theme-x, fallback)` to its fallback, and the old engines ignore custom properties set from JavaScript anyway. Themes reach the screen through the stylesheet that `theme/themeOverrides.js` injects at runtime, so new themed UI adds its rules there.
- **A retail Samsung TV can still be inspected.** `sdb shell` is locked down, but with the app closed, `sdb shell 0 debug MoonfinApp.moonfin` launches it with a debug port, and `sdb forward tcp:9222 tcp:<port>` opens that to Chrome DevTools at `localhost:9222`. The port changes every launch.

## Translations

Moonfin is translated through Weblate. See the [Smart-TV translation project](https://translate.moonfin.io/engage/smart-tv/) rather than editing translation files by hand.
