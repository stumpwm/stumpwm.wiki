Here's a list of programs that provide functionality you may miss from a more
traditional desktop experience feel free to extend this list or provide links
to documentation:

### Volume Control
- Volti

### Network Manager
- nm-applet
- wicd(-gtk)

### Monitor management
- arandr
- grandr
- xrandr (from cli)

### Wallpaper
- feh
- hsetroot
- xsetroot

### Printer config
- system-config-printer

### Screensaver/screen lock
- xscreensaver
- slock

### Mounting Storage Devices

- Mount

People coming from GNOME or KDE might be surprise at first when they try
to access their USB flash drive, for example, and realize that
they were not mount after insertion.

There is nothing wrong with that.

GNOME and KDE are Desktop Environments while StumpWM is _just_ a Window Manager.

- udisks

Many modern Linux distributions (including Ubuntu) use udisks to manage
their storage devices. If you use one of these distributions,
you can mount an USB flash drive using commands like:

`udisks --mount /dev/sdb1`

In Ubuntu there's no executable called `udisks`. If this is the case, use `udiskctl` instead:

`udisksctl mount -b /dev/sdb1`

- udisks-glue

[udisks-glue](https://github.com/fernandotcl/udisks-glue) can be used to automount devices.
