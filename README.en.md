# Re:Zero Satella & Echidna — SDDM Theme

[Español](README.md) | **English**

![Preview](preview.png)

A dark **SDDM** login theme inspired by *Re:Zero*: Echidna, Subaru and Satella's shadow mist.

- Animated mist around the login panel
- Circular avatar over Subaru's face
- `愛してる / Aishiteru` with a bundled Japanese font
- Radial power menu (shut down, reboot, suspend)

## 1. Install the dependencies

**Arch Linux** (Manjaro, EndeavourOS, CachyOS)
```bash
sudo pacman -S --needed sddm qt6-declarative git
```

**Fedora**
```bash
sudo dnf install sddm qt6-qtdeclarative git
```

**openSUSE Tumbleweed**
```bash
sudo zypper install sddm-qt6 qt6-declarative git
```

**Debian / Ubuntu / Linux Mint with Qt 5 SDDM** (Debian 12, Ubuntu 24.04, Mint 22)
```bash
sudo apt install sddm git qml-module-qtquick2 qml-module-qtquick-controls2 qml-module-qtquick-window2 qml-module-qtquick-particles2
```

**Debian / Ubuntu with Qt 6 SDDM** (if `sddm-greeter-qt6` exists)
```bash
sudo apt install sddm git qml6-module-qtquick qml6-module-qtquick-controls qml6-module-qtquick-window qml6-module-qtquick-particles
```

**Void Linux**
```bash
sudo xbps-install -S sddm qt6-declarative git
```

**Gentoo**
```bash
sudo emerge --ask x11-misc/sddm dev-qt/qtdeclarative dev-vcs/git
```

**NixOS:** `install.sh` does not work because `/usr/share` is not edited by hand; package the theme and declare it under `services.displayManager.sddm`.

## 2. Install the theme

```bash
git clone https://github.com/<your-username>/rezero-echidna-sddm.git
cd rezero-echidna-sddm
sudo bash install.sh
```

## 3. Test it before rebooting

```bash
# Qt 6
sddm-greeter-qt6 --test-mode --theme /usr/share/sddm/themes/rezero-echidna
# Qt 5
sddm-greeter --test-mode --theme /usr/share/sddm/themes/rezero-echidna
```

## 4. Enable SDDM (if you used another display manager)

Arch, Fedora and openSUSE with systemd:
```bash
sudo systemctl enable --force sddm.service
```

Debian, Ubuntu and Mint:
```bash
sudo dpkg-reconfigure sddm
```

Reboot your computer. To go back to LightDM on Mint: `sudo dpkg-reconfigure lightdm`.

If the theme does not show up, check that `/etc/sddm.conf` has no other `Current=` under `[Theme]`, since it takes priority.

## Uninstall

```bash
sudo rm -rf /usr/share/sddm/themes/rezero-echidna /usr/local/share/fonts/rezero-echidna /etc/sddm.conf.d/theme.conf
```

## Credits and license

- The **code** is released under the MIT License (see `LICENSE`).
- Unofficial fan project. *Re:Zero*, its characters and the artwork belong to their respective authors and rights holders; the MIT License does not cover them.
- Noto Serif JP font: SIL Open Font License 1.1.
