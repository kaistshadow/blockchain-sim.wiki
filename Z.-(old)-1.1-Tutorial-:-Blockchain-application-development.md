BLEEP은 blockchain application 을 쉽게 개발할 수 있도록 데이터 모듈 및 네트워크 모듈을 library 형태로 제공하고 있다.

이 tutorial 에서는 사용자가 어떻게 BLEEP이 제공하는 library를 설치하고, 이를 이용해 간단한 application을 개발할 수 있는지 설명하도록 하겠다.

# Installing dependencies
우선 자신의 개발 환경이 ubuntu linux 환경인지를 확인해야한다. 
우리는 BLEEP이 Ubuntu 16.04 LTS.와 Ubuntu 18.04 LTS.에서 제대로 동작하는 것을 확인하였다. 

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

`make install`을 수행하면 `~/.bleep/` 디렉토리에 컴파일된 BLEEP library가 설치된다.

# Compililing, linking example application
이제 위에서 설치한 BLEEP library 를 import하여 간단한 어플리케이션을 제작해볼 수 있다.
BLEEP library가 제공하는 모듈들의 모든 API들은 [API 문서](https://github.com/kaistshadow/blockchain-sim/wiki/2.-libBLEEP-API)에서 확인할 수 있다. 

우리는 tutorial을 위해 간단한 예제 어플리케이션을 미리 작성해두었다. 
소스는 [node.cpp](https://github.com/kaistshadow/blockchain-sim/blob/release-candidate-v1.0/BLEEPapp/node.cpp)
와 [client.cpp](https://github.com/kaistshadow/blockchain-sim/blob/release-candidate-v1.0/BLEEPapp/client.cpp)에서 
확인할 수 있다. 이들은 BLEEP library가 제공하는 모듈을 사용해 간단한 네트워크 연결 및 메시지 전송을 구현한 어플리케이션이다. 
예제 어플리케이션에 대한 보다 자세한 설명은 [링크](https://github.com/kaistshadow/blockchain-sim/wiki/Appendix.-Tutorial-:-Developing-a-simple-network-application-using-BLEEP-(old)#develop-a-simple-example-application)를 참고하도록 하자.

이 간단한 예제 어플리케이션을 아래의 명령어를 통해 빌드할 수 있다.

```bash
cd ../../BLEEPapp
mkdir build
cd build
cmake ..
make
make install
```

위의 명령어를 사용하면, 네트워크 어플리케이션 예제가 빌드된 것을 확인할 수 있다. (또한, test를 위한 다른 프로그램들도 함께 빌드됨.)

컴파일된 어플리케이션들은 `make install` 명령어를 통해, 시뮬레이터가 인식할 수 있는 plugin형태로 `~/.bleep/plugins` 디렉토리에 설치되므로, 필요할 경우 시뮬레이터 또는 웹 gui를 통해 동작을 확인할 수 있다. 
* 참고 1. [블록체인 에뮬레이션 튜토리얼](https://github.com/kaistshadow/blockchain-sim/wiki/1.2-Tutorial-%3A-Blockchain-emulation)
* 참고 2. [블록체인 평가 튜토리얼](https://github.com/kaistshadow/blockchain-sim/wiki/1.3-Tutorial-%3A-Blockchain-evaluation)

# Executing example application
빌드한 네트워크 어플리케이션의 동작을 확인해보자.

```bash
./LOCAL_NODE_bleep -h
./LOCAL_NODE_bleep -id=143.248.XX.YY
```
위와 같이 자신의 ip주소를 id로 넣어주면, 간단한 디버깅 메시지 출력 이후에, 네트워크 연결을 기다리게 된다.

다른 우분투 머신을 켜고 아래와 같이 또다른 어플리케이션을 동작시킨다면, 위에서 동작시킨 `LOCAL_NODE_bleep`에게 random한 메시지(transaction)을 생성해서 전송하게 된다.
```bash
./LOCAL_NODE_client -id=143.248.XX.ZZ -connect=143.248.XX.YY -txgeninterval=5
```

역시 자신의 ip주소를 id로 세팅하고, 먼저 동작시킨 어플리케이션의 ip 주소를 connect인자에 넣어주었다. 
또한 5초에 한번씩 메시지를 생성하도록 세팅하였다. 

아래와 같이 메시지가 전송되는 것을 확인할 수 있다.
```bash
...
random transaction generated

...
DoSend: write 213 bytes
```

메시지를 받는 것도 확인할 수 있다.
```bash
...
RecvMessage
26 sends 9231 to 13
...
```

