Welcome to the wxGo wiki!

## Index

- [Installation Guide](https://github.com/dontpanic92/wxGo/wiki/Installation-Guide)


## FAQ

### Windows

#### Why my `.exe` is so large?

`ld.exe` in all of the MinGW versions that I have tested does not work fine with `-s` option when compiling wxGo. On Linux and Mac, `-s` option is added by default in the `setup_*.go` and can be removed.