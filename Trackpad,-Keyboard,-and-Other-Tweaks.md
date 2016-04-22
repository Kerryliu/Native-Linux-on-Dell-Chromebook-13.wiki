**Keep in mind that while these worked on Arch Linux, they may or may not work on other distributions.**
###Trackpad
- Both `xf86-input-synaptics` and `xf86-input-libinput` work relatively well on the Dell Chromebook, but I found the latter to be slightly better, since it disables the trackpad while typing without any additional configuration.  
- If you wish to use the driver that came with ChromeOS, you could try to install `xf86-input-cmt` from the AUR, or [build it yourself](https://github.com/hugegreenbug/xf86-input-cmt).  

###Keyboard
- Currently I am using the `chromebook` mapping of xkeyboard-config.  You can use this by using `localectl set-x11-keymap us chromebook`.  The full mappings can be found in the `chromebook` section of `/usr/share/X11/xkb/symbols/inet`.  
 - Function key combinations should work fine with `F1..F10`.  When pressed by themselves, the function keys act like they would on ChromeOS.  
 - `Right_Alt` is the modifier key.  ie. `Right_Alt + Backspace` = `Delete` and 'Right_Alt + `UpArrow` = `PageUp`.  
- Backlighting can be enabled with: [chromebook_keyboard_backlight_driver](https://github.com/corcoran/chromebook_keyboard_backlight_driver).  
 - (For Arch Linux, the modules should go in `/lib/modules/extramodules-4.3-ARCH`)
 - For the shortcut keys to change the backlit keyboard brightness, I currently have shortcut keys mapped to `xdotool key --clearmodifiers XF86KbdBrightnessUp` and `xdotool key --clearmodifiers XF86KbdBrightnessDown` using the Gnome keyboard settings. (xdotool needs to be installed for this to work.  )
 - There is now a [package](https://aur.archlinux.org/packages/chromebook_keyboard_backlight_driver/) in the AUR for the backlit keyboard.  

###Other Misc. Tweaks
- To get the boot sequence and grub to show, I added `GRUB_TERMINAL_OUTPUT=console` to the top of `/etc/default/grub`, and reran `grub-mkconfig -o /boot/grub/grub.cfg`
- Microphone sensitivity needs to be at or below 30%ish otherwise it becomes way too sensitive.  
- If you're using grub and the boot messages are all funky, you can add: `GRUB_TERMINAL_OUTPUT=console` at the very front of: `/etc/default/grub` and then update grub.