Welcome to the Shutter wiki!

# Workarounds

## Crashes and limited functionality for DWM users

Please use the following two DWM patches to make Shutter work with DWM:

For getting rid of the crash on startup: https://github.com/bakkeby/patches/blob/master/dwm/dwm-netclientliststacking-6.2.diff

For detecting windows correctly in Window Capture mode: https://dwm.suckless.org/patches/ewmhtags/

## Second instance crash (for versions up to 0.95)

If Shutter crashes on opening a second instance, apply the following patches to your Gtk2-Unique library (or get them into your distro's package):

https://aur.archlinux.org/cgit/aur.git/tree/fix_segfault_2nd_instance.patch?h=perl-gtk2-unique&id=df98d4f2635910b86733892c1798f317ba52c26d

https://aur.archlinux.org/cgit/aur.git/tree/perl-gtk2-unique.patch?h=perl-gtk2-unique&id=df98d4f2635910b86733892c1798f317ba52c26d