# Message DApp

A React front end for storing and viewing messages through an Ethereum smart contract. It uses ethers.js and MetaMask to connect a wallet and call the contract.

## Requirements

Node.js and npm, MetaMask, and a compatible deployed contract on the selected network.

## Run locally

Install dependencies with `npm install`, then run `npm start` from the project root.

In `src/App.js`, set `contractAddress` to the deployed contract and ensure the ABI matches. Connect MetaMask to the same network, then connect the wallet in the app.

## How it works

Sending a message calls `storeMessage` and waits for the transaction. The app retrieves messages for the connected address with `getMessages`. Transactions may require gas. On-chain data is publicly observable; access checks do not make stored messages secret.

## Structure

`src/` contains the React interface; `public/` contains static assets. The package files define the front-end dependencies and scripts. A deployed contract is required.

`contracts/AuthMessageContract.sol` contains the Solidity contract implementing `storeMessage` and `getMessages`.
