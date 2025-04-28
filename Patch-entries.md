There are some limitations to what a GRUB theme can do. By default, some GRUB entries have really long names and no icons (e.g. os-prober entries and Advanced options). To change this, we need to edit some GRUB scripts located in ```/etc/grub.d/```. Run ```patch_entries.sh``` to apply the patches described bellow.

| Before | After |
| ------ | ----- |
| <img src="https://github.com/uiriansan/LainGrubTheme/blob/main/wiki/nopatch.png" width="100%" /> | <img src="https://github.com/uiriansan/LainGrubTheme/blob/main/wiki/preview.png" width="100%" /> |

Just run the script:
```bash
$ cd LainGrubTheme/
$ ./patch_entries.sh
```
## Patching manually

### Removing the partition names from os-prober entries:
1. ```sudoedit``` ```/etc/grub.d/30_os-prober```. Find every occurrence of ```onstr="$(gettext_printf "(on %s)" "${DEVICE}")"``` and remove everything between quotes:
```bash
# from:
onstr="$(gettext_printf "(on %s)" "${DEVICE}")"
# to:
onstr=""
```
or with sed:
```bash
$ sudo sed -i 's/onstr="$(gettext_printf "(on %s)" "${DEVICE}")"/onstr=""/g' /etc/grub.d/30_os-prober
```

### Use short names for os-prober entries ("Windows" instead of "Windows Boot Manager..."):
1. In ```/etc/grub.d/30_os-prober```, find the line below and replace the "-f 2" by "-f 3":
```bash 
# from:
LONGNAME="`echo ${OS} | cut -d ':' -f 2 | tr '^' ' '`"
# to:
LONGNAME="`echo ${OS} | cut -d ':' -f 3 | tr '^' ' '`"
```
or with sed:
```bash
$ sudo sed -i 's/LONGNAME="`echo ${OS} | cut -d '"'"':'"'"' -f 2 | tr '"'"'^'"'"' '"'"' '"'"'`"/LONGNAME="`echo ${OS} | cut -d '"'"':'"'"' -f 3 | tr '"'"'^'"'"' '"'"' '"'"'`"/g' /etc/grub.d/30_os-prober
```

### Place os-prober entries before Linux:
1. Grub order the entries based on the alphabetical order of their scripts inside /etc/grub.d/. That means you can reorder them by simply changing their names. Rename ```/etc/grub.d/30_os-prober``` to ```/etc/grub.d/05_os-prober```:
```bash
$ sudo mv /etc/grub.d/30_os-prober /etc/grub.d/05_os-prober
```
Because the Linux entries are generated in the script ```10_linux```, by placing ```_os-prober``` before it will make OSProber entries appear first.

### Add icon to "Advanced options" and rename "Advanced options for <OS>" to "Options for <OS>":
1. ```sudoedit``` ```/etc/grub.d/10_linux```. Find and replace all occurrences of the following text:
```bash
# from:
gettext_printf "Advanced options for %s" "${OS}" | grub_quote)' \$menuentry_id_option...
# to:
gettext_printf "Options for %s" "${OS}" | cut -d ' ' -f1,2,3 | grub_quote)' --class advanced_options \$menuentry_id_option...
```
or with sed:
```bash
$ sudo sed -i 's/gettext_printf "Advanced options for %s" "\${OS}" | grub_quote)'"'"' /gettext_printf "Options for %s" "\${OS}" | cut -d '"'"' '"'"' -f1,2,3 | grub_quote)'"'"' --class advanced_options /g' /etc/grub.d/10_linux
```
The line above change the way the entries are displayed and add the "advance_options" class to them. Grub uses these classes to assign icons from the ```theme/icons/``` dir.

### Add icon to "UEFI Firmware Settings":
1. ```sudoedit``` ```/etc/grub.d/30_uefi-firmware```. Find the following line and add ```--class uefi_firmware_settings```:
```bash
# from:
menuentry '$LABEL' \$menuentry_id_option 'uefi-firmware' {
# to:
menuentry '$LABEL' --class uefi_firmware_settings \$menuentry_id_option 'uefi-firmware' {
```
or with sed:
```bash
$ sudo sed -i 's/menuentry '"'"'$LABEL'"'"' \\\$menuentry_id_option/menuentry '"'"'$LABEL'"'"' --class uefi_firmware_settings \\\$menuentry_id_option/g' /etc/grub.d/30_uefi-firmware
```

>[!NOTE]
> You have to generate the Grub config to apply these changes:
> ```bash
> $ sudo grub-mkconfig -o /boot/grub/grub.cfg
>```