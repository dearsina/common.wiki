### Install
```
cd /usr/lib/
git clone https://github.com/nu-book/zxing-cpp.git
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local -G "Unix Makefiles" ..
make install
```