Welcome to the blockchain-sim (BLEEP) wiki!

 BLEEP (BLockchain Emulation and Evaluation Platform) is blockchain development and testing platform with hierarchical layers consisting of modular & configurable components.
 BLEEP allows users to develop their own blockchains and evaluate various aspects of the implementation with a set of predefined blockchain configurations (현재 '테스트를 위한 predefined blockchain configuration', 즉, 블록체인 벤치마크는 현재 디자인만 구상한 상황이며, 아직 구현되어 있지는 않은 상황이다). 

When you are using a BLEEP, you only need to focus on the interesting components of the blockchain instead of developing a blockchain from the scratch. (For example, you can develop your Consensus algorithm without considering the remaining parts such as Gossip protocol, etc.) User can seamlessly leverage other parts of the blockchain offered by BLEEP. In this way, BLEEP offers a standardized way of developing blockchain components and comparing them with different implementations.

현재 BLEEP 은 블록체인의 구현을 위해 아래와 같은 핵심 모듈들을 제공하고 있다. 
* Transaction 을 추상화 시킨 Transaction 모듈과, Transaction 을 하나의 pool 로 관리하기 위한 TxPool 모듈
* Block 을 추상화 시킨 Block 모듈과 이를 Blockchain 형태로 관리하기 위한 LedgerManager 모듈
* 네트워크를 구성하는 peer 들의 identification 을 위한 PeerId 모듈 
* 네트워크를 구성하는 peer 간의 통신을 다루기 위한 MainEventManager 모듈
* 네트워크를 통해 전송하는 메시지를 추상화 시킨 Message 모듈

위의 모듈들을 이용해, BLEEP user 는 자신만의 블록체인 어플리케이션을 쉽게 개발할 수 있으며, BLEEP 이 제공하는 테스트 프레임워크에서 쉽게 구현물을 동작시키고 결과를 시각화하여 확인할 수 있다.

Moreover, you can easily contribute to BLEEP by implementing new modular components of the blockchain (e.g. new gossip module, new consensus module, etc). 이를 위해 BLEEP은 개발자들이 자신만의 모듈을 개발할 수 있도록 모듈 인터페이스를 제공한다. 제공하는 모듈 인터페이스를 통해 개발된 모듈들은 다른 BLEEP user 들도 누구나 쉽게 개발 모듈로서 사용할 수 있게 된다. 이를 통해 개발자들이 자신이 직접 개발한 모듈을 다른 사람들과 서로 공유할 수 있게 된다. (아직은 이러한 모듈 인터페이스에 대한 design 만 구상되었고, 이를 위한 실제 아키텍쳐 구현은 더 해야하는 상황. 따라서, 현재 BLEEP user들은 우리가 제공하는 모듈들만 사용할 수 있다. 만일 새로운 모듈을 개발하고 싶을 경우, 별도 소스 directory 를 구성한 뒤, 우리가 제공하는 모듈들을 상속받아 개발하는 것을 권장한다. asynchronous API 를 구현하고 싶을 경우에는 제공하는 MainEventManager 모듈을 copy&paste 하여 수정하는 것을 권장한다. )

This wiki introduces how we organize the BLEEP for such standardized development & testing of the various blockchain components. 

이 위키는 우선, 사용자가 BLEEP 을 이용해 어떻게 어플리케이션을 개발하고 테스트하는지에 대해 간단한 [예제]를 들어 설명할 것이다. 이를 위해 우리가 현재 제공하는 MainEventModule 이라는 네트워크 모듈을 이용해 어떻게 쉽게 네트워크 기능을 구현하고 테스트해 볼 수 있는지에 대해 step-by-step 으로 설명할 것이다. (https://github.com/kaistshadow/blockchain-sim/wiki/1.-Tutorial-:-Developing-a-simple-network-application-using-BLEEP)
또한, BLEEP 이 제공하는 모듈들에 대한 API 문서 역시 제공한다. (https://github.com/kaistshadow/blockchain-sim/wiki/2.-libBLEEP-API)

또한 아래와 같이 old version BLEEP 에 대한 문서도 존재한다. (제대로 업데이트 안되어 있음)
This wiki also includes the descriptions of old version of [BLEEP architecture](https://github.com/kaistshadow/blockchain-sim/wiki/Appendix.-BLEEP-Architecture-(old)), [the list of the (old) developed blockchain components in BLEEP](https://github.com/kaistshadow/blockchain-sim/wiki/Appendix.-Blockchain-Components-(old)), [how to develop blockchain logic components using (old) BLEEP](https://github.com/kaistshadow/blockchain-sim/wiki/Appendix.-BLEEP-Components-for-logic-(old)), etc.


# AS-IS (현재 프로젝트 구현 사항 at 2019-01-01)
- Simple blockchain implementation & source code (PoW-based, c++)
- Modular component implementations & source code (p2p network module, consensus module, transaction pool, ledger management, etc)
- Instant blockchain test for 1000-node scale on a single host machine
- Visualization of blockchain test (web front-end, javascript)
- Configurable options for blockchain experiments (# of nodes, simulation time, # of injected transactions, Average mining time, std-dev of mining time)
- Easy-to-configure interface (web front-end)


# TO-BE (향후 프로젝트 구현 예정 사항 at 2019-01-01)

[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/timeline.png]]

### 1st Phase : BLEEP for education (flexibility, benchmarks)
* Simple blockchain benchmarks
* Modular components & skeleton code for building blockchain components
* Simple evaluation metrics for blockchain
* Course labs

### 2nd Phase : BLEEP for developer (More benchmarks, optimization, debugging, reality)
* Network event benchmarks
* File storage optimization
* Developer-friendly debugging facilities
* Comparison with amazon results
* Distributed shadow experiments

### 3rd Phase : BLEEP for state-of-the-art blockchain evaluation 
* Build interface for benchmarks
* Build interface for logging & result analysis
* Support for language-free binary
* Listing & Categorization for syscall/lib support
* Adoptation for Bitcoin, Ethereum, etc

### WBS
[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/WBS.png]]
