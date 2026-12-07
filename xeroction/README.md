# Devenir un xeroction

Le **xeroction**, c'est le niveau le plus haut de ton propre xerboxion : celui qui le tient, qui a sa clé, et à qui tout ce qui tourne
répond. Devenir le xeroction de ton xerboxion, c'est cinq pas, les mêmes partout : seule la façon de poser xb change selon la machine.
(Le rang xeroction du nexus, lui, ne se prend pas : il se donne.) Définition : [wiki/xeroction](https://labo.j0bot.ch/wiki/xeroction).

## Les cinq pas

1. **Poser xb** : un seul binaire, sans dépendance (ci-dessous, selon ta machine).
2. **Te connecter** : `xb init` montre un code QR ; tu l'approuves depuis un appareil déjà connecté (ou tu crées ton compte).
3. **Devenir boxion** : `xb devenir boxion` ; ta machine garde une copie complète de ton xerboxion, hors ligne ([boxion](https://github.com/J0bot/boxion)).
4. **Poser ta clé** : ta clé publique GPG, celle de ta clé USB : `xb xion cle ma-cle.asc`. Tout ce que fait ton xion est alors chiffré pour toi seul ([xion](https://github.com/J0bot/xion)).
5. **Ouvrir ton xer** : `xb xer` ; le cube, le xerminal (F2), π, le menu (Échap), le plein écran (F11, Maj+F11 : tous les écrans).

## Selon ta machine

### Windows 11 et Windows 10 (64 bits)
- **Le plus simple** : télécharge [l'installeur MSI](https://github.com/J0bot/xerboxion-builds/releases/latest/download/xerboxion-2.0.0-windows-x86_64.msi) et double-clique. Il pose xb et xb labo, un raccourci « Xerboxion » (le menu Démarrer et le bureau) et un raccourci « xb (terminal) ». Pas besoin d'être administrateur.
- **À la main** (PowerShell) :
  ```powershell
  iwr https://github.com/J0bot/xerboxion-builds/releases/latest/download/xb-windows-x86_64.exe -OutFile xb.exe
  .\xb.exe installer
  ```
- Les binaires ne sont pas encore signés : si Windows Defender bloque xb, autorise ce fichier-là seulement (et vérifie son empreinte dans `SHA256SUMS`), jamais en désactivant Defender.
- tmux vit dans WSL : `wsl --install -d Debian`, puis la section Debian dans WSL.

### Debian, Ubuntu, Linux Mint, Pop!_OS (x86_64)
```sh
curl -L https://github.com/J0bot/xerboxion-builds/releases/latest/download/xb-linux-x86_64 -o xb && chmod +x xb && ./xb installer
```
xb labo (le xer) a besoin d'un bureau (X11 ou Wayland). Pour tmux : `sudo apt install tmux`.

### Arch, Manjaro, EndeavourOS
Le même binaire que Debian :
```sh
curl -L https://github.com/J0bot/xerboxion-builds/releases/latest/download/xb-linux-x86_64 -o xb && chmod +x xb && ./xb installer
```
`xb devenir coureur` installe Rust et ce qu'il faut avec pacman.

### Raspberry Pi (Pi 3, 4, 5, Zero 2 W)
Avec Raspberry Pi OS **64 bits** (ou Debian/Ubuntu ARM64) :
```sh
curl -L https://github.com/J0bot/xerboxion-builds/releases/latest/download/xb-linux-aarch64 -o xb && chmod +x xb && ./xb installer
```
Un Pi avec un disque (pas une carte SD) fait un très bon boxion. Raspberry Pi OS 32 bits et le Pi Zero (le premier) : pas encore.

### macOS (Apple Silicon et Intel)
```sh
curl -L https://github.com/J0bot/xerboxion-builds/releases/latest/download/xb-macos-aarch64 -o xb   # Intel : xb-macos-x86_64
chmod +x xb && xattr -d com.apple.quarantine xb && ./xb installer
```

### ESP8266 (D1 mini, NodeMCU)
Elle n'a pas de système : on y pose le **xion** depuis un ordinateur qui a xb (et PlatformIO) :
```sh
xb xerbot            # ce qui est branché
xb xerbot flasher    # le xion : Wi-Fi, CubionLink par ESP-NOW, π sur un écran OLED
xb xerbot wifi       # lui donne le Wi-Fi de cet ordinateur (fait tout seul après le flash)
```
Firmware et spec : [J0bot/xion](https://github.com/J0bot/xion).

### ESP32 (C3, S3, C6)
La carte des bions, en Rust. Le xion ESP32 arrive (proposed) ; en attendant, `xb xerbot` la reconnaît, et `xb cartes` dit l'outil à utiliser (espflash).

### Arduino (MKR WiFi 1010, Nano 33 IoT, Uno)
Depuis un ordinateur qui a xb : `xb xerbot flasher` pose le croquis du xerbot sur une MKR ; `xb flasher arduino` pour les autres cartes (arduino-cli).

### Raspberry Pi Pico (RP2040, RP2350)
`xb cartes` la reconnaît en mode BOOTSEL (le disque RPI-RP2) ; le xion du Pico arrive (proposed).

### iPhone
L'app [ploxi0n](https://github.com/J0bot/ploxi0n) : le xer sur le téléphone, et le QR qui connecte xb.

### Android
Pour l'instant, le xer dans le navigateur ([xerboxion.org](https://xerboxion.org)) ; xb dans Termux arrive (proposed).

### TempleOS
Pas de réseau, 640 × 480, seize couleurs, HolyC : le xeroction de TempleOS vit dans le **seption** (le turfu, ce qui n'est pas encore). Le jour où quelqu'un écrit un xion en HolyC, il entre dans le ion. En attendant, c'est la machine la plus pure pour méditer sur π.

## Vérifier

```sh
xb --version        # xb 2.0.0 (Rust)
xb audit            # ta machine, et ce qui est en Rust
xb xion pi          # à combien de chiffres de π est cette machine
```
