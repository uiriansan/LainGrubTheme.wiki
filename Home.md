<img src="https://github.com/uiriansan/LainGrubTheme/blob/main/preview.png" width="100%" />

This theme was designed for a 1920x1080 display. [This guide](https://github.com/uiriansan/LainGrubTheme/wiki/Customizing) explains how to customize it for a different resolution.

# Installation
```bash
$ git clone https://github.com/uiriansan/LainGrubTheme && cd LainGrubTheme && ./install.sh | bash
```

### Manual installation
1. Copy ```lain/``` into ```/boot/grub/themes/```:
```bash
$ sudo cp -r -f lain /boot/grub/themes/
```
2. In ```/etc/default/grub```, uncomment the line that says "GRUB_THEME" and add the path to ```theme.txt```:
```bash
$ sudoedit /etc/default/grub

# It should look like this:
...
GRUB_THEME="/boot/grub/themes/lain/theme.txt"
```

# Special thanks
- [AdisonCavani/distro-grub-themes](https://github.com/AdisonCavani/distro-grub-themes): Code reference;
- [fauux.neocities.org](https://fauux.neocities.org/): Lain banner image;