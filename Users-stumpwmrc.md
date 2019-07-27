# gwern
```cl
    ;; -*-lisp-*-
    ;;paste.lisp --- my Common Lisp package to enhance pasting in Stumpwm
    ;;Copyright (C) 2006 by gwern
    ;;Author: gwern <gwern0@gmail.com>
    ;;License: public domain
    ;;Where: http://stumpwm.elektrubadur.se/cgi-bin/wiki/paste.lisp
    ;;When:  Time-stamp: "2007-01-09 18:08:23 gwern"
    ;;Keywords: local,customization,stumpwm
    ;;Commentary: Allows Emacs-style registers for copying and pasting

    ;;Installation: you can either load this file through your .stumpwmrc by adding
    ;;"(load "/home/who-ever/paste.lisp")" (load requires the full path), or you can
    ;;just copy and paste this in. Omitting the package statements might or might not help.

    ;;Declare what we work with and where we are.
    (defpackage :swm-paste
     (:use :cl :stumpwm))
    (in-package :swm-paste)

    ;;Keybindings
    ;;;Two choices. First choice, is bound to a bunch of number keys. The name is already set for you.
    (defvar *paste-map* nil
     "The default bindings that hang off the paste key.")
    (when (null *paste-map*)
     (setf *paste-map*
           (let ((m (make-sparse-keymap)))
             (define-key m (kbd "1") "set-paste 1")
             (define-key m (kbd "2") "set-paste 2")
             (define-key m (kbd "3") "set-paste 3")
             (define-key m (kbd "4") "set-paste 4")
             (define-key m (kbd "5") "set-paste 5")
             (define-key m (kbd "6") "set-paste 6")
             (define-key m (kbd "7") "set-paste 7")
             (define-key m (kbd "8") "set-paste 8")
             (define-key m (kbd "9") "set-paste 9")
         (define-key m (kbd "M-1") "get-paste 1")
             (define-key m (kbd "M-2") "get-paste 2")
             (define-key m (kbd "M-3") "get-paste 3")
             (define-key m (kbd "M-4") "get-paste 4")
             (define-key m (kbd "M-5") "get-paste 5")
             (define-key m (kbd "M-6") "get-paste 6")
             (define-key m (kbd "M-7") "get-paste 7")
             (define-key m (kbd "M-8") "get-paste 8")
             (define-key m (kbd "M-9") "get-paste 9")
             m)))
    (define-key *root-map* (kbd "P") '*paste-map*)

    ;;;The second choice is to simply use two keys, and specify the name of the register
    ;;;manually as we please.
    (define-key *root-map* (kbd "i") "set-paste")
    (define-key *root-map* (kbd "I") "get-paste")

    ;;Create the hash table, define the creating, deleting ,setting, and getting functions.
    (defparameter *paste-hash* (make-hash-table :test 'equal))

    ;;If you try to set a register when there is no selection, it crashes Stumpwm.
    ;;Rather than add error-checking, simply guarantee there will always be *something*
    (set-x-selection " ")


    (define-stumpwm-command "create-paste" ((paste-number-arg :string "Empty register to create: "))
     (check-type paste-number-arg string)
     (setf 
      (gethash paste-number-arg *paste-hash*) 
      nil)
     )

    (define-stumpwm-command "delete-paste" ((paste-number-arg :string "Register name to delete: "))
     (if 
      (remhash paste-number-arg *paste-hash*) ;delete it
      (echo-string (current-screen) "Deleted.") ;If deletion was successful, it returns true
      (echo-string (current-screen) ;If failed, did not exist
           (concatenate 'string "Register '" paste-number-arg "' " "not deleted. Does not exist?")) 
      )
     )

    (define-stumpwm-command "set-paste" ((paste-number-arg :string "Register name to store in: "))
     (setf 
      (gethash paste-number-arg *paste-hash*) 
      (get-x-selection))
     )

    (define-stumpwm-command "get-paste" ((paste-number-arg :string "Register name to paste from: "))
     (window-send-string 
      (screen-current-window (current-screen)) 
      (check-type (gethash paste-number-arg *paste-hash*) string))   
     )
```

# Billzimmerly


