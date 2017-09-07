Welcome to the wxGo wiki!

## Index

- [Installation Guide](https://github.com/dontpanic92/wxGo/wiki/Installation-Guide)
- [Memory Management](https://github.com/dontpanic92/wxGo/wiki/Memory-Management)
- [Available Go Tags](https://github.com/dontpanic92/wxGo/wiki/Available-Go-Tags)

## FAQ

### Windows

#### Why my `.exe` is so large?

`ld.exe` in all of the MinGW versions that I have tested does not work fine with `-s` option when compiling wxGo. On Linux and Mac, `-s` option is added by default in the `setup_*.go` and can be removed.

### Linux

#### Can I use Gtk2 backend of wxWidgets?

Currently only 64bit version of wxgtk2 is included in wxGo. You can use `-tags gtk2` to enable it, i.e `go get -x -tags gtk2 github.com/dontpanic92/wxGo/wx`.
