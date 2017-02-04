## 0. Dependencies
You must use [`lightdm`](https://wiki.archlinux.org/index.php/LightDM) as your session manager and [`lightdm-webkit2-greeter`](https://github.com/Antergos/lightdm-webkit2-greeter) as your greeter for lightdm.

## 1. Install the theme

### Arch Linux (and other Arch based distros like Manjaro, Antergos, and Chakra)
You may install the [`lightdm-webkit2-material2`](https://aur.archlinux.org/packages/lightdm-webkit2-theme-material2/) theme using the AUR. See the [AUR wiki page](https://wiki.archlinux.org/index.php/Arch_User_Repository) for information on how to install from the AUR.

If you have pacaur installed, you may use the command below.
```
# pacaur -S lightdm-webkit2-theme-material2
```

### Other Distros
Download the latest release from the [releases page](https://github.com/FallingSnow/lightdm-webkit2-material2/releases). Untar the release into your a material2 folder in your lightdm-webkit2-greeter themes directory, for example `/usr/share/lightdm-webkit/themes/material2`. Make sure you do not have an additional `lightdm-webkit2-material2` folder in your `material2` folder.

## 2. Change theme setting for lightdm-webkit2-greeter
Change your [lightdm-webkit2-greeter](https://github.com/Antergos/lightdm-webkit2-greeter) configuration file (often found at `/etc/lightdm/lightdm-webkit2-greeter.conf`) to the following:
```conf
[greeter]
  webkit_theme        = material2
```