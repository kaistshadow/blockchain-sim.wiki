BLEEP은 blockchain application 을 쉽게 동작시켜볼 수 있도록 네트워크 시뮬레이션을 지원하고 있다.

이 tutorial 에서는 사용자가 어떻게 BLEEP이 제공하는 네트워크 시뮬레이터를 설치하고, 이를 이용해 개발한 application을 테스트해볼 수 있는지 설명하도록 하겠다. 

# Installing dependencies
우선 자신의 개발 환경이 ubuntu linux 환경인지를 확인해야한다. 
우리는 BLEEP을 통한 emulation이 Ubuntu 14.04.05 LTS. 와 Ubuntu 16.04 LTS. 에서 제대로 동작하는 것을 확인하였다. 

#### Required:
  + gcc, gcc-c++
  + cmake (version >= 3.0)
  + make
  + glib (version >= 2.32.0) (*)
  + igraph (version >= 0.5.4)
  + xz-utils
  + glibc debuginfo

(*) on Ubuntu 14.04, you probably need to manually build glib; 
Follow the instructions.
```bash
wget http://ftp.gnome.org/pub/gnome/sources/glib/2.42/glib-2.42.1.tar.xz
tar xaf glib-2.42.1.tar.xz
cd glib-2.42.1; ./configure --prefix=/home/${USER}/.shadow; make; make install
```

Ubuntu renamed libigraph0 to libigraph0v5 sometime between 14.04 and 16.04. Therefore when using a version of Ubuntu older than 16.04, you should replace `libigraph0v5` with `libigraph0`.

```bash
sudo apt-get install -y gcc g++ libglib2.0-0 libglib2.0-dev libigraph0v5 libigraph0-dev cmake make xz-utils libc-dbg libffi-dev
```

# Compile BLEEP emulator (shadow)

BLEEP은 blockchain의 simulation을 위해 [shadow open-source simulator](https://github.com/shadow/shadow) 의 [수정된 버젼](https://github.com/kaistshadow/shadow)을 submodule로 포함하고 있다. 

이 submodule을 컴파일하기 위해서는 아래와 같은 명령어를 사용한다.

```bash
git clone https://github.com/kaistshadow/blockchain-sim
cd blockchain-sim
git submodule init
git submodule update
mkdir shadow/build
cd shadow/build
cmake ..
make
```

