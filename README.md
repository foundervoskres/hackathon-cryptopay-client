# CryptoPay Marketplace

**A hosting platform for online stores that take crypto.** One shared storefront, one user account with a BTC/ETH balance, and buyer–seller dispute resolution built in.

Built at the [8th All-Ukrainian Blockchain Hackathon](https://blockchainua-hackathon.com/eighth-en/), Kyiv, December 5–6, 2020.

## What it does

- **Accounts** with a crypto balance: a deposit address is generated per currency (BTC, ETH), and payments are picked up automatically
- **Stores**: any user with a funded account can open a store, add categories, products and operators, and see sales and reviews
- **Shopping**: a shared catalog with search by name and category, checkout from the balance, purchase history
- **Disputes**: arbitration on a purchase, with reviews after it closes
- **Security**: optional PGP key; password recovery works through a PGP-encrypted challenge

## Stack

Next.js · React · Redux · Material-UI · styled-components · i18next

This repository is the web client.

## Run

```sh
npm install
npm run dev
```
