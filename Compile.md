## Compile on WSL or Ubuntu 20-24

```bash
sudo apt update && sudo apt upgrade -y
```
```
sudo apt install -y wget rsync nano automake autoconf nasm make git-core cmake python3 bzip2 pkgconf build-essential libtool
sudo apt install python-is-python3
```

## Install `VitaSDK`
```bash
git clone https://github.com/vitasdk-softfp/vdpm
cd vdpm
./bootstrap-vitasdk.sh
echo export VITASDK=/usr/local/vitasdk >> ~/.bashrc
echo export PATH=\$VITASDK/bin:\$PATH >> ~/.bashrc
#Restart terminal or reboot PC
./install-all.sh
```

## Install `mpg123`
```bash
mkdir mpg123 && cd mpg123
wget http://www.mpg123.de/download/mpg123-1.25.10.tar.bz2
tar -xvjf mpg123-1.25.10.tar.bz2
wget https://raw.githubusercontent.com/vitasdk/packages/master/mpg123/mpg123.patch
patch -Np0 -i mpg123.patch
cd mpg123-1.25.10
autoreconf -fi
CFLAGS="-DPSP2 -mfloat-abi=softfp" ./configure --host=arm-vita-eabi --prefix=$VITASDK/arm-vita-eabi --disable-shared --enable-static --enable-fifo=no --enable-ipv6=no --enable-network=no --enable-int-quality=no --with-cpu=neon --with-default-audio=dummy --with-optimization=3
make
make install
```

## Install `openal`
```bash
git clone https://github.com/isage/openal-soft -b vita-1.19.1
cd openal-soft
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=${VITASDK}/share/vita.toolchain.cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_FLAGS=-mfloat-abi=softfp .. && make install
```

## Install `libmathneon`
```bash
git clone https://github.com/Rinnegatamante/math-neon 
cd math-neon
C_FLAGS="-mfloat-abi=softfp" make
make install
```

## Install `vitaShaRK`
```bash
git clone https://github.com/Rinnegatamante/vitaShaRK
cd vitaShaRK
C_FLAGS="-mfloat-abi=softfp" make
make install
```

## Install `imgui-vita`
```bash
git clone https://github.com/Rinnegatamante/imgui-vita.git
cd imgui-vita
C_FLAGS="-mfloat-abi=softfp" make
make install
```

## Install `Kubridge`
```bash
git clone https://github.com/bythos14/kubridge/ -b exceptions_mprotect
cd kubridge
cmake . -DCMAKE_INSTALL_PREFIX=$VITASDK/arm-vita-eabi
cmake --build .
cmake --install .
```

## Install `VitaGL`
```bash
git clone https://github.com/Rinnegatamante/vitaGL
cd vitaGL
make SOFTFP_ABI=1 HAVE_SHADER_CACHE=1 SHARED_RENDERTARGETS=1 DRAW_SPEEDHACK=1 TEXTURES_SPEEDHACK=1 SAMPLERS_SPEEDHACK=1 NO_DEBUG=1 install

```

## Cloning and building `GTASA-vita`
```bash
git clone https://github.com/Dima353/gtasa_vita.git
cd gtasa_vita
make -C libc_bridge install
mkdir build && cd build
cmake .. && make
```

`GTASA.vpk` is located on the path `gtasa_vita/build`
