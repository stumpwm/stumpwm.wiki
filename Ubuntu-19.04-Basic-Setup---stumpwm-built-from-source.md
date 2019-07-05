# Ubuntu 19.04 - Basic Setup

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






