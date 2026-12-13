# Re:Zero Satella & Echidna — SDDM Theme

![Preview](preview.png)

Tema oscuro de inicio de sesión para **SDDM**, inspirado en *Re:Zero*: Equidna, Subaru y la neblina de Satella.
*(Dark Re:Zero themed SDDM login screen for Linux.)*

- Neblina animada alrededor del panel de acceso
- Avatar circular sobre el rostro de Subaru
- `愛してる / Aishiteru` con fuente japonesa incluida
- Menú de energía radial (apagar, reiniciar, suspender)

## 1. Instala las dependencias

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

**Debian / Ubuntu / Linux Mint con SDDM en Qt 5** (Debian 12, Ubuntu 24.04, Mint 22)
```bash
sudo apt install sddm git qml-module-qtquick2 qml-module-qtquick-controls2 qml-module-qtquick-window2 qml-module-qtquick-particles2
```

**Debian / Ubuntu con SDDM en Qt 6** (si existe `sddm-greeter-qt6`)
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

**NixOS:** `install.sh` no funciona porque `/usr/share` no se modifica a mano; hay que empaquetar el tema y declararlo en `services.displayManager.sddm`.

## 2. Instala el tema

```bash
git clone https://github.com/<your-username>/rezero-echidna-sddm.git
cd rezero-echidna-sddm
sudo bash install.sh
```

## 3. Pruébalo antes de reiniciar

```bash
# Qt 6
sddm-greeter-qt6 --test-mode --theme /usr/share/sddm/themes/rezero-echidna
# Qt 5
sddm-greeter --test-mode --theme /usr/share/sddm/themes/rezero-echidna
```

## 4. Activa SDDM (si usabas otro gestor de inicio)

Arch, Fedora y openSUSE con systemd:
```bash
sudo systemctl enable --force sddm.service
```

Debian, Ubuntu y Mint:
```bash
sudo dpkg-reconfigure sddm
```

Reinicia el equipo. Para volver a LightDM en Mint: `sudo dpkg-reconfigure lightdm`.

Si el tema no aparece, revisa que `/etc/sddm.conf` no tenga otro `Current=` en `[Theme]`, porque tiene prioridad.

## Desinstalar

```bash
sudo rm -rf /usr/share/sddm/themes/rezero-echidna /usr/local/share/fonts/rezero-echidna /etc/sddm.conf.d/theme.conf
```

## Créditos y licencia

- El **código** está bajo licencia MIT (ver `LICENSE`).
- Proyecto de fan, sin afiliación oficial. *Re:Zero*, sus personajes y las ilustraciones pertenecen a sus respectivos autores y titulares; la licencia MIT no los cubre.
- Fuente Noto Serif JP: SIL Open Font License 1.1.
