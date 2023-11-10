## Preparation


### install clang(xcode) and other necessary dependencies
```
brew install freetype libjpeg
```



### install guile 1.8
```
git clone git@github.com:texmacs/homebrew.git
# or use https: https://github.com/texmacs/guile.git
cd homebrew
brew install guile@1.8.rb
```
### Qt
Please use Qt 4, how to install: https://github.com/cartr/homebrew-qt4 .

For Qt 4:
``` bash
brew tap cartr/qt4
brew tap-pin cartr/qt4
brew install qt@4  # will link qt
```

> NOTICE: You'd better link the specific qt before using it. Otherwise, you have to find the correct cmake options to specify a specific Qt installation. To link Qt4, `brew link qt@4`. To link Qt5, `brew link qt5 --force`.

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
brew unlink qt5 # optional
brew link qt@4
cmake -DQT_QMAKE_EXECUTABLE=/usr/local/Cellar/qt@4/4.8.7_6/bin/qmake -DCMAKE_INSTALL_PREFIX=./TeXmacs.app/Contents/Resources ..
```

### How to use Qt5 on macOS M1
```
cmake ..  -DCMAKE_INSTALL_PREFIX=~/software -DQT_QMAKE_EXECUTABLE=/opt/homebrew/Cellar/qt@5/5.15.10_1/bin/qmake -DTEXMACS_GUI=Qt
```
