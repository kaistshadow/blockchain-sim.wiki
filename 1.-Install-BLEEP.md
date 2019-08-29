BLEEP needs a Ubuntu Linux. 
We confirmed that BLEEP works well in Ubuntu 14.04.05 LTS. and Ubuntu 16.04 LTS.

# Installing dependencies

#### Required:
  + gcc, gcc-c++
  + cmake (version >= 3.2) (*)
  + make
  + boost
  + libev
  + glib (version >= 2.32.0) (*)
  + igraph (version >= 0.5.4)
  + xz-utils
  + glibc debuginfo

(*) on Ubuntu 14.04, default installed version of cmake is 3.0.  
Thus, you probably need to manually build cmake or use PPA; 
see https://askubuntu.com/a/610352

(*) on Ubuntu 14.04, you probably need to manually build glib; 
Follow the instructions.
```bash
wget http://ftp.gnome.org/pub/gnome/sources/glib/2.42/glib-2.42.1.tar.xz
tar xaf glib-2.42.1.tar.xz
cd glib-2.42.1; ./configure --prefix=/home/${USER}/.shadow; make; make install
```

Ubuntu renamed libigraph0 to libigraph0v5 sometime between 14.04 and 16.04. Therefore when using a version of Ubuntu older than 16.04, you should replace `libigraph0v5` with `libigraph0`.

```bash
sudo apt-get install -y gcc g++ cmake make libboost-all-dev libev-dev libglib2.0-0 libglib2.0-dev libigraph0v5 libigraph0-dev cmake make xz-utils libc6-dbg libffi-dev
```

# Compile BLEEP library

```bash
git clone https://github.com/kaistshadow/blockchain-sim
cd blockchain-sim
git submodule update --init
cd BLEEPlib
mkdir build
cd build
cmake ..
make
```

# Install BLEEP library

```bash
make install
```

When you executes `make install`, BLEEP library will be installed in `~/.bleep/` directory.

# Compile BLEEP Emulator (shadow)

```bash
cd ../../
mkdir shadow/build
cd shadow/build
cmake ..
make
```

# Install BLEEP emulator (shadow)

```bash
make install
```

`make install`을 수행하면 `~/.shadow/` 디렉토리에 컴파일된 BLEEP emulator(shadow)가 설치된다.

설치된 emulator(shadow)의 path를 아래와 같이 export한다.
```bash
echo "export PATH=$PATH:/home/${USER}/.shadow/bin" >> /home/${USER}/.bashrc
source /home/${USER}/.bashrc
```

설치가 잘 진행되었다면, 아래의 명령어를 통해 shadow version 을 확인할 수 있다.
```
shadow --version
```
실행 결과는 아래와 같다
```
Shadow 2019-04-01 (built 2019-04-01) running GLib v2.42.1 and IGraph v0.7.1
For more information, visit https://shadow.github.io or https://github.com/shadow
```