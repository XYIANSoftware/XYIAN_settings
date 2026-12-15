<p align="center">
  <a href="https://github.com/XYIANSoftware">
    <img src="https://github.com/XYIANSoftware/images/blob/main/XYIAN_BANNER.png?raw=true" alt="XYIAN Software Banner"/>
  </a>
</p>

[![Marketplace version](https://img.shields.io/visual-studio-marketplace/v/XYIAN.core-settings-xys?style=flat-square&label=marketplace)](https://marketplace.visualstudio.com/items?itemName=XYIAN.core-settings-xys)
[![Installs](https://img.shields.io/visual-studio-marketplace/i/XYIAN.core-settings-xys?style=flat-square)](https://marketplace.visualstudio.com/items?itemName=XYIAN.core-settings-xys)
![Commands](https://img.shields.io/badge/Custom_Commands-1-red.svg?style=flat-square)
[![Yamaha team extensions](https://img.shields.io/badge/Yamaha_team_extensions-2023--24-lightgrey.svg?style=flat-square)](#history)

# XYS Core Settings for VS Code

Core settings, theming and commands from XYIAN Software, published on the Marketplace as
[`XYIAN.core-settings-xys`](https://marketplace.visualstudio.com/items?itemName=XYIAN.core-settings-xys)
(display name "Visual Studio Settings from XYIAN Software").

## Install

From the command line:

```bash
code --install-extension XYIAN.core-settings-xys
```

or search for **XYIAN.core-settings-xys** in the Extensions view (`Ctrl/Cmd+Shift+X`). Requires VS Code 1.85 or newer.

## What it contributes

| Kind | Contribution |
| --- | --- |
| Command | `yds-core.helloWorld` ("Hello World"): shows a confirmation message that the extension is active |
| Settings | None applied automatically (see below) |
| Snippets | None. `src/snippets/main.code-snippets` is an empty placeholder and is not packaged |
| Keybindings | None |

The extension does not currently write to your settings on install. The repository keeps the
author's reference configuration in [`src/settings/settings.json`](src/settings/settings.json),
which you can copy into your own `settings.json` by hand. It covers:

- **Formatting:** Prettier as default formatter, format on save and paste, JSX single quotes
- **Git:** autofetch, repository auto-detection, force-push confirmation (`git.allowForcePush: false`)
- **Appearance:** GitHub Dark colour theme, Material Icon Theme, bracket-pair colourisation, custom `workbench.colorCustomizations`
- **Extension settings:** Indent Rainbow colours, Better Comments tags, JSDoc Generator placeholder, Auto Rename Tag

Several of those settings only do something if the matching extension is installed, which is what the
companion pack below is for.

## Companion extension pack

Install the [XYIAN Toolkit extension pack](https://marketplace.visualstudio.com/items?itemName=XYIAN.react-essential-extension-pack-xys)
(`XYIAN.react-essential-extension-pack-xys`, source in [XYIANSoftware/XYIAN_toolkit](https://github.com/XYIANSoftware/XYIAN_toolkit))
to get the extensions the reference settings assume.

## Questions and issues

Open an issue at [XYIANSoftware/XYIAN_settings](https://github.com/XYIANSoftware/XYIAN_settings/issues).

## History

This extension began as part of a set of team extensions (2023-24) and is now maintained by XYIAN Software.

## Contributors

<table>
  <tr>
    <td align="center"><a href="https://www.linkedin.com/in/kxdilbeck/"><img src="https://github.com/XYIANSoftware/images/blob/main/kxd_logos/KXD-Logo2.png?raw=true" width="200" alt="Logo"/><br /><sub><b>Kyle Dilbeck</b></sub></a></td>
  </tr>
</table>

All images and branding belong to XYIAN Software.
