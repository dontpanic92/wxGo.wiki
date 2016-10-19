For now wxGo can only compile on 64-bit Windows, Linux and Mac OS X, and compiling it will consume ~5GB memory space.

# Windows

## Using official installers

- Download [go](https://golang.org) 1.6 or higher
- Download [mingw-w64](https://mingw-w64.org) OR [tdm-gcc](http://tdm-gcc.tdragon.net/) 5 or higher
- Add `C:\Go\bin` and `C:\TDM-GCC\bin` (change them into your installation path) to %PATH% environment variable
  + Right click StartMenu, and choose `System` (Or right click `My computer` and choose `Properties...`)
  + Click `Advanced System Settings`
  + Choose `Advanced` tab, click `Environment variables...` button
  + Double click `Path` in the `System variables` block (Add/Edit one in the `User variables` block is also OK)
  + Add paths
- `go get -x github.com/dontpanic92/wxGo/wx`

## Using msys2

- Download [msys2](https://msys2.github.io)
- Installing Go 1.6+ from official site
  + Go in msys2 repo is too old
- `ln -s C:/Go/bin/go.exe /usr/bin/go.exe`

# Linux & Mac OS X

### Prerequisites

- go (1.6 or higher)
- gcc (5 or higher) / clang

### Compile and install

`go get -x github.com/dontpanic92/wxGo/wx`
