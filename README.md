# Real Estate Auctions dApp

A Web3 application for real estate auctions in a smart city, built as my **Master's thesis** project. The frontend is built with **Angular 18** and works with **Solidity** smart contracts on an Ethereum-compatible network.

## Features

- Role selection: users choose how they take part in the platform
- Auctioneer dashboard for adding real estate listings (add-listing modal)
- Home page with real estate cards, a details modal and an image slider
- Bidding section for placing bids on active auctions

## Smart contracts

- `RealEstateAuctionFactory.sol` – creates a new auction contract for each listing
- `RealEstateAuction.sol` – auction logic for a single property
- `UserRole.sol` – user roles

## Tech stack

Angular 18 · TypeScript · Solidity · Web3

## Run locally

```bash
npm install
ng serve
```

Open http://localhost:4200/.
