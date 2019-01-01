Welcome to the blockchain-sim (BLEEP) wiki!

 BLEEP (BLockchain Emulation and Evaluation Platform) is blockchain development and testing platform with hierarchical layers consisting of modular & configurable components.
 BLEEP allows users to develop their own blockchains and evaluate various aspects of the implementation with a set of predefined blockchain configurations. 

When you are using a BLEEP, you only need to focus on the interesting components of the blockchain instead of developing a blockchain from the scratch. (For example, you can develop your Consensus algorithm without considering the remaining parts such as Gossip protocol, etc.) User can seamlessly leverage other parts of the blockchain offered by BLEEP. In this way, BLEEP offers a standardized way of developing blockchain components and comparing them with different implementations.

This wiki introduces how we organize the BLEEP for such standardized development & testing of the various blockchain components. 
This wiki includes the descriptions of [BLEEP architecture](https://github.com/kaistshadow/blockchain-sim/wiki/1.-BLEEP-Architecture), [the list of the developed blockchain components in BLEEP](https://github.com/kaistshadow/blockchain-sim/wiki/2.-Blockchain-Components), [how to develop your own blockchain components using BLEEP](https://github.com/kaistshadow/blockchain-sim/wiki/2.-Develop-Blockchain), [how to evaluate the blockchain with BLEEP](https://github.com/kaistshadow/blockchain-sim/wiki/3.-Evaluate-Blockchain), etc.


# AS-IS (현재 프로젝트 구현 사항)
- Simple blockchain implementation & source code (PoW-based, c++)
- Modular component implementations & source code (p2p network module, consensus module, transaction pool, ledger management, etc)
- Instant blockchain test for 1000-node scale on a single host machine
- Visualization of blockchain test (web front-end, javascript)
- Configurable options for blockchain experiments (# of nodes, simulation time, # of injected transactions, Average mining time, std-dev of mining time)
- Easy-to-configure interface (web front-end)


# TO-BE (향후 프로젝트 구현 예정 사항)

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
