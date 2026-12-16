## IP-TV-Player
_With the feature of embedding MPV into the program window_

<img width="850" height="478" alt="img.png" src="img.png" />

### Dependencies:

```
# Ubuntu/Debian 13 (Trixie)
sudo apt install mpv python3 \
  python3-pyside6.qtgui python3-pyside6.qtwidgets python3-pyside6.qtsvg
```

```
# Void-linux
sudo xbps-install -Su mpv python3 \
  python3-pyside6 python3-pyside6-gui python3-pyside6-widgets python3-pyside6-svg
```

```
# Arch-linux
sudo pacman -Syu mpv python pyside6
```

### Install

```
git clone https://github.com/sofijacom/IP-TV-Player.git
cd IP-TV-Player
mkdir -p ~/.local/bin ~/.local/share/applications ~/.local/share/icons/hicolor/48x48/apps
cp ip-tv-player.py ~/.local/bin/ && chmod +x ~/.local/bin/ip-tv-player.py
cp ip-tv-player.png ~/.local/share/icons/hicolor/48x48/apps/
sed 's|^Exec=.*|Exec=/bin/sh -c "exec python3 \\"$HOME/.local/bin/ip-tv-player.py\\""|' \
  ip-tv-player.desktop > ~/.local/share/applications/ip-tv-player.desktop
update-desktop-database ~/.local/share/applications 2>/dev/null
```
