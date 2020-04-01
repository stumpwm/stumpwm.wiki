> **Context** This section presents random articles that may work or not in the latest version of StumpWM. Some are duplicate of existent articles with some additional interesting points, that's why they are still kept here. A few, are articles published from before 2010. Nonetheless, they provide historically, or if not, one can with minimal effort update those to the latest StumpWM version.


Frames and windows are concepts borrowed from Emacs and the GNU Screen
program, and should be familiar to users of those programs. Others may
find the terms a little confusing. In other window managers, a
"window" usually refers to a bounded box on the screen, showing output
from a single program. StumpWM splits this into two concepts: the
"frame" is the bounded box, the "window" is the visible output of a
program.

One frame can contain many windows. As new windows are created, they
appear at the top of the window-stack of the current frame. This is
also a little different from other tiling window managers, many of
which automatically create new frames for new windows.

Both frames and windows are ordered by when they were last focused. In
the following commands and documentation, the terms "next" and
"previous" refer to this order. "Other" refers to the most-recently
focused object. Calling "other" commands multiple times will bounce
back and forth between the two most recent objects.

By default, StumpWM starts with a single group, called "Default",
which contains one full-screen frame per head. You can split
individual frames horizontally or vertically using the `hsplit' and
`vsplit' commands, bound to "C-t S" and "C-t s" by default. When a
frame is split, the next-most-recently-focused window is pulled into
the new frame. See the Frames and Windows sections of the manual for a
complete listing of commands.

* Moving Between Frames
Once you have multiple frames, you can move between them in various
ways:

- `fnext' ("C-t o" or "C-t TAB") jumps to the next frame in
  the current group's frame list.
- `fother' ("C-t M-TAB") jumps to the last frame that had
  focus.
- `fselect' ("C-t f") displays numbers on each visible frame: hit a
  number key to move to that frame.
- `move-focus' ("C-t <arrow key>") focus the frame in the direction of
  the arrow key pressed.
- `sibling' (unbound by default) focus the frame from which the
  current frame was split.
* Manipulating Windows

Some commands change which window is currently focused, some move
windows between frames, and some may do both at once.

There are two general ways to move focus between windows: either
between windows belonging to the current frame, or between all windows
within the current group. Within a single frame:

- `next-in-frame' ("C-t C-M-n") focus the next window in the current
  frame's list of windows.
- `prev-in-frame' ("C-t C-M-p") focus the previous window in the
  current frame's list of windows.
- `other-in-frame' ("C-t M-t") focus the most recently focused window
  in the current frame's list of windows.
- `frame-windowlist' (unbound by default) display a menu of windows in
  the currently-focused frame, and allow the user to choose one.
  Alternately, the command `frame-windows' will simply display the
  list of window names, with no menu choice available.

Within the current group, the following commands will go straight to
the specified window. They will never move a window from its original
frame, and so may result in focus switching frames.

- `next' ("C-t M-n") focus the next window in the current group.
- `prev' ("C-t M-p") focus the previous window in the current group.
- `other' or `other-window' (unbound by default) focus the most
  recently focused window in the current group.
- `next-urgent' ("C-t C-u") focus the next window that has marked
  itself "urgent".
- `select' or `select-window' ("C-t '") prompt for the title of a
  window and focus it. Works with partial completion of the
  title.
- `select-window-by-name' (unbound by default) prompt for the title of
  a window and focus it. Requires the window title to be entered
  exactly.
- `select-window-by-number' ("C-t <number>") choose a window by number.
- `windowlist' ("C-t "") display a menu of windows in the
  currently-focused group, and allow the user to choose one.

The following commands always keep the current frame focused. If the
selected window is not in the current frame, it will be pulled there
from wherever it is (hence the "pull" naming scheme).

- `pull' or `pull-window-by-number' ("C-t C-<number>") pull the numbered
  window into the current frame.
- `pull-hidden-next' ("C-t n" or "C-t SPC") pull the next currently
  undisplayed window in the window list into the current frame.
- `pull-hidden-previous' ("C-t p") pull the previous currently
  undisplayed window in the window list into the current frame.
- `pull-hidden-other' ("C-t C-t") pull the most recently focused,
  currently undisplayed window into the current frame.

The following commands move the current window from one frame to
another, bringing focus with them.

- `move-window' ("C-t M-<arrow>") move the currently focused window in
  the direction indicated by the arrow key.
