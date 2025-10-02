# Turbin3 Solana Rust Prerequisites

## Overview

This is the Rust implementation requirement for the Turbin3 Q4 Builder Program. It demonstrates Solana blockchain development skills using Rust and serves as a prerequisite assessment for the main cohort.

## What This Project Does

A complete Rust library (`airdrop2`) that performs essential Solana operations:

- Creates and manages Solana keypairs
- Requests SOL airdrops from devnet
- Executes SOL transfers between wallets
- Interacts with smart contracts on-chain
- Mints completion NFTs as proof of prerequisite completion

## Prerequisites

- Rust installed via `rustup`
- Cargo package manager
- Completed TypeScript prerequisites (creates required on-chain accounts)
- Fresh project directory

## Project Structure

```
airdrop2/
├── Cargo.toml          # Dependencies and project config
├── src/lib.rs          # Main implementation with test functions
├── dev-wallet.json     # Temporary wallet for operations
└── turbin3-wallet.json # Your actual Turbin3 wallet
```

## Setup Process

1. **Create Project**: `cargo new --lib airdrop2`

2. **Add Dependencies**: 
   - `solana-sdk@3.0.0` (core functionality)
   - `solana-client@3.0.3` (RPC connections)
   - `bs58@0.5.1` (Base58 encoding)
   - `solana-program@3.0.0` (program interactions)
   - `solana-system-interface@2.0.0` (system operations)

## Core Functions

- **`keygen()`**: Generates new Solana keypairs and displays private keys
- **`claim_airdrop()`**: Requests 2 SOL from devnet faucet
- **`transfer_sol()`**: Sends SOL and empties wallet with fee calculations
- **`submit_completion()`**: Mints completion NFT via smart contract interaction

## Key Learning Concepts

- **PDA (Program Derived Address)**: Deterministic address generation
- **Raw instruction construction**: Manual blockchain transaction building
- **Cross-language integration**: Reusing TypeScript-created accounts
- **Error handling**: Debugging constraint violations and account issues

## Debugging Challenges

The tutorial includes intentional bugs to test problem-solving skills:

- Invalid placeholder addresses
- Wrong wallet file paths
- Authority PDA constraint violations
- Account mutability requirements

## Completion

Successfully minting the completion NFT proves mastery of:
- Solana's account-based architecture

- Rust blockchain development
- Transaction construction and signing
- Smart contract interactions
- Production debugging skills

## Run Commands

```bash
cargo test keygen -- --show-output
cargo test claim_airdrop -- --show-output  
cargo test transfer_sol -- --show-output
cargo test submit_completion -- --show-output
```
