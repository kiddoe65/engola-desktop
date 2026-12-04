# Engola for PC

Official Windows desktop installer for **Engola** — a real installed program with its own window, taskbar and Start-menu icon, and an uninstaller. Not a browser shortcut.

## Download

Get the latest installer from the [Releases page](https://github.com/kiddoe65/engola-desktop/releases/latest).

Direct link (v1.0.1, hardened): [Engola-Setup-1.0.1.exe](https://github.com/kiddoe65/engola-desktop/releases/download/v1.0.1/Engola-Setup-1.0.1.exe)

## Install

1. Download `Engola-Setup-1.0.1.exe`.
2. Run it. **If Windows shows a blue "Windows protected your PC" SmartScreen box, click _More info_, then _Run anyway_.** (See below — this is expected and safe.)
3. Follow the install wizard: choose the folder and create a desktop shortcut.
4. Launch **Engola** from the desktop or Start menu. It opens in its own window.

The app needs an internet connection and loads your live Engola workspace.

## About the SmartScreen warning

Engola is an independent app. Windows SmartScreen shows a caution for downloads that do not yet have a paid code-signing certificate or an established download reputation. **The warning is about publisher identity, not a virus or a problem with the app.**

To install: click **More info → Run anyway**. This is normal for independent software and does not put your PC at risk.

## Security

The desktop shell sandboxes the web content, locks navigation to the Engola site, denies camera/microphone/location permissions, and applies Electron fuses (RunAsNode and Node CLI tricks disabled, cookie encryption enabled).

## Notes

- To uninstall: Windows **Settings → Apps → Engola → Uninstall**.

This repository hosts installer downloads only.
