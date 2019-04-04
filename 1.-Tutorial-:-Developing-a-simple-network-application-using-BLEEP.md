# Install
You should install several software components for using BLEEP.
우선, Network simulation 을 위해 shadow simulator 를 설치해야하고, BLEEP이 제공하는 블록체인 library (libBLEEP)의 소스를 다운받아 설치해야한다. 또한, 개발한 블록체인을 시각화하기 위해서는 웹 인터페이스를 사용하기 위해 nodeJS를 설치해야한다.

이 모든 것들을 설치하기 위해, 우리는 파이썬 script를 제공하고 있다. 
파이썬 script 를 통해 설치를 진행하기 전에, 우선 자신의 개발 환경이 ubuntu linux 환경인지를 확인해야한다. 
우리는 Ubuntu 14.04.05 LTS. 와 Ubuntu 16.04 LTS. 에서 BLEEP이 제대로 동작하는 것을 확인하였다. 

개발 환경을 확인했다면, Ubuntu 머신에서 아래의 명령어를 차례로 수행하도록 한다.
```bash
git clone https://github.com/kaistshadow/blockchain-sim
cd blockchain-sim
python setup.py --install
```


설치 과정 중에 에러가 발생하지 않았는지 잘 확인한 이후, 아래의 명령어를 통해 path 를 설정한다.
```bash
source ~/.bashrc
```

설치가 잘 진행되었다면, 아래의 명령어를 통해 shadow version 을 확인할 수 있다.
```
$ shadow --version
```
실행 결과는 아래와 같다
```
Shadow 2019-04-01 (built 2019-04-01) running GLib v2.42.1 and IGraph v0.7.1
For more information, visit https://shadow.github.io or https://github.com/shadow
```

여기까지 진행되었다면, 이제 제공하는 파이썬 script을 이용해, 기본적인 test 를 동작시킬 수 있다.
아래의 코드를 수행하도록 한다.
```bash
python setup.py --test
```

다섯개의 test 가 동작할 것이고, 이중에서 `Test #3: BLEEP-asio` 을 제외한 나머지 테스트가 모두 통과했다면, 정상적으로 BLEEP 및 shadow 가 동작하고 있다는 의미이다. 
ubuntu 16.04 의 경우, 환경에 따라 `Test #1: bitcoin-version-handshake` 가 실패할 수도 있다.

If following message is printed at screen, the simulation was successful.
```
80% tests passed, 1 tests failed out of 5
```
After running tests, you can check the result of tests (stdout, stderr for each node) in the directory `test/`.



# Develop a simple example application
다음으로, BLEEP 이 제공하는 블록체인 모듈을 이용해 간단한 어플리케이션을 제작하고 테스트하도록 한다.

우선 블록체인 모듈 소스 및 빌드파일들이 존재하는 디렉토리로 이동한다
```bash
cd plugins/blockchain-peer
```
이 디렉토리에서 블록체인 노드와 같이 간단하게 네트워크 연결을 맺고 끊는 기능을 가지고 있는 node 를 구현하도록 하겠다.
그리고 node 와 네트워크 연결을 맺을 수 있고 랜덤하게 transaction을 생성해서 node 에게 전송하는 기능을 가지는 client 를 구현하도록 하겠다. 이 간단한 예제에서 node들은 client로부터 transaction을 받고나서 출력만 할 뿐, 추가적인 로직을 수행하지 않도록 한다.

우선 node.cpp 를 보면 다음과 같이 libBLEEP 에서 필요한 모듈을 include 하게 된다. (node.cpp, client.cpp 예제 소스는 repository에 업로드 되어 있음)
```c++
#include "mainmodules/MainEventManager.h"
#include "datamodules/Peer.h"
#include "datamodules/Message.h"
#include "utility/ArgsManager.h"

using namespace libBLEEP;
```
네트워크 통신을 위한 MainEventManager 모듈이 정의되어 있는 MainEventManager.h, PeerId class 를 선언하고 있는 Peer.h, 그리고 네트워크에 전송하는 단위인 Message class 가 선언되어 있는 Message.h 를 include 하였다. 또한, node.cpp 에 커맨드라인 옵션을 쉽게 전달할 수 있도록 도와주는 모듈(ArgsManager)을 ArgsManager.h를 통해 include 하였다.

main 함수안에서 가장 먼저, 아래와 같이 MainEventManager를 초기화 한다. 
```c++
    MainEventManager mainEventManager(gArgs.GetArg("-id", "noid"));
```
이때, 네트워크 상에서 자신의 identification 을 위해, string 변수를 함께 넣어 초기화 하도록 하였다. 자신의 id 값은 커맨드라인 옵션을 통해 전달받거나, 만일 커맨드 라인 옵션이 없을 경우 noid 로 초기화 하도록 한다.

