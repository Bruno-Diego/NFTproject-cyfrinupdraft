# Cyfrin Updraft NFT Project

This repository contains example NFT smart contracts and scripts developed as part of the **Cyfrin Updraft Solidity Developer Course**. The project is intended **for learning purposes only**.

## Overview

- Implements two NFT contracts:
  - [`BasicNft`](src/BasicNft.sol): A simple ERC721 NFT contract.
  - [`MoodNft`](src/MoodNft.sol): An ERC721 NFT that can flip between "happy" and "sad" states.
- Includes deployment and interaction scripts for Foundry.
- Contains unit and integration tests using Forge Standard Library.

## Structure

- `src/` — Smart contract sources
- `script/` — Deployment and interaction scripts
- `test/` — Unit and integration tests
- `images/` — Example NFT images and SVGs
- `lib/` — External dependencies (OpenZeppelin, Forge Std, etc.)

## Getting Started

1. **Install dependencies:**
   ```sh
   forge install
   ```

2. **Build contracts:**
   ```sh
   forge build
   ```

3. **Run tests:**
   ```sh
   forge test
   ```

4. **Deploy contracts:**
   ```sh
   forge script script/DeployBasicNft.s.sol:DeployBasicNft --broadcast
   forge script script/DeployMoodNft.s.sol:DeployMoodNft --broadcast
   ```

## Disclaimer

This project is **for educational purposes only** and is not intended for production use. It is part of the [Cyfrin Updraft Solidity Developer Course](https://updraft.cyfrin.io/).

---

0xbds © 2025.