- `exchange-direction' (unbound by default) prompt for a direction,
  then swap the currently focused window with the top window of the
  frame in that direction.

Useful WM Programs
---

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


Ubuntu 19.04 - Basic Setup
---

This is a very simple setup for those who want to build from the Git sources and don't want to use the distribution's version of stumpwm. The below approach is probably NOT suitable if you are already doing other Common Lisp development using the standard Debian/Ubuntu ASDF and Common Lisp Controller configuration. If you want to use the Ubuntu provided cl packages and you want to build stumpwm from source, you  will need to delve into the joys of ASDF and the common-lisp-controller, which has a rather steep learning curve, but is quite powerful once you have done the climb.

The objective for this approach was to have an easy path to grab the latest sources from Git, build,install and run. This appoach does not use the provided SBCL, but instead installs the latest binary from the SBCL download page. 

## Setup

Start by ensuring there is no already installed version of stumpwm or sbcl. The following should do the trick.

````
sudo apt purge stumpwm sbcl
sudo apt autoremove
````

This should remove sbcl and stumpwm and any dependencies that were installed (such as asdf and cl-* packages). Probably a good idea to use something like synaptic to check you don't have any asdf, common-lisp-controller or cl-* packages installed.

Next, download the SBCL binary package from http://www.sbcl.org/platform-table.html . Unpack the downloaded archive and install it iwth

````
sudo INSTALL_ROOT=/usr/local sh ./install.sh
````

This will install sbcl in /usr/local/bin. You may also need to set SBCL_HOME environment variable by adding

````
SBCL_HOME=/usr/local/lib/sbcl
export SBCL_HOME
````

to your .profile file. Don't forget to source your .profile file to get this new variable added to your environment.

At this point, clone the stumpwm repository and cd into the root of the repository. Open the README.md file and follow the instructions to install quicklisp and then build stumpwm. If all builds successfully, install stumpwm using 

````
sudo make install
````

At this point, SBCL, quicklisp and stumpwm are all installed and ready for use. The final step is to setup a desktop envrionment file. This will create a new environment choice in the GDM login window. By clicking on the gears icon, you will see a list of envrionments, including stumpwm. By selecting this envrionment and then entering your password, you will be able to start a stumpwm session. 

Put the following into a file called stumpwm.desktop in /usr/share/xsession

````
[Desktop Entry]
Encoding=UTF-8
Name=Stumpwm
Comment=Tiling, keyboard driven Common Lisp window manager
TryExec=/usr/local/bin/stumpwm
Exec=/usr/local/bin/stumpwm
Type=Application

[X-Window Manager]
SessionManaged=true
````

At this point, probabl;y a good idea to reboot the system.

## Startup Stumpwm

At the login screen, select your user to bring up the password prompt. 
Click on the gears icon to bring up the desktop envrionment list and select stumpwm.
Enter your password and hit enter.

The login can be a little slow, so wait a few seconds. You should see a small window in the top right corner that welcomes you to stumpwm. Don't expect too much - stumpwm is pretty basic initially. You should be able to enter C-t ? (that is control-t ?) to bring up a list of key bindings.


Building StumpWM
---

If you want StumpWM latest features, you will need to install using its sources files.

Luckily, Lisp packages are easy to install.

Here goes some instructions on how to in famous Distributions:

* [[Ubuntu 19.04 + StumpWM built from source | Ubuntu-19.04-Basic-Setup---stumpwm-built-from-source]]


# Compiling StumpWM

Compile StumpWM will require a few packages that are found in most distribution package
repositories.

For Debian:
```sh
sudo apt install sbcl autoconf texinfo install-info
```

Refer to StumpWM's README as to how compile correctly.

# Login Manager

Your Login manager will need to know about StumpWM to generate
a entry to be selected.

Create a file in your $HOME/Desktop folder called `stumpwm.desktop`:

```
[Desktop Entry]
Encoding=UTF-8
Name=StumpWM
Comment=This session logs you into StumpWM
Exec=stumpwm
TryExec=stumpwm
Icon=
Type=Application
```

# Build Failures

## Debian:

If you have previously installed stumpwm via `apt`, you may find that the
stumpwm build fails with `Package XXX/XXX does not exist`. Check the following:

- That your Quicklisp is a recent version:
`cat ~/quicklisp/dists/quicklisp/distinfo.txt`

- If Quicklisp is fairly up-to-date, check where your Quicklisp is loading
  packages from:

```
user@host:~$ sbcl
This is SBCL 1.2.4.debian, an implementation of ANSI Common Lisp.
More information about SBCL is available at <http://www.sbcl.org/>.

SBCL is free software, provided as is, with absolutely no warranty.
It is mostly in the public domain; some portions are provided under
BSD-style licenses.  See the CREDITS and COPYING files in the
distribution for more information.
* (ql:where-is-system "clx")

