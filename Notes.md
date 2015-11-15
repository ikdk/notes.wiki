# Notes

## Emacs
### Links
Wiki http://www.emacswiki.org/

### Set the behavior of the command and alternate (or option) key
```
(setq ns-command-modifier (quote meta))
(setq ns-alternate-modifier (quote super))
```

### Display names of defined colors
```
M-x list-colors-display 
```



## MacPorts

### Links
https://www.macports.org/

### Uninstall MacPorts
See https://guide.macports.org/chunked/installing.macports.uninstalling.html
<!--
```
$ sudo port -fp uninstall --follow-dependents installed
```
-->
```
$ sudo port -fp uninstall installed
```
```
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
