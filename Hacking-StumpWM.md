Hacking StumpWM
------------

Most users prefer Slime's Swank because its easy to hack with. Call it with eval (`C-t :`)

```lisp
(require 'swank)
(swank:create-server)
```
Once swank loads it returns which port its using, usually `4005`.

Then just call Slime setting port to that number.

#### Emacs / Slime
In Emacs: `m-x slime-connect` with host as either `localhost` or `127.0.0.1` and port as `4005`

A new window will raise in your Emacs buffer with `STUMPWM-USER` as its prompt.

Then lets run any random program from inside slime

`(run-shell-command "vlc")`

Thats it. 

Keep it on.

TIP: You must have to install swank in your system. [QuickLisp](https://www.quicklisp.org) install it easily.

Contributing 
----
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


