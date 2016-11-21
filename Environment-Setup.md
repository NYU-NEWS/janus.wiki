## Build on an outdated Linux distribution

Sometimes you need to build on a testbed which are equipped with older systems such as Ubuntu 14.04 or Ubuntu 12.04. You can try Linuxbrew to install newer packages such as boost and yaml-cpp. Just remember to update the LD_LIBRARY_PATH to let the binary find the correct link path.


```
brew install python
brew install boost
brew install yaml-cpp
brew install openssh
```

Add the following to ~/.bashrc (or ~/.bash_profile if it does not work)

```
export PATH="/home/shuai/.linuxbrew/bin:$PATH"
export MANPATH="/home/shuai/.linuxbrew/share/man:$MANPATH"
export INFOPATH="/home/shuai/.linuxbrew/share/info:$INFOPATH"
export LD_LIBRARY_PATH="/home/shuai/.linuxbrew/lib:$LD_LIBRARY_PATH"
```

## Select python version on newer systems

This is needed if your default python is python3 (on Arch Linux or some other fancy distros). We need to switch the default python to python2. This can be done via pyenv and virtualenv. (This is a bit tricky. pyenv alone cannot do it because it does not support "--enable-framework" flag on Linux systems)

First, install virtualenv and pyenv (with virtualenv support) For example, on Arch, this can be done by:
```
sudo pip install virtualenv
yaourt -S pyenv pyenv-virtualenv
```

(Don't forget to add to $PATH of pyenv directory)

Then, create a virtualenv and select it as the local python for janus. (make sure you are in the janus directory)

```
pyenv virtualenv -p /usr/bin/python2 venv2
pyenv local venv2
```