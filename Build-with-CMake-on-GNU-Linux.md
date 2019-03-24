Take Debian Sid for example.

## Preparation

+ install Qt
+ install guile1.8

## Compiling
```
git clone git@github.com:texmacs/texmacs.git
cd texmacs
mkdir build && cd build

cmake ..  # many build options can be specified here

make -j8
sudo make install
```