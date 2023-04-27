
## Preparation

+ Install necessary tools: cmake, c++ compiler, git

  Debian: `apt install cmake git g++`

  Fedora: `dnf install cmake git gcc-c++`

+ Optionally install `ccache` to speed up subsequent compilations

  Debian: `apt install ccache`

  Fedora: `dnf install ccache`

+ Install Qt, freetype, sqlite and jpeg libraries

  Debian: `apt install qtbase5-dev libqt5svg5-dev libfreetype-dev libsqlite-dev libjpeg-dev`

  Fedora: `dnf install qt5-qtbase-devel qt5-qtsvg-devel freetype-devel sqlite-devel libjpeg-turbo-devel`

+ Install guile1.8

  Debian:

  ```
  apt install libgmp-dev libltdl-dev
  wget ftp://ftp.gnu.org/gnu/guile/guile-1.8.8.tar.gz
  tar xf guile-1.8.8.tar.gz
  cd guile-1.8.8
  wget https://raw.githubusercontent.com/slowphil/mingw-w64-guile1.8/master/guile-1.8.8-configure.patch
  patch -p1 < guile-1.8.8-configure.patch
  ./configure --disable-static --disable-error-on-warning
  make
  sudo make install
  ```

  Fedora:

  `dnf install compat-guile18-devel`

## Compiling TeXmacs
```
git clone git@github.com:texmacs/texmacs.git
cd texmacs
mkdir build && cd build

cmake ..  # many build options can be specified here

make -j4
sudo make install
```