#P"/usr/share/common-lisp/source/clx/"
*
```

The above (`/usr/share/common-lisp...`) indicates that Quicklisp is loading
packages installed from `apt`. Confirm this by:

```
user@host:~$ dpkg -l | grep -i clx
ii  cl-clx-sbcl   0.7.4-5   amd64     X11 Common Lisp client library for SBCL
user@host:~$
```

Removing the offending packages (`cl-clx-sbcl, cl-ppcre,cl-asdf`)
and re-running the `(ql:quickload...)` from the install procedure up
top should allow your build to proceed.


# Another way to handle the Gimp

1. Use GIMP Single-Window Mode: Windows => Single-Window Mode
   ![Gimp Single-Window Mode](https://ooo.0o0.ooo/2017/11/07/5a0175e77bbc6.png)
2. Enjoy

Or try https://github.com/stumpwm/stumpwm/wiki/HandlingTheGimp

# StumpPatches

Here are some patches users have created.

## No pop-ups ##

Some applications can take a few seconds to load and then pop up suddenly while you are typing away. However dialog boxes in the current application should appear. Put this code in your stumpwmrc to fix things.

For current CVS 2007 May.

```cl
    (defun window-should-seize-focus (window)
      (equalp (xlib:get-wm-class (window-xwin window)) "urxvt"))

    (defun window-in-current-wmgroup (window)
      (equalp (window-wmgroup window)
          (window-wmgroup (frame-window (window-frame window)))))

    (defun window-wmgroup (window)
      (or (ignore-errors (xlib:wm-hints-window-group (xlib:wm-hints (window-xwin window))))
          (gensym)))

    (defgeneric deny-window-request (window deny-list))

    (defun deny-request-p (window deny-list)
      (deny-window-request window deny-list))

    (defmethod deny-window-request (window (deny-list (eql t)))
      t)

    (defmethod deny-window-request (window (deny-list sequence))
      (find-if 'deny-window-request deny-list))

    (defmethod deny-window-request (window deny-list)
      (match-res-or-type window deny-list))

    (defmethod deny-window-request (window (deny-list function))
      (funcall deny-list window))


    (setf *deny-raise-request* nil)
    (setf *deny-map-request*
          (lambda(window) (not
                   (or (window-in-current-wmgroup window)
                   (window-should-seize-focus window)))))

    (setf *deny-raise-request* *deny-map-request*)
```

For the 2006 Debian package

```cl
    (defun window-should-seize-focus (window screen)
      (declare (ignore screen))
      (equalp (xlib:get-wm-class window) "urxvt"))

    (defun window-group (window)
      (or (ignore-errors (xlib:wm-hints-window-group (xlib:wm-hints window)))
          (gensym)))

    (defun window-parent (window)
      (multiple-value-bind (children parent) (xlib:query-tree window)
        (declare (ignore children))
        parent))

    (define-stump-event-handler :map-request (#|parent|# send-event-p window)
      (unless send-event-p
        (let* ((screen (window-screen window))
           (current-window-groupp
           (equalp (window-group window) (window-group (screen-current-window screen)))))
          ;; only absorb it if it's not already managed (it could be iconic)
          (unless (find window (screen-mapped-windows screen) :test 'xlib:window-equal)
        (process-new-window window)
        (absorb-mapped-window screen window))
          ;; Only give the window focus if it is in the current window group, or is somehow expected
          (if (or current-window-groupp
              (window-should-seize-focus window screen))
          (frame-raise-window screen (window-frame screen window) window)
          (hide-window window)))))
```

John Fremlin (john at fremlin.org)


## Reload everything including stumpwmrc ##

The normal reload does not reload the stumpwmrc for some reason. This fixes it

For CVS 2007 May

```cl
    (define-stumpwm-command "reload-all" ()
        (run-commands
         "reload"
         "loadrc"))
```

For the 2006 Debian package

```cl
    (define-stumpwm-command "reload" (screen)
      (echo-string screen "Reloading StumpWM...")
      (asdf:operate 'asdf:load-op :stumpwm)
      (multiple-value-bind (success err rc) (load-rc-file)
        (echo-string screen
             (if success
                 "Reloading StumpWM...Done"
                 (format nil "Error loading ~A: ~A" rc err)))))
```

John Fremlin (john at fremlin.org)


# Ubuntu 12.04 and Gnome and StumpWM


After some initial frustrations, I got StumpWM working with the new Ubuntu LTS (12.04 Precise Pangolin).

#Objective
Get StumpWM working with Gnome, so we can use gnome-panel. (I installed "gnome-session-fallback", I'm not sure if this is required...)

#Caveats
This config initially doesn't load correctly, for some reason. StumpWM loads and shows its greeting message, but the prefix key doesn't work and the background is black (or you might still have the background of the login screen). Luckily, after some sort of ~30 seconds timeout, things finish loading correctly and then everything works perfectly.

(I initially thought it was my restarting the X server with Ctrl-Shift-Backspace that made everything (re)load correctly, but that was just coincidence. It turns out that the Ctrl-Shift-Backspace key sequence does nothing while in the initial "limbo", and things just load automatically after the aforementioned timeout.)

In case you really get stuck, try pressing Ctrl-Alt-F1 to switch to a console, then invoke `kill $(pidof gnome-session)` (or the equivalent with ` but the wiki is foiling me). This should take you back to the graphical login screen.

#Preview
Here's what the end result looks like:
[StumpWM screenshot](http://i.imgur.com/ZVWeR.png)

#Config
## /usr/share/xsessions/gnome-stumpwm.desktop
    [Desktop Entry]
    Name=GNOME StumpWM
    Comment=This session logs you into GNOME with StumpWM
    Exec=gnome-session --session=gnome-stumpwm --debug
    TryExec=gnome-session
    Icon=
    Type=Application
    X-Ubuntu-Gettext-Domain=gnome-session-3.0

## /usr/share/gnome-session/sessions/gnome-stumpwm.session
    [GNOME Session]
    Name=GNOME StumpWM
    RequiredComponents=gnome-panel;gnome-settings-daemon;
    RequiredProviders=windowmanager;
    DefaultProvider-windowmanager=stumpwm
    DefaultProvider-notifications=notify-osd
    DesktopName=GNOME

## /usr/share/applications/stumpwm.desktop
    [Desktop Entry]
    Type=Application
    Name=StumpWM
    Exec=stumpwm
    NoDisplay=true
    # name of loadable control center module
    # name we put on the WM spec check window
    X-GNOME-WMName=StumpWM
    # back compat only
    X-GnomeWMSettingsLibrary=metacity
    X-GNOME-Autostart-Phase=WindowManager
    X-GNOME-Provides=windowmanager
    X-GNOME-Autostart-Notify=true
    X-Ubuntu-Gettext-Domain=stumpwm

#Using the new StumpWM config
Assuming you're using the default graphical lightdm login screen (or similar, such as gdm), simply log out, select the new StumpWM config, then login. What should happen is that part of the loading will happen immediately, then you're left in some kind of limbo for about 30 seconds, then things should finish loading completely, automatically. Theoretically.

# SetUp (legacy)

# For Current visitors  
For the latest setup and install see [README.md](https://github.com/stumpwm/stumpwm#build--start-stumpwm).

These setup instructions are from the old wiki. It is unclear if they
are applicable or even functional.  The information contained within
may be dated or incorrect.  It is preserved here for historical
curiousity only.

## NetBSD Setup ##

If you have pkgsrc-current from http://www.pkgsrc.org and pkgsrc-wip from
http://pkgsrc-wip.sourceforge.net/ set up under your pkgsrc directory (and keep
it updated), installing StumpWM is simply a matter of:


    cd /usr/pkgsrc/lang/clisp && make PKG_OPTIONS.clisp=mit-clx && make install
    cd /usr/pkgsrc/wip/stumpwm && make install

Note: You can substitute mit-clx for new-clx but one or the other is required,
otherwise you may get XLIB errors when trying to compile stumpwm. The most
recent patch (patch-ac) fixed a ./configure error where the --x-includes and
--x-libraries weren't being passed to the configure script in the clisp work
directory. See: http://pkgsrc.se/lang/clisp and the entry made on 2008-03-13 for
details.

## Using clbuild with stumpwm and swank ##

I thought I would throw this out there as I have spent some time recently
getting this working. I had used the stumpwm binary built with the configure &&
make dance, but it does not run swank in the background so the fabulous facility
of running slime-connect and hacking the live window manager was not available.
That and having read about clbuild I wanted to get it working.

One advantage of using this system, is that you will have a working clbuild
implementation at the end of this as well as a working stumpwm, and clbuild
makes possible all those things you could never get working with asdf-install
because of stale packages etc.

Btw. This is just how I managed to get things working on my system. I already
had the git checkout for stumpwm, so I did not change this. I have a feeling
that stumpwm is included in one of the extended package groupings for stumpwm.

I personally use a src subdirectory in my home directory for all of this.

### Installing clbuild ###
This info (and lots more) can be found here:
http://common-lisp.net/project/clbuild/ in the Download and Usage heading. Btw.
clbuild at this point is still sbcl oriented, although it can also build clisp
and clozure CL.

One note: The directions on the project page on the whole are correct, but seem
to be slightly off on some of the details. Below is what worked for me (as of 7
Aug. 2008)

1. do the darcs checkout:

    $ cd ~/src
    $ darcs get http://common-lisp.net/project/clbuild/clbuild

2. Check that you have all the apps that it needs:

    $ cd clbuild
    $ chmod +x clbuild
    $ ./clbuild check

This will give you a list of what is still missing. Btw. if you find yourself
missing sbcl, you can download a binary from the sbcl.org site or if you are on
a debian-based linux system punch this in:

    $ sudo aptitude install sbcl build-essential

That second installs all the essential header files to basically do any
compiling. Thanks to eirik on the #lisp for sorting me out on this. If you are
not using a debian based distro, just make sure you have the needed header files
and compilers etc. to do basic compilations.

3. Personally I ran the standard stuff

    $ ./clbuild update --main-projects

4. And then I thought it would be a good idea to build a nice recent sbcl

    $ ./clbuild update sbcl
    $ ./clbuild compile-implementation sbcl

This gets busy for a while, if you want all the projects sorted out at the same
 time

    $ ./clbuild world --main-projects

Both give a lot of output and eventually finish, and you have a shiny new sbcl
 ready to go, and you don't have to worry about clx, cl-ppcre etc. because they
 are considered part of the standard packages for clbuild. Btw. that takes a
 while is an understatement, they take a long time, like over an hour. Compiling
 just the sbcl is muuuuch shorter.

5. To run the new lisp you just have to do:

    $ ./clbuild lisp 

Now that that is up and running, lets get stumpwm. If anyone knows of the
clbuild way to do this, please let me know.

### Getting StumpWM sources #
Other places on this wiki have instructions on this, such as the top
of this page, but here is what I did:

Check the sources out with git

    $ cd ~/src
    $ git clone git://git.savannah.nongnu.org/stumpwm.git stumpwm

One problem I have bumped into is that when you try and (require :stumpwm) with
the clbuild lisp prompt after linking below it will give a fatal error while
looking for version.lisp in the stumpwm directory. You need to at least
configure the stumpwm package on its own, and for that you will need autoconf,
and makeinfo. On debian based machine this will install what you need:

    $ sudo aptitude install autoconf texinfo
    $ cd ~/src/stumpwm
    $ autoconf
    $ ./configure

And that should leave you ready to go on with the next clbuild bit.

### Getting clbuild to see the project ###

We have the sources. Now we want to link the stumpwm directory into the clbuild
source directory, again I am assuming that the projects are residing in the same
subdirectory. Of course adjust as needed (absolute paths etc.)

    $ cd ../clbuild/source
    $ ln -s ../../stumpwm ./

This lets clbuild see the stumpwm project/directory, now we need to register the
asd file:

    $ cd ..
    $ ./clbuild register-asd stumpwm

And it goes and finds the directory, and registers the .asd file in the system
directory.

Now you have stumpwm just a (require :stumpwm) away in a very up to date sbcl.
Btw. if you have been running stumpwm separately (as I had been) you will need
to ditch your .fasls as they will not be compatible with the new version of sbcl
(most likely).

    $ cd ~/src/stumpwm
    $ find . -iname \*.fasl -exec rm {} \;

### Setting up .xinitrc for stumpwm ###

This one took some getting sorted, and this is what works for me. Here is my
xinitrc.stumpwm without all the comments:

    #!/bin/bash
    exec $HOME/src/clbuild/clbuild lisp --load $HOME/bin/startstump

And here are the complete contents of $HOME/bin/startstump

    ;; -*-lisp-*-
    (require :asdf)
    (require :stumpwm)
    (require :swank)
    (swank-loader::setup)
    ;;(asdf:oos 'asdf:load-op 'swank)
    (swank:create-server :dont-close t)
    ;;(asdf:oos 'asdf:load-op 'stumpwm)
    (stumpwm:stumpwm)

    $ cd
    $ ln -s xinitrc.stumpwm .xinitrc

And that works for me. I personally login to a shell prompt and then call startx
manually because there are certain things that are not handled when using a
display manager to handle my system login, or at least I have not figured out
how to get them to do the right thing, and can't be bothered (ssh agent stuff,
and dbus launching etc.).

If you are using a display manager, then the xinitrc.stumpwm needs to be linked
to .xsession

    $ cd 
    $ ln -s xinitrc.stumpwm .xsession

And then it should be picked up by xdm, gdm, and kdm from what I remember,
although gdm has a bit of a hissy fit about the override, while kdm just adds it
to the list quite sensibly.

That should about cover it. I hope this works for you, and enjoy. I am thrilled
to have this working because clbuild is such a nice piece of software esp. for
maintenance as updating sbcl and packages is just a matter of

    $ ./clbuild world 

and cleaning out old fasls is

    $ ./clbuild clean stumpwm

### Hacking it with slime (slime-connect) ###

This was very easy when I figured it out. All you do is take your current "where
do I find sbcl, slime etc" settings in your .emacs (or other init file) and
substitute the output from:

    $ ./clbuild slime-configuration

This blurps out the needed elisp. I commented out the call to (slime) as this is
not what you want, but the rest is. Your fuzzy completion settings etc. can be
left alone, and they will still work, just the initialization settings for slime
should be replaced with the output from the above command.

Once that is in your .emacs and you have evaluated it, or have restarted emacs,
all you have to do (assuming you are in a running stumpwm instance with your
emacs) is:

    M-x slime-connect
    Return
    Return

And you will be hacking in the stumpwm environment. Btw. remember to:

    ,
    change-package
    stumpwm

So your hacks actually take effect.

#### "protocol version mismatch"  ####

I ran into this and similar messages when I was trying to get things working,
and googling found this irc session.

http://bespin.org/~nef/logs/lisp/08.03.18

According to the excellent advice in the irc session this line fixed the
problem. I mention it only because if you are having problems connecting to
other swank servers you have running putting this in the swank setup code this
might solve the problem.

    (swank-loader::setup)

Hope this helps someone, and if you find errors please just correct them here,
or post a complaint to the stumpwm mailing list which I follow, and will
probably act on.

#### StumpWM on OpenSolaris ####

On recent versions of OpenSolaris (as of `snv_101a`), with StumpWM running on
SBCL, applications such as firefox tend to hang when typing quickly. The reason
for that, is that Solaris has something called IIIF, a framework for inputting
text in different character sets. As of `snv_101a`, it's somewhat broken. The
framework hooks into GTK and then talks to a background daemon, however, when
using StumpWM that daemon isn't running and applications stall. See this forum
thread for more detail:

http://www.opensolaris.org/jive/thread.jspa?threadID=83106&tstart=0

A nice workaround, if you don't need all the different charsets, is to put the
following into your ~/.profile and disable IIIF completely.

    GTK_IM_MODULE=gtk-im-context-simple
    export GTK_IM_MODULE

That stops GTK from loading the IIIF framework that tends to stall applications
while typing fast.


# EnscriptStumpWMCodePDF

Creating all Stumpwm lisp file's pdf
------------------------------------

```sh
	sdir=/path/to/stumpwm
	enscr="enscript -G2r  -Eelisp "   # 125 pages
	enscr="enscript -G2r -U2 -Eelisp "   # 72 pages

	for f in $(sed -n 's@.*(:file "\(.\+\)").*@\1@pg'  $sdir/stumpwm.asd) ; do
       $enscr -p $f.ps  $sdir/$f.lisp
       ps2pdf $f.ps $f.pdf
       rm -f $f.ps
	done

	mv events.pdf elvents.pdf
	pdftk $(sed -n 's@.*(:file "\(.\+\)").*@\1.pdf@pg'  $sdir/stumpwm.asd | sed 's@events.pdf@elvents.pdf@')  cat output  stupwmcode.pdf
	rm -f $(sed -n 's@.*(:file "\(.\+\)").*@\1.pdf@pg'  $sdir/stumpwm.asd | sed 's@events.pdf@elvents.pdf@')
```


# StumpWMStartScript

[UPDATE] Current, since stumpwm is in a git repo is needed to change the sh
`go-update' function, changing `cvs up' for `git pull origin' --
[Exal](http://stumpwm.antidesktop.net/cgi-bin/wiki/Exal)

```sh
    #! /bin/sh
    # ``start-stumpwm.sh'' created on Saturday February 03, 09:56PM 2007 by simias
    # Last update: <Friday May 18, 06:46PM 2007 by simias>


    # stumpwm directory, supposed to be cvs directory (with the ChangeLog, the .lisps stumpwm.sbcl etc...)
    stumpwm_dir="/home/simias/dev/lisp/stumpwm"
    # name of the log file to redirect lisp output into
    stumpwm_log="stumpwm.log"

    # function called for updating stumpmw
    do_update()
    {
        # go to the stumpwm dir
        cd "$stumpwm_dir"
        # cvs update
        cvs up
        # generate stumpwm.info (optional)
        makeinfo stumpwm.texi
        # remove fasls, forcing recompile
        rm -f *.fasl
    }

    export DISPLAY=${DISPLAY:-':0.0'}
    message='What do you want to do?'

    while :
    do
        # pop up window
        xmessage -buttons 'Start stumpwm','Start twm','Xterm','Update stumpwm','Display stumpwm log tail','Quit','Restart this script' -default 'Start stumpwm' -nearmouse "$message"
        ret=$?
        # the return value is 100 + <button number>
        # so here, 'Start stumpwm' is 101, 'Start twm' is 102 etc...
        case $ret in
        # 'Start stumpwm'
        "101")
            cd ~
            # this starts stumpwm itself, change if you don't use 'stumpwm.sbcl' in the repository
            # you can also remove the '2>&1 > $stumpwm_log' if you don't want to send the output
            # to the log file
            ${stumpwm_dir}/stumpwm.sbcl > $stumpwm_log 2>&1
            message='Stumpwm exited'
            ;;
        # 'Start twm'
        "102")
            cd ~
            # this starts twm (default window manager for X11)
            # you can of course change this to ratpoison or any other window manager
            twm
            message='twm exited'
            ;;
        "103")
        # 'Xterm'
            xterm&
            ;;
        # 'Update stumpwm'
        "104")
            # call do_update() above
            do_update
            # then print the head of the changelog in the pop up window
            # 200 is the number of lines printed
            # you can change 'head -n 200' to 'cat' if you want to print the whole ChangeLog
            message=`head -n 200 "$stumpwm_dir/ChangeLog"`
            ;;
        # 'Display stumpwm log tail'
        "105")
            message=`tail -n 200 $stumpwm_log`
            ;;
        # 'Quit'
        "106")
            # exit the script
            exit 0
            ;;
        # 'Restart this script'
        "107")
            # executes this script
            # this can be usefull if you make changes to this script
            # and want to update an already running instance without exiting (and possibly exiting X if called from .xinitrc)
            exec $0
            ;;
        *)
            message="Unknown event ($ret)"
        esac
    done
```


# HandlingTheGimp

# Intro #

A lot of people ask about a floating mode for StumpWM to handle programs like
The Gimp that spawn many small windows and thus are (seemingly) difficult to
handle in a tiling window manager. Some people even run a nested X server with a
floating wm just for this case.

My (jli's) setup for the Gimp is a "gimp" StumpWM command which creates a new
Group named "gimp", loads a saved layout for the group, loads saved window
placement rules, and starts the Gimp, with all the windows going to their
predefined places. I find it works quite well, and it should extend to cover
other programs as well. If you have any comments, suggestions, etc., please poke
me in #stumpwm!

# Step-by-step instructions #

## Define a layout ##

My layout looks like this:
```
    ------------
   |0  |2       |
   |   |        |
   |---|        |
   |1  |        |
   |   |        |
    ------------
```
The little windows fit in frames 0 and 1 and the main image windows (and
everything else) go in frame 2. Save this layout to a file with the dump-group
command.

My file for a 1024x768 screen is:

    #S(STUMPWM::GDUMP :NUMBER 2. :NAME "gimp"
       :TREE
       (((#S(STUMPWM::FDUMP :NUMBER 0. :X 0. :Y 0. :WIDTH 265.
             :HEIGHT 384. :WINDOWS nil :CURRENT nil)
          #S(STUMPWM::FDUMP :NUMBER 1. :X 0. :Y 384. :WIDTH 265.
             :HEIGHT 384. :WINDOWS nil :CURRENT nil))
         #S(STUMPWM::FDUMP :NUMBER 2. :X 265. :Y 0. :WIDTH 759.
            :HEIGHT 768. :WINDOWS nil
            :CURRENT nil)))
       :CURRENT 1.)



## Define window placement rules ##

Start the Gimp and place the windows in the frames you want them to go. Now
define rules for each of the windows with the remember command (answer yes for
locking to the group[1] and no for using the title). Dump the rules to a file
with dump-rules. The rules created by "remember" aren't perfect, so you'll need
to tweak them a bit.

Mine is this:

    ((#1="gimp" 0. t t :CLASS "Gimp" :INSTANCE "gimp" :ROLE "gimp-toolbox")
     (#1# 1. t t :CLASS "Gimp" :INSTANCE "gimp" :ROLE "gimp-dock")
     (#1# 2. t t :CLASS "Gimp" :INSTANCE "gimp"))


I manually placed that last rule at the end. Any windows that are part of the
Gimp (except for the two default windows) will open in the biggest "main" frame
of the group.

[1] Locking to the group just means that StumpWM will try to place the window in
A Group with the same name as the group in which you originally defined the
rule.

## Define the gimp command ##

Here's what I have in my ~/.stumpwmrc. This macro defines a StumpWM command for
Creating a new group, loading the layout, loading the rules, and starting the
program.

    ;; courtesy of Peter Seibel
    (defmacro with-gensyms ((&rest names) &body body)
      `(let ,(loop for n in names collect `(,n (gensym)))
         ,@body))

    (defmacro program-with-layout (name &key (command (string-downcase (string name)))
                                   (props `'(:class ,(string-capitalize command))))
      (with-gensyms (s w h files-path layout rules)
        `(defcommand ,name () ()
           (let* ((,s (current-screen))
                  (,w (prin1-to-string (screen-width ,s)))
                  (,h (prin1-to-string (screen-height ,s)))
                  (,files-path "/home/jli/etc/stumpwm_files/")
                  (,layout (concat ,files-path ,command "-layout-" ,w "x" ,h))
                  (,rules (concat ,files-path ,command "-rules")))
             (gnew ,command)
             (restore-from-file ,layout)
             (restore-window-placement-rules ,rules)
             (run-or-raise ,command ,props)
             (place-existing-windows))))) ; needed if command was already run

    (program-with-layout gimp)

I keep my layout and rules in ~/etc/stumpwm_files/. The rules file is named
"gimp-rules" and the layout is named depending on screen resolution (e.g.,
"gimp-layout-1024x768"). The layout loaded will depend on your screen's
resolution when you call the newly-defined gimp command.

You can call the command like any other regular StumpWM command. Use <kbd>C-t ;
Gimp</kbd> or bind it to a key with `(define-key *root-map* (kbd "G") "gimp")`.

If you only use StumpWM on a single computer, or if all the screens you use have
The Same resolution, here's a simpler version of the above macro that doesn't
use gensyms or the `with-gensyms` macro.

    (defmacro program-with-layout (name &key (command (string-downcase (string name)))
                                   (props `'(:class ,(string-capitalize command))))
      `(defcommand ,name () ()
         (gnew ,command)
         (restore-from-file ,(concat "/home/you/etc/stumpwm_files/"
                                     command "-layout"))
         (restore-window-placement-rules ,(concat "/home/you/etc/stumpwm_files/"
                                                  command "-rules"))
         (run-or-raise ,command ,props)
         (place-existing-windows))) ; needed if the command has already been run


# Conclusion #

More work initially than just using a floating wm, and you have to define
layouts for different resolutions, but less work than adding a floating layer to
StumpWM :). Hope it helps.



# StumpWM on Xubuntu XFCE

Up until recently I have been using the standard Ubuntu and using exporting the
window manager in my .gnomerc, but this no longer works for some reason with the
latest release. I had hacked things to still have the nice things in Ubuntu
working (detecting and mounting plugin hardware, etc. all the stuff that I don't
want to spend hours configuring any more), but it was causing a lot of grief
with sbcl and locale's etc.

Then someone introduced me to Xubuntu, which solved a bunch of the annoyances I
had with the gnome based desktop in Ubuntu, and along the way I figured out how
to have the XFCE desktop and Canonical Add-ons working with the only window
manager worth having. :)

Very easy: assuming you have an executable file (in my case xinitrc.stumpwm in
my home directory) that will start stumpwm for you all you have to do, is login or
start x which will start all the xfce4 stuff.

Open the Settings Manager (Applications -> Settings -> Settings Manager).

Open the Sessions and Startup and in the "Logout Sessions" section make sure the
"Automatically save session on logout" button is selected. 

Open the "Autostarted apps" window. Personally I got rid of PulseAudio (because
it sucks in just about every way), and all the Tracker stuff that I don't use
anyway. At the bottom hit the "+Add" button, Fill in the fields as appropriate,
making sure the command field is pointing to your startstump executable script.
Hit okay, make sure the new entry's button is selected. 

Open the "Session" tab, find the "xfwm4" entry and change its "Restart Style" to "Never".
Close window.

Open a console and do this:

    $ killall xfwm4

Now log out of the session, and log back in.

You should now have everything start up, including StumpWM, and you are away to
the races.

The last thing I do is go back to "Sessions and Startup" in the "Settings
Manager" and unselect the "Automatically save session on logout" button.


