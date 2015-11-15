# Notes

## Emacs
### Links
Wiki http://www.emacswiki.org/

### Set the behavior of the command and alternate (or option) key
```elisp
(setq ns-command-modifier (quote meta))
(setq ns-alternate-modifier (quote super))
```

### Display names of defined colors
```elisp
M-x list-colors-display 
```

### Cask
http://cask.readthedocs.org/en/latest/


## MacPorts

### Links
https://www.macports.org/

### Uninstall MacPorts
See https://guide.macports.org/chunked/installing.macports.uninstalling.html
<!--
```sh
$ sudo port -fp uninstall --follow-dependents installed
```
-->
```sh
$ sudo port -fp uninstall installed
```
```sh
$ sudo rm -rf \
        /opt/local \
        /Applications/DarwinPorts \
        /Applications/MacPorts \
        /Library/LaunchDaemons/org.macports.* \
        /Library/Receipts/DarwinPorts*.pkg \
        /Library/Receipts/MacPorts*.pkg \
        /Library/StartupItems/DarwinPortsStartup \
        /Library/Tcl/darwinports1.0 \
        /Library/Tcl/macports1.0 \
        ~/.macports
```
