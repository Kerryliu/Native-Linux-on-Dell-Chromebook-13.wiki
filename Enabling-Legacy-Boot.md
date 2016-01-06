###Enable Developer Mode
- In order to continue, Developer Mode needs to be enabled.  You can follow the steps listed on the [Arch Linux Wiki](https://wiki.archlinux.org/index.php/Chrome_OS_devices#Enabling_developer_mode).  

###Install SeaBIOS
- Boot up into ChromeOS, hold `ctrl+D` to skip the scary developer screen on boot.  
- Press `Ctrl + Alt + t` to open up a crosh window.  
- Open a bash shell with the `shell` command.  
- Enter: 
`cd; rm -f flash_chromebook_rom.sh; curl -k -L -O https://johnlewis.ie/flash_chromebook_rom.sh; sudo -E bash flash_chromebook_rom.sh`
This will run the script to install SeaBios.  
When asked, selection option #1 for RW_LEGACY.  This does not require removing the write protect screw and allows you to easily restore ChromeOS.  
- Once the script is done, inside a superuser shell enter: `crossystem dev_boot_usb=1 dev_boot_legacy=1`

###Additional Notes
- To skip the developer screen on boot, you can follow the steps listed on the [Arch Linux Wiki](https://wiki.archlinux.org/index.php/Chrome_OS_devices#Boot_to_SeaBIOS_by_default).  
 - I have not done this, since it requires opening up the laptop and removing the write protect screw.  