Some legacy Tips:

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
