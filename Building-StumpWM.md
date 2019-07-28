# Building StumpWM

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
