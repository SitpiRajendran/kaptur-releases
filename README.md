<p align="center"><a href="https://getkaptur.app/en/"><img src="screenshots/hero.png" alt="Kaptur, the fast screenshot tool for Windows, macOS and Linux" width="100%"></a></p>

<p align="center">
<b>English</b> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
<a href="https://github.com/SitpiRajendran/kaptur-releases/releases/latest"><img src="https://img.shields.io/github/v/release/SitpiRajendran/kaptur-releases?label=version&color=7c3aed" alt="Latest version"></a>
<img src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-7c3aed" alt="Windows, macOS, Linux">
<img src="https://img.shields.io/badge/100%25%20local-no%20account-22c55e" alt="100% local, no account">
</p>

<h2 align="center">Your screenshot is ready to paste before you think about it.</h2>

<p align="center">Press one shortcut, drag a region, and the image is on your clipboard.<br>Add an arrow, hide an API key, copy the text: it all happens in one light, free app.</p>

<p align="center"><b><a href="https://getkaptur.app/en/">⬇️ Download Kaptur for free</a></b></p>

<p align="center"><img src="screenshots/demo.gif" alt="Demo: Kaptur hides an email, a phone number, an IBAN and an API key in one click, then adds an arrow and a counter" width="100%"></p>

## Everything between the capture and the paste

<table>
<tr>
<td width="50%" valign="top">
<img src="screenshots/hide.png" alt="Hide secrets in one click" width="100%">
<h3>Hide secrets in one click</h3>
<p>The shield spots emails, phone numbers, IBANs, bank cards, API keys and IP addresses, then covers them. Always give the image a last look before you share it.</p>
</td>
<td width="50%" valign="top">
<img src="screenshots/annotate.png" alt="Make your point" width="100%">
<h3>Make your point</h3>
<p>Arrows, rectangles, text, highlighter and numbered counters, so people see what you mean at first glance.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="screenshots/text.png" alt="Copy the text from any image" width="100%">
<h3>Copy the text from any image</h3>
<p>An error message, a PDF, a paused video: if you can capture it, you can copy it. QR codes too.</p>
</td>
<td width="50%" valign="top">
<img src="screenshots/spotlight.png" alt="Put the light where it matters" width="100%">
<h3>Put the light where it matters</h3>
<p>Spotlight darkens everything except the area you want to show.</p>
</td>
</tr>
</table>

**Also in the box:** crop, pixel ruler, colour picker, custom shortcut, automatic saving, and an interface in English, French, Spanish, German and Portuguese.

## Your screenshots stay yours

No account, no cloud, no telemetry. Even text recognition runs on your computer. Kaptur only goes online to check for a new version, and you can turn that off.

## Download

| System | 64-bit (x64) | ARM64 |
|---|---|---|
| **Windows** 10, 11 | [Installer](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64-setup.exe) | [Installer](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64-setup.exe) |
| **macOS** 11+ | [.dmg (Intel)](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-macos.dmg) | [.dmg (Apple Silicon)](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-macos.dmg) |
| **Ubuntu** 24.04+ | [.deb](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64.deb) · [AppImage](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64.AppImage) | [.deb](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64.deb) · [AppImage](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64.AppImage) |

Then press **Alt + Shift + S** (**⌥⇧S** on Mac) and drag a region. That's it.

<details>
<summary><b>Windows or macOS shows a warning on first launch</b></summary>

Kaptur is not yet signed with a paid certificate, so both systems ask you to confirm once.

- **Windows:** click *More info*, then *Run anyway*.
- **macOS:** open *System Settings → Privacy & Security*, then click *Open Anyway*. Also allow Kaptur under *Screen Recording*, or it cannot capture the screen.

</details>

<details>
<summary><b>Installing on Ubuntu</b></summary>

In the folder of the downloaded package:

```bash
sudo apt install ./Kaptur-x64.deb
```

With the AppImage, reading text requires Tesseract (`sudo apt install tesseract-ocr`). On a Wayland desktop other than GNOME, bind a shortcut yourself to the `kaptur --capture` command.

</details>

<details>
<summary><b>Checking your download</b></summary>

GitHub shows the SHA-256 checksum of each file on the [Releases](https://github.com/SitpiRajendran/kaptur-releases/releases) page. Compare it with yours:

```powershell
Get-FileHash .\Kaptur-x64-setup.exe -Algorithm SHA256
```

</details>

## Coming from another tool?

See how Kaptur compares with [Greenshot](https://getkaptur.app/en/guides/greenshot-alternative/), [ShareX](https://getkaptur.app/en/guides/sharex-alternative/) and [Lightshot](https://getkaptur.app/en/guides/lightshot-alternative/), or browse the [guides](https://getkaptur.app/en/guides/) and the [changelog](https://getkaptur.app/en/changelog/).

## Like Kaptur?

Star this repository to help others find it, and tell a colleague who still pastes uncropped screenshots. A donation helps pay for app signing and new features.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/P4F32BYW5C)

---

<sub>Kaptur is freeware: free to use, and the official, unmodified installer may be redistributed (<a href="https://getkaptur.app/eula">license agreement</a>). This repository hosts the installers and update files; the source code is not public. Names and data in the images are fictional. · <a href="mailto:contact@getkaptur.app">contact@getkaptur.app</a> · © Sitpi Corp.</sub>
