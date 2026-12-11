![Modern Moto for Vector. The control center and tile editor on a Motorola Edge 60 Fusion](docs/img/portada-en.jpg)

<p align="center">
  <strong><a href="https://github.com/juanitogit/Modern-Moto/releases/download/v0.9.3/Modern-Moto-0.9.3.apk">Download APK · v0.9.3</a></strong>
  &nbsp; · &nbsp; <a href="README.md">Español</a>
  &nbsp; · &nbsp; <a href="#installation">Installation</a>
  &nbsp; · &nbsp; <a href="#compatibility">Compatibility</a>
  &nbsp; · &nbsp; <a href="https://github.com/juanitogit/Modern-Moto/releases">Releases</a>
</p>

**Modern Moto** is a Vector module for Motorola’s modern control center. Adjust brightness and volume with vertical sliders, switch sound profiles and control playback from one panel. You can keep arranging tiles in Motorola’s built-in editor.

## What’s new in v0.9.2

**The control center and tile editor now follow your phone’s language.** This fixes an issue where some tile names appeared in Spanish on phones set to another language.

To change the app language, tap the **globe at the top left** of Modern Moto and choose **Use system language**, **Español** or **English**. Android remembers your choice. The setup guide, diagnostics, preview, restart prompts and About screen all follow this setting.

[![Modern Moto language picker in Spanish and English](docs/img/idiomas.jpg)](https://github.com/juanitogit/Modern-Moto/releases/tag/v0.9.2)

## Screenshots

| Control center | Tile editor | About the module |
| :---: | :---: | :---: |
| [![Brightness and volume sliders next to connectivity and media controls](docs/img/panel.png)](docs/img/panel.png) | [![Quick Settings editor with circular icons and labels](docs/img/editor.png)](docs/img/editor.png) | [![Modern Moto 0.9.2, maintainer and tested device](docs/img/about.png)](docs/img/about.png) |

The panel and editor screenshots show an Edge 60 Fusion set to Spanish, captured on v0.9.0. The layout is unchanged. The app screenshots show v0.9.2. Tap any image to enlarge it.

## Features

- **Brightness and volume.** The sun icon scales with brightness and shows an “A” in automatic mode. The volume icon follows the audio output. With the panel open, volume keys adjust the media slider without a second popup.
- **Ring, vibrate and mute.** Switch ringer modes independently of Do Not Disturb.
- **Connectivity and playback.** Wi-Fi, hotspot and mobile data sit next to the media player. Playback controls depend on the active app.
- **Panel and notifications.** The opening animation follows your swipe. Both shades use the same background blur while the phone is unlocked.
- **Quick Settings.** Touch and hold a tile in the editor, then drag it to rearrange it.
- **Live diagnostics.** The app checks whether SystemUI has loaded the module, lists missing tiles and lets you restart the interface after confirmation.

## Compatibility

| Device | Status |
| --- | --- |
| **Motorola Edge 60 Fusion** · Android 17 · `A171SVCH.41-15-2` | **Tested** with Vector 2.2 |
| Other Motorola Edge phones with the modern control center | Experimental |
| Other Motorola phones and firmware versions | Experimental if the modern panel is available |

Requires **Android 14 or later** and **Vector running**. Support depends on the SystemUI components included in each firmware. Check the module again after an Android update.

## Installation

**Updating from v0.9.0 or v0.9.1?** Install the new APK over your current version. Open Modern Moto, tap **Restart SystemUI**, then **Check**.

1. [Download and install the signed APK](https://github.com/juanitogit/Modern-Moto/releases/tag/v0.9.2). In Motorola Settings, search for **Control center** and select **Modern**.
2. Go to **Vector → Modules → Modern Moto** and enable the module.
3. Select only **System UI** (`com.android.systemui`). Tap **Apply** if prompted. Vector includes the app itself automatically. Leave **System Framework** unchecked.
4. In Modern Moto, tap **Restart SystemUI** and confirm. The status bar will disappear briefly. You may need to unlock your phone.
5. Swipe down from the top right to open the panel. Return to Modern Moto and tap **Check**. You should see **Module active**.

> [!NOTE]
> If SystemUI hasn’t responded during the first activation, the app may ask for root access to restart the interface. You can cancel and restart SystemUI from your root manager. Once the module is active, the restart button works through SystemUI.

## Troubleshooting

| Message or symptom | What to do |
| --- | --- |
| Activation pending | Check that Vector is active and System UI is selected. Restart SystemUI. |
| Waiting for the panel | Select the modern style, open the panel once and tap **Check**. |
| Missing tiles | Open the tile editor and add the listed tiles. Check Wi-Fi, Hotspot and Mobile data. |
| Update pending | Restart SystemUI to load the new version. |
| Tile names still appear in Spanish | Confirm that v0.9.2 is installed, restart SystemUI and check your phone’s language. The globe changes the app only. |
| Partially active or Unsupported SystemUI | If the interface is unstable, disable the module and [report the issue](https://github.com/juanitogit/Modern-Moto/issues/new?template=compatibilidad.yml). |

**To restore the original panel**, disable Modern Moto in Vector and restart SystemUI. Your personal status bar, font size and accessibility settings stay unchanged.

<details>
<summary><strong>Verify the v0.9.2 APK</strong></summary>

The [release APK](https://github.com/juanitogit/Modern-Moto/releases/tag/v0.9.2) and the [repository copy](build/Modern-Moto-0.9.2.apk) are identical. The package ID is `io.local.panel27` and the version code is `17`.

Run this command in PowerShell from the download folder and compare the result with the [published SHA-256 checksum](build/Modern-Moto-0.9.2.apk.sha256).

```powershell
Get-FileHash -Algorithm SHA256 .\Modern-Moto-0.9.2.apk
```

```text
65dc5d2a4a21bbff2f750617b0448874efa458502eb980da9a18823a2ba3fb6d
```

</details>

---

**Maintained by [Juanex](https://github.com/juanitogit)** &nbsp; · &nbsp; [Telegram @Ju4neex](https://t.me/Ju4neex) &nbsp; · &nbsp; [Report an issue](https://github.com/juanitogit/Modern-Moto/issues/new?template=compatibilidad.yml)

Independent community project. Unaffiliated with Motorola.
