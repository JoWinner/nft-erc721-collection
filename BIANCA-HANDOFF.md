# Bianca Alliance Polygon collection handoff

This repository preserves the 2022 Bianca Alliance ERC-721 collection and its wallet-connected minting frontend. It is based on HashLips Lab's NFT ERC721 Collection toolkit. The original toolkit's [README](README.md) and [MIT license](LICENSE) remain relevant for build details and attribution.

## History and scope

The Bianca-specific dapp and theme work first appears in the September 2022 project commits. Commit [e94331b](https://github.com/JoWinner/nft-erc721-collection/commit/e94331b) is labelled “Mainnet Deploy.” The committed settings configure Polygon mainnet, the BiancaAlliance contract, an OpenSea collection identifier, an IPFS placeholder metadata URI and separate allowlist, presale and public sale settings. The configured public address and sale parameters are in [CollectionConfig.ts](smart-contract/config/CollectionConfig.ts). These settings describe the repository state. Verify live contract state and metadata independently if a future task needs them.

The public [mint site](https://mint-bianca.netlify.app/) was linked from the [original landing site](https://github.com/JoWinner/nft-landing-page/blob/main/BIANCA-HANDOFF.md) and answered HTTP 200 on 26 November 2026. The minting experience, wallet integration, marketplace listing, metadata persistence and current chain state were outside that HTTP check. The 2026 [apparel storefront](https://www.biancaalliance.com/) moved commerce to a separate payment and fulfillment stack. Later community token work on Solana has a separate history. The private [storefront handoff](https://github.com/JoWinner/bianca-alliance/blob/main/BIANCA-HANDOFF.md) connects these projects for an authorized maintainer.

## Map of the source

| Path | Purpose |
| --- | --- |
| [smart-contract/contracts/BiancaAlliance.sol](smart-contract/contracts/BiancaAlliance.sol) | Bianca's ERC-721A implementation |
| [smart-contract/config/CollectionConfig.ts](smart-contract/config/CollectionConfig.ts) | Collection name, network, public address, marketplace, metadata and mint configuration |
| [smart-contract/lib/Networks.ts](smart-contract/lib/Networks.ts) | Local and historical chain definitions |
| [smart-contract/hardhat.config.ts](smart-contract/hardhat.config.ts) and [smart-contract/scripts/](smart-contract/scripts/) | Hardhat build and state-changing administration scripts |
| [minting-dapp/src/](minting-dapp/src/) and [minting-dapp/webpack.config.js](minting-dapp/webpack.config.js) | React and ethers wallet client, built with Symfony Webpack Encore |
| [.github/workflows/](.github/workflows/) | Existing contract-test and dapp-build workflows |

## Resume in a local environment

1. Read the toolkit README and match the legacy Yarn, Node, Hardhat and Solidity requirements to an isolated environment. The root build-dapp script installs and compiles smart-contract before building minting-dapp. For clearer local diagnostics, run those steps in the two package folders using their committed lockfiles. From smart-contract, use yarn compile and yarn test. From minting-dapp, use yarn build, or yarn dev-server for local preview after the contract artifacts exist.
2. Reproduce wallet behavior against a local chain using test-only keys. The committed Polygon test-network entry is the historical chain ID 80001. Verify currently available test-network infrastructure and update a development configuration before relying on it.
3. For any live maintenance, independently check chain ID, address, bytecode, owner, sale phase, metadata reveal, IPFS pinning, third-party wallet compatibility and the archive site's link. Transfer access via the owner's wallet governance process. Keep seed phrases and private keys out of Git, chat and handoff files.
4. Require the owner to authorize any live transaction, sale configuration change, reveal or ownership transfer. This documentation pass made no chain transactions or dapp deployments.
