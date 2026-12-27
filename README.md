# Kaptur

**Capturez. Annotez. Copiez.** La capture d'écran rapide et légère pour Windows, macOS et Linux : gratuite, sans compte, 100 % locale.

👉 **Télécharger : [getkaptur.app](https://getkaptur.app)**

Ce dépôt ne contient **que les installeurs et les fichiers de mise à jour** de Kaptur. Le code source n'est pas public.

## Téléchargement direct

| Système | Lien |
|---|---|
| Windows 10 et 11, 64 bits (x64) | [Kaptur-x64-setup.exe](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64-setup.exe) |
| Windows 10 et 11, ARM64 | [Kaptur-arm64-setup.exe](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64-setup.exe) |
| macOS 11 et plus (Apple Silicon et Intel) | [Kaptur-macos.dmg](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-macos.dmg) |
| Ubuntu 24.04 et plus, 64 bits (x64) | [Kaptur-x64.deb](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64.deb) · [Kaptur-x64.AppImage](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64.AppImage) |
| Ubuntu 24.04 et plus, ARM64 | [Kaptur-arm64.deb](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64.deb) · [Kaptur-arm64.AppImage](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64.AppImage) |

Toutes les versions sont dans l'onglet [Releases](https://github.com/SitpiRajendran/kaptur-releases/releases). Chaque installeur est accompagné de son empreinte SHA-256 (`.sha256`) :

```powershell
Get-FileHash .\Kaptur-x64-setup.exe -Algorithm SHA256
```

> Windows peut afficher un avertissement SmartScreen au premier lancement, car l'application n'est pas encore signée avec un certificat payant : cliquez sur *Informations complémentaires*, puis *Exécuter quand même*.
>
> macOS bloque le premier lancement, car l'application n'est pas notarisée par Apple : ouvrez *Réglages Système → Confidentialité et sécurité*, puis cliquez sur *Ouvrir quand même*.

Sous Ubuntu, dans le dossier du paquet téléchargé :

```bash
sudo apt install ./Kaptur-x64.deb
```

Avec l'AppImage, la lecture du texte demande d'installer Tesseract (`sudo apt install tesseract-ocr`). Sur un bureau Wayland autre que GNOME, associez vous-même un raccourci à la commande `kaptur --capture`.

## En bref

- Capture d'une zone avec **Alt + Maj + S**, copiée aussitôt dans le presse-papiers
- Annotations : flèches, rectangles, texte, compteurs, surligneur
- Masquage : flou, pixels, aplat
- Règle de pixels, pipette, spotlight, recadrage
- Aucun compte, aucun cloud. Seule connexion réseau : la recherche de mise à jour, désactivable depuis le menu de l'icône de la zone de notification

## Licence

Freeware : gratuit à l'usage, redistribution de l'installeur officiel non modifié autorisée. Voir le [contrat de licence](https://getkaptur.app/eula).

## Soutenir

Kaptur est gratuit. Un don libre aide à financer la signature de l'appli et les nouvelles fonctions : [ko-fi.com/sitpi](https://ko-fi.com/sitpi).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/P4F32BYW5C)

## Contact

contact@getkaptur.app · © Sitpi Corp.

---

# Kaptur (English)

**Capture. Annotate. Copy.** The fast, light screenshot tool for Windows, macOS and Linux: free, no account, 100% local.

👉 **Download: [getkaptur.app](https://getkaptur.app)**

This repository only hosts Kaptur's **installers and update files**. The source code is not public.

Direct downloads: Windows [x64](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64-setup.exe) · [ARM64](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64-setup.exe) · [macOS 11+](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-macos.dmg) · Ubuntu 24.04+ x64 [.deb](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64.deb), [AppImage](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64.AppImage) · Ubuntu 24.04+ ARM64 [.deb](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64.deb), [AppImage](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64.AppImage). SHA-256 checksums are published next to each installer.

Windows may show a SmartScreen warning on first launch because the app is not yet signed with a paid certificate: click *More info*, then *Run anyway*. macOS blocks the first launch because the app is not notarized: open *System Settings → Privacy & Security*, then click *Open Anyway*.

Freeware: free to use; redistribution of the official, unmodified installer is allowed. See the [license agreement](https://getkaptur.app/eula).

Support: Kaptur is free. An optional donation helps pay for app signing and new features: [ko-fi.com/sitpi](https://ko-fi.com/sitpi).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/P4F32BYW5C)
