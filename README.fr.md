<p align="center"><a href="https://getkaptur.app/"><img src="screenshots/hero-fr.png" alt="Kaptur, la capture d'écran rapide pour Windows, macOS et Linux" width="100%"></a></p>

<p align="center">
<a href="README.md">English</a> · <b>Français</b>
</p>

<p align="center">
<a href="https://github.com/SitpiRajendran/kaptur-releases/releases/latest"><img src="https://img.shields.io/github/v/release/SitpiRajendran/kaptur-releases?label=version&color=7c3aed" alt="Dernière version"></a>
<img src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-7c3aed" alt="Windows, macOS, Linux">
<img src="https://img.shields.io/badge/100%25%20local-sans%20compte-22c55e" alt="100 % local, sans compte">
</p>

<h2 align="center">Ta capture est prête à coller avant même que tu y penses.</h2>

<p align="center">Un raccourci, tu traces une zone, et l'image est dans ton presse-papiers.<br>Ajoute une flèche, masque une clé API, copie le texte : tout se fait dans une seule appli, légère et gratuite.</p>

<p align="center"><b><a href="https://getkaptur.app/">⬇️ Télécharger Kaptur gratuitement</a></b></p>

<p align="center"><img src="screenshots/demo-fr.gif" alt="Démo : Kaptur masque un e-mail, un téléphone, un IBAN et une clé API d'un clic, puis ajoute une flèche et un compteur" width="100%"></p>

## Tout ce qui se passe entre la capture et le coller

<table>
<tr>
<td width="50%" valign="top">
<img src="screenshots/hide-fr.png" alt="Masque les secrets d'un clic" width="100%">
<h3>Masque les secrets d'un clic</h3>
<p>Le bouclier repère les e-mails, téléphones, IBAN, cartes bancaires, clés API et adresses IP, puis les couvre. Relis toujours l'image avant de la partager.</p>
</td>
<td width="50%" valign="top">
<img src="screenshots/annotate-fr.png" alt="Va droit au but" width="100%">
<h3>Va droit au but</h3>
<p>Flèches, rectangles, texte, surligneur et compteurs numérotés : on comprend ce que tu montres au premier coup d'œil.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="screenshots/text-fr.png" alt="Copie le texte de n'importe quelle image" width="100%">
<h3>Copie le texte de n'importe quelle image</h3>
<p>Un message d'erreur, un PDF, une vidéo en pause : si tu peux le capturer, tu peux le copier. Les QR codes aussi.</p>
</td>
<td width="50%" valign="top">
<img src="screenshots/spotlight-fr.png" alt="Mets la lumière au bon endroit" width="100%">
<h3>Mets la lumière au bon endroit</h3>
<p>Le spotlight assombrit tout, sauf la zone que tu veux montrer.</p>
</td>
</tr>
</table>

**Et aussi :** recadrage, règle de pixels, pipette, raccourci personnalisable, enregistrement automatique, et une interface en français, anglais, espagnol, allemand et portugais.

## Tes captures restent chez toi

Pas de compte, pas de cloud, pas de télémétrie. Même la lecture du texte se fait sur ton ordinateur. Kaptur se connecte seulement pour chercher une nouvelle version, et ça se coupe.

## Télécharger

| Système | 64 bits (x64) | ARM64 |
|---|---|---|
| **Windows** 10, 11 | [Installeur](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64-setup.exe) | [Installeur](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64-setup.exe) |
| **macOS** 11+ | [.dmg (Intel)](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-macos.dmg) | [.dmg (Apple Silicon)](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-macos.dmg) |
| **Ubuntu** 24.04+ | [.deb](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64.deb) · [AppImage](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-x64.AppImage) | [.deb](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64.deb) · [AppImage](https://github.com/SitpiRajendran/kaptur-releases/releases/latest/download/Kaptur-arm64.AppImage) |

Ensuite, appuie sur **Alt + Maj + S** (**⌥⇧S** sur Mac) et trace une zone. C'est tout.

<details>
<summary><b>Windows ou macOS affiche un avertissement au premier lancement</b></summary>

Kaptur n'est pas encore signé avec un certificat payant : les deux systèmes demandent donc une confirmation, une seule fois.

- **Windows :** clique sur *Informations complémentaires*, puis *Exécuter quand même*.
- **macOS :** ouvre *Réglages Système → Confidentialité et sécurité*, puis clique sur *Ouvrir quand même*. Autorise aussi Kaptur dans *Enregistrement de l'écran*, sinon il ne peut pas capturer l'écran.

</details>

<details>
<summary><b>Installer sur Ubuntu</b></summary>

Dans le dossier du paquet téléchargé :

```bash
sudo apt install ./Kaptur-x64.deb
```

Avec l'AppImage, la lecture du texte demande d'installer Tesseract (`sudo apt install tesseract-ocr`). Sur un bureau Wayland autre que GNOME, associe toi-même un raccourci à la commande `kaptur --capture`.

</details>

<details>
<summary><b>Vérifier ton téléchargement</b></summary>

GitHub affiche l'empreinte SHA-256 de chaque fichier sur la page [Releases](https://github.com/SitpiRajendran/kaptur-releases/releases). Compare-la avec la tienne :

```powershell
Get-FileHash .\Kaptur-x64-setup.exe -Algorithm SHA256
```

</details>

## Tu utilises un autre outil ?

Compare Kaptur avec [Greenshot](https://getkaptur.app/guides/alternative-greenshot/), [ShareX](https://getkaptur.app/guides/alternative-sharex/) et [Lightshot](https://getkaptur.app/guides/alternative-lightshot/), ou parcours les [guides](https://getkaptur.app/guides/) et les [nouveautés](https://getkaptur.app/changelog/).

## Kaptur te plaît ?

Mets une étoile à ce dépôt pour aider les autres à le trouver, et parles-en au collègue qui colle encore des captures de tout son écran. Un don aide à payer la signature de l'appli et les nouvelles fonctions.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/P4F32BYW5C)

---

<sub>Kaptur est un freeware : gratuit à l'usage, redistribution de l'installeur officiel non modifié autorisée (<a href="https://getkaptur.app/eula">contrat de licence</a>). Ce dépôt contient les installeurs et les fichiers de mise à jour ; le code source n'est pas public. Les noms et données des images sont fictifs. · <a href="mailto:contact@getkaptur.app">contact@getkaptur.app</a> · © Sitpi Corp.</sub>
