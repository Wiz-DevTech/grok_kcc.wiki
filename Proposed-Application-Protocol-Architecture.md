+-----------------------------------------------------------------------+
|                        Application Layer (Managed by Deployer)        |
+-----------------------------------------------------------------------+
|  +----------------+  +----------------+  +----------------+          |
|  |    dApp A      |  |    dApp B      |  |    dApp C      |  ...     |
|  | - React/Vue UI |  | - React/Vue UI |  | - React/Vue UI |          |
|  | - Static Host  |  | - Static Host  |  | - Static Host  |          |
|  +----------------+  +----------------+  +----------------+          |
+-----------------------------------------------------------------------+
|                  Unified App Creation Framework                       |
+-----------------------------+-----------------------------------------+
|   Client-Side Layer         |         Protocol & Data Layer           |
+-----------------------------+-----------------------------------------+
|  [User's Wallet] <--------> | [Auth & Session Mgmt]                   |
|                             |                                         |
|  [JS SDK (Ethers/VIEM)] --> | [Smart Contract Wallet]                 |
|                             |   - Account Abstraction (ERC-4337)      |
|  [Static Hosting] <-------> | [Data Indexing & Caching]               |
|   - IPFS (Primary)          |   - The Graph Subgraph (Decentralized)  |
|   - Fleek/4EVERLAND (Gateway|   - Subgraph ID managed by deployer     |
|                             |                                         |
+-----------------------------+-----------------------------------------+
|                         Base Infrastructure Layer                     |
+-----------------------------------------------------------------------+
|  [Smart Contract Logic]     | [Decentralized Storage]                 |
|   - Upgradeable Proxies     |   - IPFS/Filecoin (for large assets)    |
|   - Deployer-owned keys     |   - Arweave (permanent data)            |
|                             |                                         |
|  [Blockchain Node Access]   | [Oracles (If Needed)]                   |
|   - Run a Node (Ideal)      |   - Chainlink (Data Feeds)              |
|   - Pocket Network/Ankr     |   - Pyth (Financial Data)               |
|     (Decentralized RPC)     |                                         |
+-----------------------------+-----------------------------------------+
|                        Base Blockchain Layer                          |
+-----------------------------------------------------------------------+
|            | Ethereum L2 (e.g., Arbitrum, Base) |                     |
|            | OR                                |                     |
|            | EVM-Compatible L1 (e.g., Polygon)  |                     |
+-----------------------------------------------------------------------+