# Engola for PC

Official Windows desktop installer for **Engola** — a real installed program with its own window, taskbar and Start-menu icon, and an uninstaller. Not a browser shortcut.

## Download

Get the latest installer from the [Releases page](https://github.com/kiddoe65/engola-desktop/releases/latest).

Direct link (v1.0.1, hardened): [Engola-Setup-1.0.1.exe](https://github.com/kiddoe65/engola-desktop/releases/download/v1.0.1/Engola-Setup-1.0.1.exe)

## Install

1. Download `Engola-Setup-1.0.1.exe`.
2. Run it and follow the install wizard.
3. Launch **Engola** from the desktop or Start menu.

The app needs an internet connection and loads your live Engola workspace.

## Security

The desktop shell sandboxes the web content, locks navigation to the Engola site, denies camera/microphone/location permissions, and applies Electron fuses (RunAsNode and Node CLI tricks disabled, cookie encryption enabled).

## Notes

- This build is unsigned, so Windows SmartScreen may warn on first run. Choose **More info → Run anyway**.
- To uninstall: Windows **Settings → Apps → Engola → Uninstall**.

This repository hosts installer downloads only.
