# Installing dependencies
BLEEP needs a Ubuntu Linux. 
We confirmed that BLEEP works well in Ubuntu 14.04.05 LTS. and Ubuntu 16.04 LTS.

#### Required:
  + gcc, gcc-c++
  + cmake (version >= 3.2) (*)
  + make
  + boost
  + libev

(*) on Ubuntu 14.04, default installed version of cmake is 3.0.  
Thus, you probably need to manually build cmake or use PPA; 
see https://askubuntu.com/a/610352

```bash
sudo apt-get install -y gcc g++ cmake make libboost-all-dev libev-dev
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