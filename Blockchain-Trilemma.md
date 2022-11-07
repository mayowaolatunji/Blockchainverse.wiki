# Blockchain Trilemma

## Introduction
Blockchain technology has been a worthy disruptor of the last decade's financial and internet economies. The main focus of this technology is to return ruling power to users by decentralizing access and control over their assets.
In the traditional financial system, for example, a centralized authority such as the government & companies have a means of interfering with or impacting how users participate or control their assets. On the contrary, blockchain technology provides open access and control to users.

A good attestation to this fact is the current control cryptocurrency users have over their coins; they could send any amount of crypto to any part of the world without any central issuer, restriction, or censorship. But over the years, the industry has worked hard to create an equilibrium between scalability, security & Decentralization.
The advent of Bitcoin provided digital currency enthusiasts with a secure distributed consensus and a means of exchange, but as the currency began to witness more adoption, the problem of scalability surfaced and needed urgent attention. The network could only process about 7TPS when traditional competitors, like Visa, could render 24000TPS.

As a rescue alternative to bitcoin, Ethereum came into play with the intent to offer a protocol for building decentralized applications. It was the first blockchain with a built-in programming language that allows anyone to write smart contracts and Dapps for countless use cases.
However, Ethereum suffered the same fate as Bitcoin due to the flux of Applications and transaction demands on the network. The scalability issue was still a concern because it could only deliver at 20tps.
Ever since, the industry has seen a flux of solutions and protocols trying to prefer the balance of **Decentralization, Scalability & Security**. The blockchain Trilemma ideats that these core balances cannot be easily achieved simultaneously.

The term “scalability trilemma” was coined by Ethereum founder Vitalik Buterin. It is a trade-off that blockchain projects must make when deciding on how to optimize their architecture by balancing between three of the following properties — decentralization, security, and scalability. E.g., Bitcoin wants to optimize security and decentralization, which is why they end up compromising on scalability.

This document will explore the various means by which the blockchain trilemma has been tackled over the years.

## The different approaches to Blockchain Trilemma


### layer 1 solutions

***
Layer-1 solutions alter the rules of the base blockchain directly to increase transaction throughputs and data capacity.

**Consensus layer improvement**

Over the years, one of the approaches we have seen is the rise of different consensus mechanisms to tackle the problem associated with blockchain trilemma. A popular solution recently upgraded into the Ethereum mainnet is the **Proof-of-Stake (POS) mechanism**. In contrast to proof-of-work, the Proof-of stake mechanism validates transacting and creates new blocks through validators who have staked ETH in the contract address. Proof-of-stake was designed to reduce network congestion and environmental concerns associated with PoW protocol.


**Sharding or Shard Chain**

Sharding is the process of partitioning a database horizontally to allow the spread of the computational load. The goal of this process is to slit workload in shards in order to make scalability.
Horizontal partitioning implies that the database table is held separately rather than in columns. Each partition forms part of a shard, which may, in turn, be located on a separate database server or physical location. Each shard provides proof to the main blockchain and interacts with others to share addresses, balances, and general states through cross-shard protocols.
Following the just-updated merge on Ethereum, sharding is the frontline upgraded to be implemented to resolve the problem of latency and scalability on the network. Ethereum plans to roll out 64 new shard chains.


### layer 2

***
Layer 2 solutions are secondary frameworks built on top of an existing blockchain. Like other scaling solutions, the layer 2 framework improves network scalability but does not tamper with the underlying framework for security & decentralization on the layer 1 base. The layer-2 protocol operates as a third-party integration in conjunction with a Layer-1 blockchain.
A good example is the Lightning Network, a "layer 2" payment protocol on top of [Bitcoin](https://en.wikipedia.org/wiki/Lightning_Network).

**layer 2 Rollups**

Rollups perform transaction operations off layer 1(Ethereum) by collecting and presenting the rolled-up data to layer 1 as a single transaction.
-Rollups execute transactions by using the transaction data on layer 1 (reduces gas fees)
-Data, proof of transactions & security reside on layer 1.
there are 2 basic types of rollup; 1. [zero-knowledge rollups](https://coinmarketcap.com/alexandria/glossary/zero-knowledge-rollup) 2. [ optimistic rollups](https://coinmarketcap.com/alexandria/article/optimistic-rollups-for-the-rest-of-us).

**State channels**
A state channel or state payment is a bi-directional interaction type between a blockchain and [off-chain](https://www.gemini.com/cryptopedia/glossary#off-chain) transactional channels in order to improve overall transaction speed & capacity. The term “state channels” encompasses all types of blockchain state modification that operate within a security paradigm compared with the payment channel.
With the State channel, users transact with each other directly off-chain to minimize the use of ‘on-chain’ operations
When a batch of transactions is completed on the state channel, the finality and inherent transactions are recorded on the main chain. 

![Sidechain](https://github.com/mayowaolatunji/Blockchainverse/blob/main/District0x_StateChannels-768x433.jpg)

**Sidechain**

A sidechain is a separate blockchain (secondary) network that is connected to a parent blockchain or mainnet through a two-way bridge or peg.
The connected sidechain operates with its unique consensus mechanism in order to Decentralization, security & throughput.

The two-way bridge that connects the two blockchains is the mechanism for transferring coins; it allows the transfer of digital assets such as Ether to be transferred to and from the mainnet chain & the sidechain. according to the first Sidechain paper published by Adam Back, the transfer is arbitrary. what actually takes place is the locking and unlocking of an equivalent amount on the mainnet and sidechain, respectively. 
a good example is [liquid network](https://liquid.net/), a scaling solution for bitcoin network.

**Nested chain**
A nested blockchain is a layer 2 blockchain solution built atop the main blockchain. the main chain assigns parameters for a broader network, while transaction execution is undertaken on an interconnected web of auxiliary chains. The distribution of tasks under this model reduces the processing workload on the mainchain to improve scalability. 



### layer 3