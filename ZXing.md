### Install
```
sudo apt install git cmake
sudo git clone https://github.com/nu-book/zxing-cpp.git
sudo mkdir /usr/lib/zxing-cpp/
sudo cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local -G "Unix Makefiles" -S zxing-cpp/ -B /usr/lib/zxing-cpp/
cd /usr/lib/zxing-cpp/
sudo make install

```
Further reading:
https://stackoverflow.com/questions/66059595/building-zxing-zebra-crossing-library-on-linux