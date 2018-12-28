BLEEP architecture is composed of three layers, 1) Evaluation Layer, 2) Blockchain Implementation Layer, 3) Emulation Layer. Three different layers cooperatively interact each other to offer the blockchain emulation and evaluation. 

Evaluation layer offers graphical interface to users. Through the interface, users can change the configuration of the experiments or blockchain itself (e.g., number of blocks generated per second). Blockchain Implementation Layer contains the actual components of the blockchain such as consensus algorithm. Lastly, Emulation Layer offers decentralized emulation for the implemented blockchain binary. Thanks to the Shadow simulator, BLEEP can simulate large-scale network (~1000 nodes). As a result, on single machine, user can easily test their blockchain as if it runs on real decentralized network environment.

[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/architecture.png]]

## Emulation Layer

For the efficient and precise emulation & simulation of the blockchain and underlying P2P network, we leverage open-source network simulator called [Shadow](https://shadow.github.io). Please visit [their wiki site for more information about Shadow](https://github.com/shadow/shadow/wiki).

## Blockchain Implementation Layer
Blockchain Implementation layer is composed of multiple modules. 
As shown in following figure, modules are categorized in hierarchical layers that exist for different purposes.

[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/modules.png]]

The most fundamental and basic modules in BLEEP are Data Classes that implement various primitives of the blockchain such as Transaction, Block, etc. 
(이렇게 제공되는 기본 데이터 모듈 위에, 이들을 관리하는 매니지먼트 모듈들이 존재하여, 블록체인에 효율적인 형태로 데이터들을 관리하고 사용할 수 있는 인터페이스를 제공 하게 됨.)

(그리고, 실제 블록체인의 동작을 책임지는 알고리즘들은 크게 세가지 부류가 있는데(Consensus, P2P protocol, Transaction), 이를 구현하기 위한 모듈들이 각각 존재함. 각 모듈들은 서로 상호작용하기 위한 인터페이스를 가지고 있다. BLEEP은 정형화된 구현 및 평가를 위해, 모듈들이 서로 상호작용하며 동작하기 위해 필수적으로 필요한 인터페이스를 고정시켜 정의하고 있다. 이러한 인터페이스에 대한 자세한 정의은 [컴포넌트 문서](https://github.com/kaistshadow/blockchain-sim/wiki/2.-Blockchain-Components)에 나와있다. 따라서 개발자들은, 인터페이스를 그대로 사용한다면, 세부적인 로직들은 원하는대로 구현할 수 있게 되어 있다. )


There exist additional modules supporting the convenient development of the blockchain. Such additional modules support 
cryptographic algorithm (SHA-256), asynchronous event handling, configuration settings by command line argument passing, etc. We wrote detailed description of such modules in the [next page](https://github.com/kaistshadow/blockchain-sim/wiki/2.-Blockchain-Components).




## Evaluation Layer

### Web-based GUI & visualization
### Blockchain configurations
### Live data collection & analysis
[[https://github.com/kaistshadow/blockchain-sim/blob/master/doc/images/web-interface.png]]





