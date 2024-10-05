# Configuration

Bunsan uses a TOML (Tom's Obvious, Minimal Language) configuration file to define its behavior. This page covers all aspects of configuring Bunsan, including file format, options, and best practices.

## Configuration File Location

By default, Bunsan looks for a file named `config.toml` in the current working directory. You can specify a different configuration file using the `--config` command-line option:

```bash
bunsan start --config /path/to/your/config.toml
```

## Configuration File Format

The configuration file is written in TOML format. Here's an example of a complete configuration file:

```toml
# Server configuration
server_addr = "127.0.0.1:8080"
update_interval = 60

# Connection pool configuration
[connection_pool]
max_size = 100
min_idle = 10
max_lifetime = 3600       # in seconds
idle_timeout = 600        # in seconds
connection_timeout = 5000 # in milliseconds

# Chain configurations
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
    "https://eth.rpc.blxrbdn.com",
]

[[chains]]
name = "Optimism"
chain_id = 10
chain = "Optimism"
load_balancing_strategy = "RoundRobin"
nodes = [
    "https://1rpc.io/op",
    "https://optimism.blockpi.network/v1/rpc/public",
]

# Add more chain configurations as needed
```

## Configuration Options

### Global Options

| Option | Description | Default | Required |
|--------|-------------|---------|----------|
| `server_addr` | The address and port on which Bunsan will listen for incoming requests | `"127.0.0.1:8080"` | Yes |
| `update_interval` | The interval (in seconds) at which Bunsan will check the health of nodes | `60` | Yes |

### Connection Pool Configuration

The connection pool is configured under the `[connection_pool]` section:

| Option | Description | Default | Required |
|--------|-------------|---------|----------|
| `max_size` | Maximum number of connections in the pool | `100` | Yes |
| `min_idle` | Minimum number of idle connections to maintain | `10` | Yes |
| `max_lifetime` | Maximum lifetime of a connection in seconds | `3600` | Yes |
| `idle_timeout` | Maximum idle time for a connection in seconds | `600` | Yes |
| `connection_timeout` | Timeout for establishing new connections in milliseconds | `5000` | Yes |

### Chain Configuration

Each chain is configured under a `[[chains]]` section. You can have multiple chain configurations in a single file.

| Option | Description | Required |
|--------|-------------|----------|
| `name` | A human-readable name for the chain | Yes |
| `chain_id` | The unique identifier for the chain | Yes |
| `chain` | The internal identifier for the chain (must match one of the supported chains) | Yes |
| `load_balancing_strategy` | The strategy to use for load balancing | Yes |
| `nodes` | A list of RPC endpoint URLs for the chain | Yes |

#### Supported `chain` Values

The `chain` field must be one of the following values:

- `"Ethereum"`
- `"Optimism"`
- `"Arbitrum"`
- `"BNBSmartChain"`
- `"BNBSmartChainTestnet"`
- `"SepoliaTestnet"`
- `"OPSepoliaTestnet"`
- `"ArbitrumSepoliaTestnet"`
- `"BaseSepoliaTestnet"`
- `"Base"`
- `"PolygonMainnet"`
- `"PolygonZkEVM"`
- `"PolygonAmoy"`
- `"PolygonZkEVMTestnet"`
- `"Scroll"`
- `"ScrollSepoliaTestnet"`
- `"TaikoMainnet"`
- `"NeonEVMMainnet"`
- `"NeonEVMDevnet"`

#### Supported Load Balancing Strategies

The `load_balancing_strategy` field must be one of the following values:

- `"RoundRobin"`: Distributes requests evenly across all healthy nodes in a circular order.
- `"LeastConnections"`: Sends new requests to the node with the fewest active connections.
- `"Random"`: Randomly selects a healthy node for each request.

## Best Practices

1. **Use Multiple Nodes**: For each chain, configure multiple nodes to ensure high availability and better load distribution.

2. **Mix Public and Private Nodes**: If possible, use a combination of public RPC endpoints and your own private nodes to balance cost and reliability.

3. **Regular Updates**: Keep your configuration file up-to-date with the latest reliable RPC endpoints for each chain.

4. **Adjust Update Interval**: Set the `update_interval` based on your needs. A lower value provides more frequent health checks but increases overhead.

5. **Secure Your Configuration**: If you're using private nodes, ensure that your configuration file is stored securely and not exposed in public repositories.

6. **Use Different Strategies**: Experiment with different load balancing strategies for each chain to find the best performance for your use case.

7. **Monitor and Adjust**: Regularly monitor the performance of your Bunsan instance and adjust the configuration as needed.

8. **Optimize Connection Pool**: Adjust the connection pool settings based on your expected load and resource constraints. Start with conservative values and tune as needed.

## Connection Pool Optimization

The connection pool configuration can significantly impact the performance and resource usage of Bunsan. Here are some tips for optimizing the connection pool:

1. **Max Size**: Set this based on the expected concurrent requests and available system resources. A larger pool can handle more concurrent requests but consumes more memory.

2. **Min Idle**: Keep this value low enough to conserve resources during low-traffic periods, but high enough to handle sudden traffic spikes without delay.

3. **Max Lifetime**: Set this to a value that balances between connection reuse and periodic refreshing of connections. A lower value ensures fresher connections but may increase overhead.

4. **Idle Timeout**: Adjust this to close idle connections and free up resources during periods of low activity.

5. **Connection Timeout**: Set this to a value that allows for network latency but doesn't leave requests hanging for too long.

## Validating Your Configuration

You can validate your configuration file using the `validate` command:

```bash
bunsan validate --config /path/to/your/config.toml
```

This command will check your configuration file for any syntax errors or invalid options.

## Displaying Your Current Configuration

To view your current configuration, use the `config` command:

```bash
bunsan config
```

This will display the parsed configuration, which is useful for verifying that Bunsan is using the correct settings.

## Dynamic Configuration Updates

Bunsan supports hot-reloading of the configuration file. If you make changes to the configuration file while Bunsan is running, it will automatically detect these changes and update its settings without requiring a restart.

However, be cautious when making changes to a live system, and always validate your configuration before applying it to a production environment.

## Troubleshooting

If you encounter issues with your configuration:

1. Check the Bunsan logs for any error messages related to configuration loading.
2. Verify that all required fields are present and correctly formatted.
3. Ensure that the `chain` values and `load_balancing_strategy` values are correctly spelled and match the supported options.
4. Validate your configuration file using the `bunsan validate` command.
5. If using custom file paths, double-check that Bunsan has read permissions for the configuration file.
6. For connection pool issues, monitor your system's resource usage and adjust the pool settings accordingly.

Remember, a well-configured Bunsan instance is key to achieving optimal performance and reliability for your blockchain RPC requests.