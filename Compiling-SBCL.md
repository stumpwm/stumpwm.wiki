
About
---

Steel Bank Common Lisp (SBCL) is a high performance Common Lisp compiler. It is
open source / free software, with a permissive license. In addition to the
compiler and runtime system for ANSI Common Lisp, it provides an interactive
environment including a debugger, a statistical profiler, a code coverage tool,
and many other extensions.

Getting SBCL
---

Visit SBCL's Download Page to get their latest Tar file:

http://www.sbcl.org/platform-table.html

or Git development version (Recommended):

`git clone git://git.code.sf.net/p/sbcl/sbcl`


The Easy Way
---

The easiest way to have SBCL latest update is having a stable version of SBCL installed via package manager
of your Distribution.

Make sure `$SBCL_HOME` env variable is not set:

```sh
export -n SBCL_HOME
```

Inside SBCL folder, lets prepare it:

```sh
sh make.sh --fancy --prefix="${HOME}/.local/bin"
```

`--fancy`, means to install all nice features, OPTIONAL.

`--prefix`, sets where SBCL will put all of its file, IMPORTANT.

As Debian state its not a good idea to edit `/usr` folders/files.

And we actually do not need to do that.

A good
[alternative](https://standards.freedesktop.org/basedir-spec/basedir-spec-latest.html)
is installing all your local buildings binaries into `${HOME}/.local/bin`
folder.

Once everything is set up, lets install SBCL files:

```sh
INSTALL_ROOT="${HOME}/.local" sh install.sh
```
`INSTALL_ROOT`, set it to `${HOME}.local` as it creates a `bin` folder, if none is existent.

That is it, SBCL is installed. You can run it to make sure:

```sh
exec ${HOME}/.local/bin/sbcl
```

Recall that we have now to SBCL binaries in our system, so we have to set our
local binary as priority once, by setting a new HOME to SBCL:

```sh
export SBCL_HOME="${HOME}/.local/lib/sbcl"
```

NOTE: Make sure to add SBCL binary to your system $PATH:
`echo "export PATH="${HOME}/.local/bin${PATH:+:}$PATH" >> ${HOME}/.bash_profile`

and add in your shell settings file its env variable, eg: .bashrc:

`echo "export PATH="${HOME}/.local/bin${PATH:+:}$PATH" >> ${HOME}/.bash_profile`

_That is it, good hacking_

More info: http://www.sbcl.org/getting.html

Using clbuild
---

An alternative for building sbcl from source is to use the clbuild project. The
bottom of the [[SetUp]] page has the details of setting up stumpwm with swank
using clbuild, and the clbuild instructions are there.

One note: You will need a working sbcl binary for clbuild to compile a new sbcl,
but all the library dependencies will be handled for you, which is sweet.

Disabling SBCL Theading
---

NOTE: Threads are not enabled by default. No need to disable them.

You're probably going to want to disable threading if you're going to run
StumpWM. To do this, create a file called `customize-target-features.lisp' in
SBCL's top directory  Add the
following code:

```cl
    (lambda (features)
      (flet ((enable (x)
               (pushnew x features))
             (disable (x)
               (setf features (remove x features))))
        ;; Everything after this line should start with either `enable' or `disable'
        ;; and be part of this same lambda.
        (disable :sb-thread)))
```