```lisp
;; 20130620 (WBZ) This version of my .stumpwmrc is the culmination
;; of several days of study, experimentation, and asking of help
;; from others. (Beginning on 20130609.)
;;
;; This file is called "~/bin/stump/my.stumpwmrc" and is symbolically
;; linked as follows:
;;
;;   $ cd; ln -s ~/bin/stump/my.stumpwmrc .stumpwmrc
;;
;; All files in the "~/bin/stump" directory are:
;;
;;   all_notes.org - My study notes on this project.
;;   my.desktop ---- Saved with "dump-desktop-to-file."
;;   my.menu ------- Loaded by this file, below.
;;   my.stumpwmrc -- ***This file***, symlinked from ~/.stumpwmrc.
;;   my.windows ---- Saved with "dump-window-placement-rules."

(in-package :stumpwm)

;; Set up the root window characteristics.

(run-shell-command "xsetroot -cursor_name left_ptr -solid black -name root-window")

;; I need CONKY!!! :)

(run-shell-command "/usr/bin/conky")

;; Set the prefix key to something for both hands.

(set-prefix-key (kbd "C-i"))

;; I like at least 10 seconds for messages.

(setf *timeout-wait* 10)

;; Startup message: display the machine's name.

(setf *startup-message* (machine-instance))

;; I like messages to be centered on the screen.

(setf *message-window-gravity* :center)
(setf *input-window-gravity* :center)

;; I thought that this mode-line was fabulous!

(defvar *battery-status-command*
  "acpi -b | awk -F '[ ,]' '{printf \"%s%s\", $3, $5}' | sed s/Discharging/\-/ | sed s/Unknown// | sed s/Full// | sed s/Charging/+/")

(defvar *vol-status-command*
  "amixer get Master | grep '[[:digit:]]\\+%' -o | tr -d '\\n'")

(setf *screen-mode-line-format*
      (list "[^B%n^b] %W^>"
      '(:eval (run-shell-command *battery-status-command* t))
      " | Vol. "
      '(:eval (run-shell-command *vol-status-command* t))
      " | %d"))

(setf *window-format* "%m%n%s%c")

(setf *mode-line-timeout* 1)

;; Turn on the new mode line.

(toggle-mode-line (current-screen)
        (current-head))

;; Factor this xterm-substitute someday.

(define-key *root-map* (kbd "c") 
  "exec urxvt +sb -fn \"xft:Bitstream Vera Sans Mono:pixelsize=20\"")

;; Set the mouse focus.

(setf *mouse-focus-policy* :click)

;; Define the volume control and mute keys.

(define-key *top-map* (kbd "XF86AudioLowerVolume") "exec amixer set Master 5%-")
(define-key *top-map* (kbd "XF86AudioRaiseVolume") "exec amixer set Master 5%+")
(define-key *top-map* (kbd "XF86AudioMute") "exec amixer set Master toggle")

;; Use this command to see window properties; needed by the
;; (define-frame-preference ...) functions, below.

(define-key *root-map* (kbd "I") "show-window-properties")

;; An excellent application menu tool.

(defcommand mymenu () ()
  (labels ((pick (options)
             (let ((selection (stumpwm::select-from-menu (current-screen) options "")))
               (cond
                 ((null selection)
                  (throw 'stumpwm::error "Abort."))
                 ((stringp (second selection))
                  (second selection))
                 (t
                  (pick (cdr selection)))))))
    (let ((choice (pick *app-menu*)))
      (run-shell-command choice))))

;; Load up my custom menu.

(load "~/bin/stump/my.menu")

;; Finally, my preferred setup is four "groups" or "workspaces"
;; named F1, F2, F3, and F4. Switching among them is as simple
;; as "C-i Fn" since they are self-documenting.

;; When running on my main workstation, I like "F1" to automatically
;; start up with Totem at the top left, Emacs at the top right, and
;; Firefox at the bottom. When running on my other computers, don't
;; pre-start any of them.

;; Notice that the previously-saved "my.desktop" and "my.windows"
;; files are simply recalled from files to define where to place
;; the startup programs.

(defun mywm ()
  (run-commands "grename F1")
  (restore-from-file "~/bin/stump/my.desktop")
  (run-commands "gselect 1")
  (restore-window-placement-rules "~/bin/stump/my.windows")
  (define-frame-preference "F1"
    ;; frame raise lock (lock AND raise == jumpto)
    (0 t t :class "Totem")
    (1 t t :class "Firefox")
    (2 t t :title "emacs"))
  (run-commands "exec totem" "emacs" "exec firefox"))

;; Run it at startup -IF- running on the "ztx" machine.
;; (All my other machines have displays that are too small.)

(defun run-ztx ()
  (if (string= (machine-instance) "ztx [127.0.1.1]")
    (mywm)
    ;; else do this...
    (run-commands "grename F1" "gnewbg F2" "gnewbg F3" "gnewbg F4")))

(run-ztx)

------- my.menu file below --------

;;;; -*- Mode: Lisp -*-

;; My custom menu.

(defparameter *app-menu* '(("Audio/Video"
                            ("Audacity" "audacity")
                            ("Banshee" "banshee")
                            ("MVC" "mate-volume-control")
                            ("Totem" "totem"))
                           ("BookShelf"
                            ("ARM ARM" "evince ~/Library/Programming/Assembler/ARM/arm_arm.pdf")
                            ("Bible Study" "xiphos")
                            ("Handbook of Mathematics" "evince ~/Library/Mathematics/Handbook.pdf")
                            ("My Kindle Books" "google-chrome https://read.amazon.com/")
                            ("On LISP" "evince ~/Library/Programming/LISP/onlisp.pdf"))
                           ("Ham Radio"
                            ("Xastir" "xastir"))                           
                           ("Internet"
                            ("Chrome" "google-chrome")
                            ("Firefox" "firefox")
                            ("Google Earth" "/opt/google/earth/free/google-earth")
                            ("Konqueror" "konqueror"))
                           ("Games"
                            ("GnuChess" "xboard"))
                           ("Graphics"
                            ("GIMP" "gimp"))
                           ("Mathematics"
                            ("Maxima" "wxmaxima")
                            ("Sage" "urxvt +sb -fn \"xft:Bitstream Vera Sans Mono:pixelsize=20\" -e /home/bzimmerly/src/sage-5.6/sage"))
                           ("Office Applications"
                            ("Emacs" "emacs")
                            ("Libre Office" "libreoffice"))
                           ("System Tools"
                            ("Ethereal" "gksu /usr/local/bin/ethereal")
                            ("Konqueror" "konqueror")
                            ("Network Connections" "nm-connection-editor")
                            ("VirtualBox" "VirtualBox")
                            )))

(define-key *root-map* (kbd ".") "mymenu")

```