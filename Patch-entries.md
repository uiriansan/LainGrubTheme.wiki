There are some limits to what a GRUB theme can do. By default, some GRUB entries have really long names and no icons (e.g. os-prober entries and Advanced options). To change this, we need to edit some GRUB scripts located in ```/etc/grub.d/```. Run ```patch_entries.sh``` to apply the patches described bellow.

| Before | After |
| ------ | ----- |
| <img src="https://github.com/uiriansan/LainGrubTheme/blob/main/wiki/nopatch.png" width="100%" /> | <img src="https://github.com/uiriansan/LainGrubTheme/blob/main/wiki/preview.png" width="100%" /> |

## Patching manually

### Removing the partition names from os-prober entries:
1. ```sudoedit``` ```/etc/grub.d/30_os-prober```. Find every occurrence of ```onstr="$(gettext_printf "(on %s)" "${DEVICE}")"``` and remove everything between quotes:
```bash
# from:
onstr="$(gettext_printf "(on %s)" "${DEVICE}")"
# to:
onstr=""
```

### Use short names for os-prober entries ("Windows" instead of "Windows Boot Manager..."):
1. In ```/etc/grub.d/30_os-prober```, . 
sudo sed -i 's/LONGNAME="`echo ${OS} | cut -d \':\' -f 2 | tr \'^\' \' \'`"/LONGNAME="`echo ${OS} | cut -d \':\' -f 3 | tr \'^\' \' \'`"/g' /etc/grub.d/30_os-prober

# Move os-prober entries before Linux
sudo mv /etc/grub.d/30_os-prober /etc/grub.d/05_os-prober

# Add icon to "Advanced options"
# Change "Advanced options for OS" to "OS Options"
sudo sed -i 's/gettext_printf "Advanced options for %s" "\${OS}" | grub_quote)\' /gettext_printf "Options for %s" "\${OS}" | cut -d \' \' -f1,2,3 | grub_quote)\' --class advanced_options /g' /etc/grub.d/10_linux

# Add icon to "UEFI Firmware Settings"
sudo sed -i 's/menuentry \'$LABEL\' \\\$menuentry_id_option/menuentry \'$LABEL\' --class uefi_firmware_settings \\\$menuentry_id_option/g' /etc/grub.d/30_uefi-firmware

Generate Grub config:
```bash
$ sudo grub-mkconfig -o /boot/grub/grub.cfg
```