# Building StumpWM 

If you want StumpWM latest features, you will need to install using its sources files.

Luckily, Lisp packages are easy to install.

Here goes some instructions on how to in famous Distributions:

* [[Debian Jessie + StumpWM | Debian-Jessie-and-StumpWM]]
* [[Ubuntu 19.04 + StumpWM built from source | Ubuntu-19.04-Basic-Setup---stumpwm-built-from-source]]

The Git Way:
-------------------

Clone the repository:

`$ git clone git://github.com/stumpwm/stumpwm`

Build StumpWM

`$ cd stumpwm`
`$ autoconf && ./configure && make`

To install StumpWM in its default location

`$ sudo make install`

Hacking StumpWM!
------------------

Tell git about yourself (it can't guess):

`$ git config --global user.name "User Name"`
`$ git config --global user.email "username@foo.com"`

Hack the Stump:

`$ emacs core.lisp`

Commit your changes ($EDITOR will be invoked for your log message, or use git with -m "log message"):

`$ git commit -a`

Review your changes:

`$ git log origin..`

Submit your commits to the mailing list:

`$ git format-patch -o patches origin`
`$ git send-email --to "stumpwm-devel@nongnu.org" patches`

Working with development trees
------------------------------

Sometimes a developer will ask you to try out a bugfix or feature
that exists in their personal git repo, but hasn't yet been pushed
to the upstream repository.

Add a remote repository (ignoring the remote HEAD and only fetching one branch):

`$ git remote add -f -m master -t master foo git://bar.org/~foo/stumpwm`

Check out a local (tracking) copy of the remote master:

`$ git checkout --track -b foo-master foo/master`

Update:

`(on branch foo-master)`
`$ git pull foo`



