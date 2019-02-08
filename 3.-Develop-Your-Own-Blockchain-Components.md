BLEEP은 블록체인의 로직/알고리즘의 구현을 위해 Network, Transaction, Consensus와 같은 세가지의 모듈을 나누어 구성하고 있다. 
이 Network, Transaction, Consensus 모듈을 구현하기 위해서는, 
BLEEP에서 모듈이 어떻게 작동하며, 다른 모듈과 어떻게 통신을 하는지에 대해 숙지해야한다. 


## 모듈의 인터페이스들
Network, Transaction, Consensus 모듈은 두가지 인터페이스를 통해 다른 모듈과 상호작용하며, 필요한 동작을 수행하게 된다.
그 두가지 인터페이스는 아래와 같다.
* 추상 class에 정의된 함수 인터페이스
* EventCoordinator를 통해 전파(publish/subscribe)되는 Event

함수 인터페이스는 C++에서 제공하는 추상 클래스 및 상속 개념을 활용하여, 모듈 형태로 encapsulate되어 있는 직관적인 인터페이스를 제공하게 된다. 함수 인터페이스 외에 event라는 인터페이스를 제공하는 이유는 여러가지가 있는데, 함수 인터페이스에 비해 보다 더 추상화된 형태의 인터페이스이므로 아래와 같은 형태의 인터페이스를 제공할 수 있기 때문이다. 
1. event가 발생했을 때, 해당 event를 subscribe한 여러 모듈이 하나의 event를 동시에 처리할 수 있다.
2. event (message)를 전달하는 주체와 전달받는 주체를 명시적으로 구분할 수 있다. (Subscriber 클래스와 Publisher 클래스를 활용)
3. 일종의 중앙 message queue를 활용하여 message (event)를 asynchronous하게 처리하도록 구현할 수 있다.  (현재는 구현 안되어 있음.)
4. Network I/O 등 외부 요인으로 발생되는 asynchronous한 현상에 대해 직관적인 처리 인터페이스를 제공할 수 있다. 즉, asynchronous하게 event를 publish.

정리하자면, 함수 인터페이스는 함수 형태로 각 모듈에서 제공하기 때문에 그 context가 명확하며, 각 모듈에 종속적이고 필수적인 기능을 정의하는데에 사용되고, event 인터페이스는 보다 더 추상적인 형태의 인터페이스로써 asynchronous한 event 등 보다 다양한 형태의 동작들을 정의하는데에 사용된다.


## 모듈의 함수 인터페이스
함수 인터페이스는 Network, Transaction, Consensus의 추상 클래스에 순수 가상 함수로 정의되며, 
구현자는 이를 상속받아 실제 함수 내용을 구현하게 된다.

Network모듈에 정의된 순수 가상 함수들은 아래와 같다.
* JoinNetwork : 현재 노드를 Blockchain이 구성하고 있는 P2P 네트워크에 합류시키기 위한 함수
* UnicastMsg(destip : string, msg : Message*) : msg를 IP주소가 destip에 해당하는 노드에게 unicast 하기 위한 함수
* BroadcastMsg(msg : Meesage*) : msg를 P2P 네트워크에 broadcast 시키기 위한 함수

Transaction모듈에 정의된 순수 가상 함수들은 아래와 같다. 
* HandleArrivedTx(tx : Transaction*) : P2P 네트워크로부터 새롭게 전송받은 tx를 처리하기 위한 함수 (TODO : 추후에 event 및 validate 함수로 다시 구현하기?)

Consensus모듈에 정의된 순수 가상 함수들은 아래와 같다.
* RequestConsensus(txs: list<Transaction*>) : input으로 주어진 txs에 대한 consensus를 시작하도록 한다.
* HandleArrivedConsensusMsg(msg : ConsensusMessage*) : P2P 네트워크로부터 새롭게 받은 ConsensusMessage가 있을때 호출된다.

## Event 인터페이스
특정 EventType에 대해 Publisher와 Subscriber를 존재하고, 이들이 상호작용하며 동작이 이루어진다. 
Publisher는 Event를 발생시키는 역할을 한다. 
Subscriber는 특정 EventType가 발생했을 때, 자신이 등록한 callback함수가 호출되도록
callback 함수를 등록하는 기능을 한다. 

현재 존재하는 EventType의 목록은 아래와 같다.
* miningCompleteEvent : mining이 완료되었음을 알리는 event
* recvSocketConnectionEvent : server socket으로 연결 요청이 들어왔음을 알리는 event
* recvSocketDataEvent : 특정 socket으로 data가 들어왔음을 알리는 event
* sendSocketReadyEvent : 특정 socket으로 data를 내보낼 수 있는 상태가 됐음을 알리는 event

위의 event들을 발생시키는 publisher는 현재 두개가 구현되어 있다.
* MiningEventEmulator : 주어진 평균 및 분산을 이용해 mining 시간을 emulation하여, miningCompleteEvent를 publish시키는 publisher
* SocketEventPublisher : socket들을 관리하며, 특정 socket에 위의 recvSocketConnectionEvent, recvSocketDataEvent, 혹은 sendSocketReadyEvent에 해당하는 event가 발생했을 때 이를 publish 시키는 publisher

Subscriber는 각 모듈이 필요한 경우에 생성하여 사용하게 되어있다.
현재 Network 모듈의 경우, recvSocketConnectionEvent, recvSocketDataEvent, sendSocketReadyEvent에 대한 Subscriber를 생성하도록 인터페이스에 구현되어 있다.
또한, Consensus 모듈의 경우, POW를 구현할 때에, miningCompleteEvent를 처리하는 subscriber를 생성하도록 구현되어 있다.


## Network 모듈 상세 인터페이스 및 예제 모듈 (HandleNetwork_ProxyModel)
Network 모듈과 관련된 인터페이스들을 UML 클래스 다이어그램으로 도식화한 것은 아래와 같다.
[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/network-classdiagram.png]]

## Consensus 모듈 상세 인터페이스 및 예제 모듈 (HandleConsensus_POW)
Consensus 모듈과 관련된 인터페이스들을 UML 클래스 다이어그램으로 도식화한 것은 아래와 같다.
[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/consensus-classdiagram.png]]

