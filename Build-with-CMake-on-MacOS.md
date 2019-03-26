## Preparation


### install clang(xcode) and other necessary dependencies



### install guile 1.8
```
git clone git@github.com:texmacs/homebrew.git
cd homebrew
brew install guile@1.8.rb
```
### Qt
Qt 5 is for developing only. Please use Qt 4, how to install: https://github.com/cartr/homebrew-qt4 .

For Qt 4:
``` bash
brew tap cartr/qt4
brew tap-pin cartr/qt4
brew install qt@4  # will link qt
```

For Qt 5:

```
brew install qt
# WARN: oh-my-zsh users, please change the next command line
brew link qt --force
```

> NOTICE: You'd better link the specific qt before using it. Otherwise, you have to find the correct cmake options to specify a specific Qt installation. To link Qt4, `brew link qt@4`. To link Qt5, `brew link qt --force`.

## Compiling
```
git clone git@github.com:texmacs/texmacs.git
cd texmacs
mkdir build && cd build

cmake -DCMAKE_INSTALL_PREFIX=./TeXmacs.app/Contents/Resources ..

make -j8
make install
```

The `TeXmacs.app` will be prepared at `build/TeXmacs.app`. You may launch it in the File Browser or using Alfred.

## CMake Options
### How to Use Qt4
```
brew unlink qt
brew link qt@4
cmake -DQT_QMAKE_EXECUTABLE=/usr/local/Cellar/qt@4/4.8.7_5/bin/qmake -DCMAKE_INSTALL_PREFIX=./TeXmacs.app/Contents/Resources ..
```
### How to Use Qt5
```

brew unlink qt@4
brew link qt --force
cmake -DCMAKE_INSTALL_PREFIX=./TeXmacs.app/Contents/Resources -DTEXMACS_GUI=Qt ..
```

## Extra

```
# Execute the following commands in order to make an application-bundle.
#
cp -iRp ../src/Plugins/Cocoa/English.lproj ./TeXmacs.app/Contents/Resources/
cp -ip ../packages/macos/TeXmacs.icns ./TeXmacs.app/Contents/Resources/
cp -ip ../packages/macos/TeXmacs-document.icns ./TeXmacs.app/Contents/Resources/
cp -ip ../packages/macos/PkgInfo ./TeXmacs.app/Contents/
cp -fp ../packages/macos/Info.plist.in ./TeXmacs.app/Contents/Info.plist
perl -pi -e 's/\@DEVEL_VERSION\@/1.99.9/g' ./TeXmacs.app/Contents/Info.plist
perl -pi -e 's/\@SVNREV\@//g' ./TeXmacs.app/Contents/Info.plist
######################################## 
```