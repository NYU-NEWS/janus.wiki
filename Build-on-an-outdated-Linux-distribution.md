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