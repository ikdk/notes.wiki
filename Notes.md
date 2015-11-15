# Notes

## Emacs

### Settings on OS X
GNU Emacs For Mac OS X http://emacsformacosx.com/

#### Set the behavior of the command and alternate (or option) key
```elisp
(setq ns-command-modifier (quote meta))
(setq ns-alternate-modifier (quote super))
```
#### Enter backslash instead of Yen symbol
```elisp
(define-key global-map [?¥] [?\\])
```

### Cask
http://cask.readthedocs.org/en/latest/
```elisp
(require 'cask "~/.cask/cask.el")
(cask-initialize)
```

### Functions

#### Display names of defined colors
```elisp
M-x list-colors-display 
```

### Links
EmacsWiki http://www.emacswiki.org/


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
