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