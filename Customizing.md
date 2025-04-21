Let's start changing some values in ```/etc/default/grub/```:

1. Change Grub's resolution:
```bash
# Example: GRUB_GFXMODE=1920x1080
GRUB_GFXMODE=<your_screen_resolution>
```

2. Remember last entry selected on boot:
```bash
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
```

-- --
### Further customization
This theme includes a ```.fig``` file in ```lain/assets/```. You can use [Figma](https://figma.com) to import this file.
<br/><br/>
Note that every part of the theme in ```lain/theme.txt``` has a name matching its representation in the Figma file. The same is true for positions and sizes. You can move things around in Figma, copy their positions/sizes and paste in ```lain/theme.txt```, and it will be displayed in Grub exactly the same.

<img src="https://github.com/uiriansan/LainGrubTheme/blob/main/wiki/figma_position.png" />

You can also change the frame's size to match your screen's resolution. Just select <img src="https://github.com/uiriansan/LainGrubTheme/blob/main/wiki/frame.png" /> in the layers tree and tweak the "Dimensions" property on the right.
