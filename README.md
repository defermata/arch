# PLEASE ALWAYS REFERS TO OFFICIAL DOCS

this works for me. if it's useful to you, good for you.

https://wiki.archlinux.org/title/Installation_guide

https://wiki.archlinux.org/title/General_recommendations

### LXQt

```bash
sudo pacman -S sddm lxqt lxqt-wayland-session labwc xorg-xwayland xdg-utils xdg-desktop-portal-wlr network-manager-applet pipewire-pulse ttf-liberation ttf-dejavu
```

```bash
sudo systemctl enable sddm
```

### Disable Lid Suspend

```bash
# ~/.config/lxqt/lxqt-powermanagement.conf

[General]
enableLidWatcher=true
lidClosedAcAction=-1 # -1 means Nothing
lidClosedAction=-1
lidClosedExtMonAcAction=-1
lidClosedExtMonAction=-1
```
