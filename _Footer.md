Thanks to the notes [here](https://github.com/rmacoslib/r-macos-rtools/issues/11) by @coatless. 

Run in the command line:

```
sudo installer -pkg \
/Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg \
-target /
```

Fix `~/.R/Makevars`:

```
sudo touch ~/.R/Makevars && sudo echo 'CPPFLAGS="-isystem /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include"' >> ~/.R/Makevars
```