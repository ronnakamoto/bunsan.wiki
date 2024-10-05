# Usage

This page covers how to use Bunsan, including starting the server, using the command-line interface (CLI), and making RPC requests.

## Starting the Server

To start the Bunsan RPC Loadbalancer:

```bash
bunsan start
```

This command will start Bunsan using the default configuration file (`config.toml`) in the current directory.

If you want to use a custom configuration file, you can specify its path:

```bash
bunsan start --config /path/to/your/config.toml
```

## Command-Line Interface (CLI)

Bunsan provides several CLI commands for management and monitoring. Here's an overview of available commands:

### 1. Start

Starts the Bunsan RPC Loadbalancer server.

```bash
bunsan start [--config <path>]
```

Options:
- `--config <path>`: Specify a custom configuration file path.

### 2. Health

Checks the health of all configured nodes.

```bash
bunsan health
```

This command will display the status of each node for every configured chain.

### 3. Config

Displays the current configuration.

```bash
bunsan config [--json]
```

Options:
- `--json`: Output the configuration in JSON format.

### 4. Validate

Validates the configuration file.

```bash
bunsan validate [--config <path>]
```

Options:
- `--config <path>`: Specify a custom configuration file path to validate.

### 5. Nodes

Lists all connected nodes and their status.

```bash
bunsan nodes
```

This command provides an overview of all nodes, including their URLs, health status, and current connection count.

### 6. Benchmark

Runs performance benchmarks.

```bash
bunsan benchmark [--duration <seconds>] [--requests-per-second <count>]
```

Options:
- `--duration <seconds>`: Specify the duration of the benchmark (default: 60 seconds).
- `--requests-per-second <count>`: Specify the number of requests per second (default: 100).

### Getting Help

For more information on each command, use the `--help` option:

```bash
bunsan --help
bunsan <command> --help
```

## Making RPC Requests

Bunsan supports multiple methods for specifying the target chain in your RPC requests. Here are the different ways to make requests, along with sample curl commands:

### 1. Chain-specific Endpoints

Use dedicated endpoints for each chain:

```bash
# Ethereum
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/eth

# Optimism
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/op

# Arbitrum
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/arb

# BNB Smart Chain
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/bnb
```

### 2. General Endpoint with Chain Parameter

Specify the chain in the URL path:

```bash
# Ethereum
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/ethereum

# Optimism
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/optimism

# Arbitrum
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/arbitrum

# BNB Smart Chain
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/bnbsmartchain
```

### 3. Custom Header

Use the `X-Chain-ID` header to specify the chain:

```bash
# Ethereum
curl -X POST -H "Content-Type: application/json" -H "X-Chain-ID: ethereum" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080

# Optimism
curl -X POST -H "Content-Type: application/json" -H "X-Chain-ID: optimism" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080

# Arbitrum
curl -X POST -H "Content-Type: application/json" -H "X-Chain-ID: arbitrum" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080

# BNB Smart Chain
curl -X POST -H "Content-Type: application/json" -H "X-Chain-ID: bnbsmartchain" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080
```

### 4. Default Chain

If no chain is specified, Bunsan defaults to Ethereum:

```bash
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080
```

### Additional Chain Examples

Here are examples for some other supported chains:

```bash
# Sepolia Testnet
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/sepolia

# OP Sepolia Testnet
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/op-sepolia

# Base
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/base

# Polygon Mainnet
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/polygon

# Scroll
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/scroll

# Taiko Mainnet
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/taiko

# Neon EVM Mainnet
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:8080/neon
```

## Request Format

Bunsan accepts standard JSON-RPC 2.0 requests. The general format is:

```json
{
  "jsonrpc": "2.0",
  "method": "<RPC_METHOD>",
  "params": [<PARAMETERS>],
  "id": <REQUEST_ID>
}
```

Replace `<RPC_METHOD>` with the desired method (e.g., `eth_blockNumber`, `eth_getBalance`), `<PARAMETERS>` with any required parameters for the method, and `<REQUEST_ID>` with a unique identifier for the request.

## Response Format

Bunsan will return responses in the standard JSON-RPC 2.0 format:

```json
{
  "jsonrpc": "2.0",
  "id": <REQUEST_ID>,
  "result": <RESULT_DATA>
}
```

Or in case of an error:

```json
{
  "jsonrpc": "2.0",
  "id": <REQUEST_ID>,
  "error": {
    "code": <ERROR_CODE>,
    "message": "<ERROR_MESSAGE>"
  }
}
```

## Monitoring

You can monitor the health and status of your Bunsan instance using the `/health` endpoint:

```bash
curl http://localhost:8080/health
```

This will return a JSON object with information about the status of all chains and nodes.

## Best Practices

1. **Use Appropriate Endpoints**: Use chain-specific endpoints when possible for the best routing performance.

2. **Handle Errors**: Always check for and handle error responses in your applications.

3. **Implement Retries**: For critical operations, implement a retry mechanism with exponential backoff in case of temporary failures.

4. **Monitor Performance**: Regularly check the health endpoint and use the `bunsan nodes` command to monitor the performance and status of your Bunsan instance.

5. **Benchmark Your Setup**: Use the `bunsan benchmark` command to test the performance of your configuration and adjust as necessary.

6. **Keep Updated**: Regularly update Bunsan to the latest version to benefit from performance improvements and bug fixes.

By following these usage guidelines and best practices, you can effectively leverage Bunsan to manage and optimize your blockchain RPC requests across multiple chains and nodes.