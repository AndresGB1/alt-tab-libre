<div align = center>

# AltTab Libre

[![Screenshot](docs/public/demo/frontpage.jpg)](docs/public/demo/frontpage.jpg)

**A community fork of [AltTab](https://github.com/lwouis/alt-tab-macos) 10.12.0, the last fully free release, with a few fixes.**

[Download](https://github.com/AndresGB1/alt-tab-libre/releases/latest) | [Original project](https://github.com/lwouis/alt-tab-macos) | [Support the original author](https://alt-tab.app/support)

</div>

> This is **not** the official AltTab. It is an unofficial fork made by a user, not affiliated with or endorsed by Louis Pontoise (lwouis), who created AltTab. If you like AltTab, please consider [supporting him](https://alt-tab.app/support) or buying AltTab Pro.

## Why this fork

Since v11.0.0 (May 2026), some AltTab features (such as the app-icons style, titles, search and the second shortcut) are part of AltTab Pro. Version 10.12.0, the last release where everything is free, is no longer available as a download. This fork keeps 10.12.0 alive, built from its source code, with these changes:

1. **Ghost windows are hidden.** Some apps (Electron apps such as Claude or Wispr Flow, Outlook reminders, etc.) keep invisible windows around, and AltTab 10.12.0 lists each of them. This fork hides them using the same rule upstream adopted in v11.6.0 ([57edf07](https://github.com/lwouis/alt-tab-macos/commit/57edf07), [#6002](https://github.com/lwouis/alt-tab-macos/issues/6002)), reimplemented with public `CGWindowList` data:
   - a window with alpha 0 is a ghost;
   - a window drawn on screen is real;
   - otherwise it is real only if it is minimized, its app is hidden, it is a tab, it is fullscreen, or it lives on another Space.

   Floating panels (status pills, context menus) are hidden too. Side effect: "always on top" windows don't show up in the switcher.
2. **No repeated screen-recording prompt.** If you choose to skip the Screen Recording permission, AltTab Libre never asks macOS about it again (10.12.0 triggered the system prompt every 0.5 s on recent macOS versions).
3. **No automatic updates.** The upstream update feed would offer v11. "Check for updates" opens this repository's releases page instead.
4. **Separate identity.** Bundle identifier `io.github.andresgb1.alt-tab-libre`, so it doesn't collide with an official AltTab install. Feedback goes to this repository's issues.

Everything else is AltTab 10.12.0 as released by its author.

## Install

1. Download `AltTab-Libre-<version>.zip` from [Releases](https://github.com/AndresGB1/alt-tab-libre/releases/latest), unzip it and move **AltTab Libre.app** to `/Applications`.
2. The app is not notarized by Apple (that requires a paid developer account), so macOS will say it can't verify the developer. Open it the first time with **right-click → Open**, or run:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/AltTab Libre.app"
   ```
3. Grant **Accessibility** in System Settings → Privacy & Security → Accessibility. Screen Recording is optional: without it, use the "App icons" style.

To move your settings from the official AltTab (quit both apps first):

```bash
defaults export com.lwouis.alt-tab-macos - | defaults import io.github.andresgb1.alt-tab-libre -
```

## Build from source

Requires Xcode. From the repository root:

```bash
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcodebuild -workspace alt-tab-macos.xcworkspace -scheme Release -configuration Release -derivedDataPath DerivedData CODE_SIGN_IDENTITY=- OTHER_CODE_SIGN_FLAGS="--deep" CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= SWIFT_TREAT_WARNINGS_AS_ERRORS=NO GCC_TREAT_WARNINGS_AS_ERRORS=NO MACOSX_DEPLOYMENT_TARGET=13.0
```

The app ends up in `DerivedData/Build/Products/Release/AltTab Libre.app`. `Info.plist` contains a `#VERSION#` placeholder (upstream's release pipeline fills it in), so set the version after building:

```bash
/usr/libexec/PlistBuddy -c 'Set :CFBundleShortVersionString 10.12.0-libre.1' -c 'Set :CFBundleVersion 10.12.0' "DerivedData/Build/Products/Release/AltTab Libre.app/Contents/Info.plist"
codesign --force --deep --sign - --preserve-metadata=entitlements,flags "DerivedData/Build/Products/Release/AltTab Libre.app"
```

With an ad-hoc signature, macOS forgets the Accessibility permission after every rebuild: remove the app from the Accessibility list and add it again.

## Licence and credits

AltTab is created by [Louis Pontoise (lwouis)](https://github.com/lwouis) and its contributors, and released under the [GPL-3.0](LICENCE.md). AltTab Libre is a modified version under the same licence. Every change from 10.12.0 is a separate commit in this repository's history.

---

**En español:** AltTab Libre es una copia no oficial de AltTab 10.12.0, la última versión totalmente gratis. Esconde las ventanas fantasma (por ejemplo de Claude o Wispr Flow), no repite el aviso de grabación de pantalla y no se actualiza sola a la v11. No tiene relación con el autor original; si te gusta AltTab, [apóyalo](https://alt-tab.app/support).