다음으로, 네트워크에서 자신의 이웃 노드들에게 연결을 요청하게 된다.
```c++
    for (auto neighborPeerId : gArgs.GetArgs("-connect"))
        mainEventManager.AsyncConnectPeer(PeerId(neighborPeerId));
```
마찬가지로 커맨드라인 옵션을 통해, 연결하고 싶은 peer node들의 id 를 받아서, 이를 이용해 mainEventManager의 API 인 AsyncConnectPeer를 통해 연결을 요청하였다. 이처럼, mainEventManager 는 네트워크 연결 및 통신을 위한 몇 가지 API들을 제공하게 된다. 이 API들을 이용해 개발자는 자신의 node를 다른 이웃 노드들과 연결시키거나 연결된 이웃 노드들에게 메시지를 전송하는 등의 작업을 수행할 수 있다. 자세한 API 의 semantic 은 [API 문서](https://github.com/kaistshadow/blockchain-sim/wiki/2.-libBLEEP-API)를 참고하도록 하자.

마지막으로, mainEventManager가 제공하는 asynchronous한 event들을 처리하기 위한 mainloop 를 구현한다. 
mainEventManager는 네트워크 I/O와 관련되어 있는 asynchronous한 event들을 처리할 수 있으며(ex: 새로운 메시지를 전송 받음), 이를 위해 Wait 라는 API를 제공한다. 유저는 asynchronous event를 받아서 처리하기 위해 아래와 같은 코드를 구현해야한다. Wait는 asynchronous한 event가 발생할 때마다 return을 하게 되며, user는 발생한 asynchronous event를 확인하고 알맞은 로직을 구현할 수 있다. 
 (개발자노트: 보다 직관적인 API를 위해서는 mainEventManager가 asynchronous event queue를 가지고 있고, 이 event queue에 접근을 할 수 있는 API 를 제공하는 것이 좋을 것이다. 하지만 이를 위해서는 mainEventManager가 자체적으로 thread를 생성해서 event loop thread를 동작시켜야만 하고, 이를 위한 아키텍쳐 디자인은 아직 구현이 안되어 있는 상황이다. )
```c++
    while(true) {
        mainEventManager.Wait(); // main event loop (wait for next event)
        
        switch (mainEventManager.GetEventType()) {
        case AsyncEventEnum::none:
             ...
             ...
        }
    }
```

이제 node에 대한 구현을 완료하였다. 비슷한 방식으로 client에 대한 구현도 할 수 있다.

# Build an application
구현한 node 및 client를 빌드하여, 실제 동작하는 binary를 생성하도록 하자. 
이를 위한 CMake 파일이 예제파일로 이미 구현되어 있으니, 이를 사용하도록 하자.
아래의 명령어를 이용해 빌드를 진행한다.
```bash
mkdir build
cd build
cmake ../
make install
```

이제 프로그램을 돌리기 위한 준비가 완료되었다. `make install`을 통해 빌드된 shadow용 plugin에 대한 설치도 완료하였다.
만일 binary파일을 직접 돌리고 싶다면, 아래의 명령어를 사용해보자
```bash
./LOCAL_NODE_bleep --help
./LOCAL_NODE_client --help
```

# Emulate a developed application using shadow network simulator
BLEEP은 개발한 어플리케이션으로 네트워크를 구성하여 동작시키고 그 결과를 쉽게 확인할 수 있는 기능들을 제공한다.
위에서 개발한 어플리케이션을 BLEEP이 제공하는 네트워크 시뮬레이터([shadow simulator](https://github.com/shadow/shadow)를 이용해 동작시켜 보도록 하자.

우선 아래와 같이 디렉토리를 이동한다.
```bash
cd ../../../test/BLEEP/
```

Shadow simulator는 시뮬레이션을 설정하기 위해 xml파일을 사용한다.
우리는 xml을 통해 시뮬레이션에서 동작시킬 application들에 대한 세팅을 할 수 있다. 이 예제에서는 우리가 미리 구현해놓은 `rc1-eventloop.xml`을 사용할 것이다. 자세한 xml 설정 방법은 [shadow wiki](https://github.com/shadow/shadow/wiki/3.1-Shadow-Config)를 참고하도록 하자.

이제 실제 시뮬레이션을 동작시키도록 하자. 아래와 같이 `shadow` 시뮬레이터를 이용해서 시뮬레이션을 동작시킬 수 있다.
```bash
shadow -d rc1-eventloop-datadir rc1-eventloop.xml
```
위의 명령어는 `-d` 옵션을 통해 shadow 시뮬레이션 결과를 저장할 위치를 `rc1-eventloop-datadir`로 설정한 것이다. 시뮬레이션동안 각 노드에서 stdout, stderr 으로 출력한 내용들은 `rc1-eventloop-datadir/hosts` 디렉토리에 log파일로 저장된다. 

명령어가 실행되면 shadow가 실행로그를 출력하게 되며, 이 중에 아래와 같은 메시지가 있을 경우, 실험이 무사히 진행된 것이다.
```
simulation was shut down cleanly, returning code 0
```

# Debug/Analyze your developed application using visualization
BLEEP은 또한, 개발한 블록체인 어플리케이션을 쉽게 디버깅할 수 있도록, 핵심 event들을 모니터링하고, 시각화할 수 있는 기능을 제공한다.
이 기능은 libBLEEP의 API와 shadow에 구현이 되어 있으므로, 기능을 사용하기 위해서는 libBLEEP을 이용해 구현해야하고, shadow (개발자노트: 우리는 이 기능 구현을 위해 자체적으로 shadow를 수정하여 사용하고 있다. 따라서 shadow를 fork하여 BLEEP의 submodule로 사용하고 있다.)를 이용해 어플리케이션을 동작시켜야만 한다. (개발자노트: libBLEEP의 API가 호출될 때마다 디버깅을 위한 정보들을 shadow에게 전달하게 된다. 현재는 [_MainEventManager_ class](https://github.com/kaistshadow/blockchain-sim/wiki/2.6-MainEventManager-class)의 API만이 이러한 기능을 제공하고 있다.)

이제 위에서 libBLEEP을 이용해 구현해 놓은 간단한 network 어플리케이션을 BLEEP을 이용해 디버깅해보도록 하자. 
BLEEP이 제공하는 web 인터페이스를 통해 어플리케이션을 실행시키고, 시각화된 결과를 확인해볼 것이다.
이를 위해서는 우선 web server를 동작시켜야만 한다. 아래와 같은 명령어를 통해 nodeJS 서버를 동작시키도록 하자.
```bash
cd web-gui
node chat-server.js
```

이제 브라우저를 통해 위에서 동작시킨 웹서버로 접속을 할 수 있다. default로 사용하는 port는 1337이다.
브라우저에서 `http://ip주소:1337/frontend.html`으로 접속을 하면 아래와 같은 화면이 나오게 된다.

[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/web.png]]

`Type command:` 창에, `visualize`라는 명령어를 치면, 웹서버에서 자동적으로 파이썬 실행 스크립트를 동작시키게 되는데, 이 파이썬 스크립트는 위에서 구현한 newtork 어플리케이션을 shadow 상에서 실행하는 동작을 수행하게 된다. (개발자노트: 이 때 실행시키는 파이썬 실행 스크립트는 `test/BLEEP/` 디렉토리에 있는 `test-rc1-eventloop.py` 이며, 이 스크립트는 위에서 실행시킨 `shadow -d rc1-eventloop-datadir rc1-eventloop.xml` 명령어를 실행시키고 shadow 가 출력하는 로그를 `test/BLEEP/rc1-eventloop-datadir/shadow.output`에 저장하게 된다.)(개발자노트: 현재 `visualize` 명령어는 generic한 형태로 구현되어 있지 않다. 즉, `test-rc1-eventloop.py` 라는 스크립트 파일을 실행시키도록 하드코딩되어있고, `rc1-eventloop-datadir/shadow.output`라는 실행로그 파일을 분석하도록 하드코딩되어 있다. 이 부분을 개선하여, 보다 다양한 상황에서 다양한 어플리케이션에 대해 사용할 수 있는 분석/시각화 명령어를 제공할 필요성이 있다. 지금으로썬, BLEEP user 가 새로운 어플리케이션 및 configuration을 동작시키고 시각화하고 싶을 때, 하드코딩된 부분을 직접 수정해야만 한다.)
시뮬레이션이 종료되면, 실행로그에서 event 관련 로그를 파싱하여 웹브라우저로 전송하게 되며, 웹 브라우저는 이 event 관련 로그를 시각화하게 된다.

StartFromBeginning 버튼과, Next 버튼을 이용하면, 받아온 event 로그들을 아래와 같이 step-by-step으로 시각화할 수 있다.
이를 통해, 구현한 어플리케이션이 실제로 어떻게 네트워크를 구성하며 어떤 메시지를 주고 받는지 쉽게 확인하고 디버깅할 수 있다.
`Event logs:`에 찍히는 event들은 `event가 발생한 시간,event 타입,event arguments`의 순서로 출력된다.
예를 들어 `35002000001,UnicastMessage,client2,bleep1,newTx`라는 이벤트는, 글로벌 시뮬레이션 시각으로 35.002000001초에 `UnicastMessage` 이벤트가 발생했고, 이 이벤트는 'client2 노드가 bleep1으로 newTx라는 메시지를 전송요청함'이라는 정보를 담고 있다.

[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/visualize.png]]






