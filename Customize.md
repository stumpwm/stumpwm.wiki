# Init file

As StumpWM boots up, it will provide all features you required in your custom init file.

## Default locations

StumpWM recognizes these names/locations for its init file, in order:

* Unix-traditional: `~/.stumpwmrc`. This is the one commonly referenced in documentation;
* Emacs-style: `~/.stumpwm.d/init.lisp`.
* XDG-style: `~/.config/stumpwm/config`. XDG applications or environments;
* System-Wide: `/etc/stumpwmrc`.

Only the first init file found will be used.

There are also several hooks you can use to attach your hacks. Read the source or stumpwm.info for more details.

StumpWM repository includes a sample of init file called `sample-stumpwmrc.lisp`.
[Get a copy here](https://github.com/stumpwm/stumpwm/blob/master/sample-stumpwmrc.lisp)

# Contributed StumpWM Init files

There are many example StumpWM init files around the internet that are easily found with Search Engines as Google or DuckDuckGo.

Anyway, feel free to help new users by listing with your init file below.

Note: Provide link and a brief description of any goodies you've hacked up.

* [alezost](https://github.com/alezost/stumpwmrc): an example of ".stumpwmrc" split into several files
* [equwal](https://github.com/equwal/stumpwm-init): An init that loads a few lightweight contrib modules.
* [tpine](https://github.com/tpine/.stumpwm.d): .stumpwm.d which adds init package to asdf and uses it to load init dependencies including stumpwm contrib modules.
* [hjones](https://github.com/herbertjones/my-stumpwm-config): ~/.config/stumpwm/ example with summary and highlights.
* [gwen](http://stumpwm.elektrubadur.se/cgi-bin/wiki/paste.lisp): minimal stumpwd init file.
