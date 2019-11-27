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

Anyway, Feel free to help new users by listing with your init file below.

Note: Provide link and a brief description of any goodies you've hacked up.

* [dbjergaard](https://gist.github.com/dbjergaard/3901500): Random snippets picked up from the internet
* [alezost](https://github.com/alezost/stumpwmrc): an example of ".stumpwmrc" split into several files
* [equwal](https://github.com/equwal/stumpwm-init): An init that loads a few lightweight contrib modules.
* [billzimmerly](https://gist.github.com/dbjergaard/8776184): Show's how to create a custom app menu and run conky
* [tpine](https://github.com/tpine/.stumpwm.d): yet another .stumpwm.d example
* [hjones](https://github.com/herbertjones/my-stumpwm-config): ~/.config/stumpwm/ example with summary and highlights.
* [gwen](http://stumpwm.elektrubadur.se/cgi-bin/wiki/paste.lisp): minimal stumpwd init file.
