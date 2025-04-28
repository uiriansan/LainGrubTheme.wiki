<img src="https://github.com/uiriansan/LainGrubTheme/blob/main/wiki/preview.png" width="100%" />

This theme was designed for a 1920x1080 display. [This guide](https://github.com/uiriansan/LainGrubTheme/wiki/Customizing) explains how to customize it for a different resolution.

# Installation
```bash
$ git clone https://github.com/uiriansan/LainGrubTheme && cd LainGrubTheme && ./install.sh | bash
```

### Manual installation
1. Clone this repo:
> [!NOTE]
> You can also download the compressed files from the [latest release](https://github.com/uiriansan/LainGrubTheme/releases/latest)
```bash
$ git clone --depth=1 https://github.com/uiriansan/LainGrubTheme.git
$ cd LainGrubTheme
```
2. Copy ```lain/``` into ```/boot/grub/themes/```:
```bash
$ sudo cp -r -f lain /boot/grub/themes/
```
3. In ```/etc/default/grub```, uncomment the line that says "GRUB_THEME" and add the path to ```theme.txt```:
```bash
$ sudoedit /etc/default/grub

# It should look like this:
...
GRUB_THEME="/boot/grub/themes/lain/theme.txt"
```
4. Set ```GRUB_GFXMODE=``` to the correct resolution:
```bash
GRUB_GFXMODE=1920x1080
```
5. Optionally, make Grub remember the last option selected by modifying ```GRUB_DEFAULT=``` and ```GRUB_SAVEDEFAULT=```:
```bash
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true # Make sure to uncomment this one.
```

# Special thanks
- [AdisonCavani/distro-grub-themes](https://github.com/AdisonCavani/distro-grub-themes): Code reference;
- [fauux.neocities.org](https://fauux.neocities.org/): Lain banner image;