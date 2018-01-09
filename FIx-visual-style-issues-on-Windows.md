On Windows, you may find that wxGo programs look ugly - they are using the classic Windows98-like style. Also, if you are using a HiDPI monitor, they also look blurry. In the following screenshot, the left one has the visual issues, and the right one renders normally on Windows 10 with 125% DPI scale.

![classic, blurry vs modern](https://github.com/dontpanic92/wxGo/blob/gh-pages/windows_controls.png)

## Use application manifest to specify modern styles and DPI awarness

[Application Manifest](https://msdn.microsoft.com/en-us/library/windows/desktop/aa374191(v=vs.85).aspx) is an XML file that describes some properties a binary should have. The following manifest solves the two issues mentioned above:

In order to make the manifest take effect, we have to use some tools to embed the file into our binary.

**Option 1: use `mt.exe`**
[`mt.exe`](https://msdn.microsoft.com/en-us/library/windows/desktop/aa375649(v=vs.85).aspx) is a tool that distributed with Windows SDK. On my PC, it is at `C:\Program Files (x86)\Windows Kits\10\bin\10.0.15063.0\x64`.

**Option 2: use `rsrc`**
[`rsrc`](https://github.com/akavel/rsrc) is a program that can compile resources(manifest, icons etc) into a `syso` file. `syso` files can be linked in the normal `go build` process.