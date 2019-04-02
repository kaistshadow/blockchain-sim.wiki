Welcome to the blockchain-sim (BLEEP) wiki!

 BLEEP (BLockchain Emulation and Evaluation Platform) is blockchain development and testing platform with hierarchical layers consisting of modular & configurable components.
 BLEEP allows users to develop their own blockchains and evaluate various aspects of the implementation with a set of predefined blockchain configurations. 

When you are using a BLEEP, you only need to focus on the interesting components of the blockchain instead of developing a blockchain from the scratch. (For example, you can develop your Consensus algorithm without considering the remaining parts such as Gossip protocol, etc.) User can seamlessly leverage other parts of the blockchain offered by BLEEP. In this way, BLEEP offers a standardized way of developing blockchain components and comparing them with different implementations.

Moreover, you can easily contribute to BLEEP by implementing new modular components of the blockchain (e.g. new gossip module, new consensus module, etc). 이를 위해 BLEEP은 개발자들이 자신만의 모듈을 개발할 수 있도록 모듈 인터페이스를 제공한다. 이렇게 모듈 인터페이스를 따라서 개발된 모듈들은 누구나 BLEEP 의 개발 모듈로서 쉽게 사용할 수 있는 형태로 아키텍쳐가 구성되어 있다. 이를 통해 개발자들이 자신이 직접 개발한 모듈을 다른 사람들과 서로 공유할 수 있게 된다. (아직은 이러한 모듈 인터페이스에 대한 design 만 구상되었고, 이를 위한 실제 아키텍쳐 구현은 더 해야하는 상황. 따라서, 현재 BLEEP user들은 MainEventModule 이라는 단 하나의 네트워크 모듈만 사용할 수 있으며, 만일 새로운 모듈을 개발하고 싶을 경우, MainEventModule을 수정하여 개발해야 합니다.)

This wiki introduces how we organize the BLEEP for such standardized development & testing of the various blockchain components. 

이 위키는 우선, 사용자가 BLEEP 을 이용해 어떻게 어플리케이션을 개발하고 테스트하는지에 대해 간단한 [예제]를 들어 설명할 것이다.(https://github.com/kaistshadow/blockchain-sim/wiki/1.-Tutorial-:-Developing-a-simple-network-application-using-BLEEP)
또한, BLEEP 이 제공하는 핵심 모듈들에 대한 API 문서 역시 제공한다. (https://github.com/kaistshadow/blockchain-sim/wiki/2.-libBLEEP-API)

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
