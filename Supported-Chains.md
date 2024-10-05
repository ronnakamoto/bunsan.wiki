# Supported Chains

Bunsan supports a wide range of EVM-compatible blockchain networks out of the box. This page provides details about all the supported chains, including their names, chain IDs, and other relevant information.

## List of Supported Chains

| Chain Name | Chain ID | Internal Identifier | Description |
|------------|----------|---------------------|-------------|
| Ethereum Mainnet | 1 | `Ethereum` | The primary Ethereum blockchain network |
| Optimism | 10 | `Optimism` | Layer 2 scaling solution for Ethereum |
| Arbitrum One | 42161 | `Arbitrum` | Layer 2 scaling solution for Ethereum |
| BNB Smart Chain | 56 | `BNBSmartChain` | BNB Chain's EVM-compatible smart contract blockchain |
| BNB Smart Chain Testnet | 97 | `BNBSmartChainTestnet` | Testnet for BNB Smart Chain |
| Sepolia Testnet | 11155111 | `SepoliaTestnet` | Ethereum testnet (replacement for Rinkeby, Ropsten, and Kovan) |
| OP Sepolia Testnet | 11155420 | `OPSepoliaTestnet` | Optimism testnet on Sepolia |
| Arbitrum Sepolia Testnet | 421614 | `ArbitrumSepoliaTestnet` | Arbitrum testnet on Sepolia |
| Base Sepolia Testnet | 84532 | `BaseSepoliaTestnet` | Base testnet on Sepolia |
| Base | 8453 | `Base` | Layer 2 scaling solution built on Ethereum |
| Polygon Mainnet | 137 | `PolygonMainnet` | Polygon's main network (formerly Matic) |
| Polygon zkEVM | 1101 | `PolygonZkEVM` | Polygon's ZK rollup solution |
| Polygon Amoy | 80002 | `PolygonAmoy` | Polygon testnet for zkEVM |
| Polygon zkEVM Testnet | 1442 | `PolygonZkEVMTestnet` | Testnet for Polygon zkEVM |
| Scroll | 534352 | `Scroll` | Layer 2 scaling solution using zkEVM technology |
| Scroll Sepolia Testnet | 534351 | `ScrollSepoliaTestnet` | Scroll testnet on Sepolia |
| Taiko Mainnet | 167000 | `TaikoMainnet` | Decentralized, Ethereum-equivalent ZK-Rollup |
| Neon EVM Mainnet | 245022934 | `NeonEVMMainnet` | EVM-compatible layer on Solana |
| Neon EVM Devnet | 245022926 | `NeonEVMDevnet` | Devnet for Neon EVM |

## Using Supported Chains in Configuration

When configuring Bunsan, use the Internal Identifier in the `chain` field of your `config.toml` file. For example:

```toml
[[chains]]
name = "Ethereum"
chain_id = 1
chain = "Ethereum"
load_balancing_strategy = "LeastConnections"
nodes = [
    "https://1rpc.io/eth",
    "https://eth.drpc.org",
    "https://eth.llamarpc.com",
    "https://ethereum.blockpi.network/v1/rpc/public",
]
```

## Making Requests to Supported Chains

You can make requests to these chains using their respective endpoints or identifiers. Here are some examples:

1. Using chain-specific endpoints:
   ```
   POST http://localhost:8080/eth     # Ethereum
   POST http://localhost:8080/op      # Optimism
   POST http://localhost:8080/arb     # Arbitrum
   POST http://localhost:8080/bnb     # BNB Smart Chain
   ```

2. Using the general endpoint with chain parameter:
   ```
   POST http://localhost:8080/ethereum
   POST http://localhost:8080/optimism
   POST http://localhost:8080/arbitrum
   POST http://localhost:8080/bnbsmartchain
   ```

3. Using the custom header:
   ```
   POST http://localhost:8080
   X-Chain-ID: ethereum
   ```

For a full list of endpoint variations and example curl commands, please refer to the [Usage](Usage) page.

## Best Practices

1. **Stay Updated**: Chain IDs and configurations may change over time. Always use the most recent version of Bunsan to ensure you have the latest chain support.

2. **Use Correct Identifiers**: When configuring chains or making requests, always use the correct Internal Identifier or chain-specific endpoint to ensure proper routing.

3. **Multiple Nodes**: For each chain you're using, configure multiple nodes to ensure high availability and better load distribution.

4. **Monitor Chain Health**: Regularly check the health of your configured chains using the `bunsan health` command or the `/health` endpoint.

5. **Test Thoroughly**: When adding support for new chains or updating existing ones, thoroughly test all functionality to ensure compatibility and performance.

By leveraging Bunsan's multi-chain support, you can efficiently manage RPC requests across various EVM-compatible networks, streamlining your blockchain infrastructure management.