# Load Balancing Strategies

Bunsan supports multiple load balancing strategies to distribute incoming RPC requests across configured nodes efficiently. This page explains the available strategies, how they work, how to configure them, and best practices for their use.

## Available Strategies

Bunsan currently supports three load balancing strategies:

1. Round Robin
2. Least Connections
3. Random

### 1. Round Robin

**Internal Identifier**: `RoundRobin`

**Description**: The Round Robin strategy distributes requests evenly across all healthy nodes in a circular order. It cycles through the list of available nodes, sending each new request to the next node in line.

**Pros**:
- Simple and predictable
- Ensures an even distribution of requests over time
- Works well when all nodes have similar capacity and performance

**Cons**:
- Doesn't account for varying node capacity or current load
- May not be optimal if nodes have different performance characteristics

**Use Case**: Ideal for scenarios where all nodes have similar capacity and performance, and you want to ensure an even distribution of requests.

### 2. Least Connections

**Internal Identifier**: `LeastConnections`

**Description**: The Least Connections strategy sends new requests to the node with the fewest active connections. This approach aims to balance the load based on the current activity of each node.

**Pros**:
- Adapts to varying node capacity and performance
- Helps prevent overloading of any single node
- Can improve overall response times by favoring less busy nodes

**Cons**:
- Slightly more complex than Round Robin
- May result in uneven distribution if node performance varies significantly

**Use Case**: Best for scenarios where nodes may have different capacities or when you expect varying load patterns. It's particularly useful in dynamic environments where node performance may fluctuate.

### 3. Random

**Internal Identifier**: `Random`

**Description**: The Random strategy selects a healthy node at random for each incoming request. This introduces an element of chance in the load distribution.

**Pros**:
- Simple to implement
- Can work well for a large number of requests over time
- Helps mitigate issues with "sticky" sessions or caching

**Cons**:
- May lead to uneven distribution in the short term
- Doesn't account for node capacity or current load

**Use Case**: Suitable for scenarios where you want to avoid any potential patterns in request distribution, or when you have a very large number of nodes and requests.

## Configuring Load Balancing Strategies

You can configure the load balancing strategy for each chain in your `config.toml` file. Here's an example:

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

[[chains]]
name = "Optimism"
chain_id = 10
chain = "Optimism"
load_balancing_strategy = "RoundRobin"
nodes = [
    "https://1rpc.io/op",
    "https://optimism.blockpi.network/v1/rpc/public",
]

[[chains]]
name = "Arbitrum One"
chain_id = 42161
chain = "Arbitrum"
load_balancing_strategy = "Random"
nodes = [
    "https://1rpc.io/arb",
    "https://arbitrum.blockpi.network/v1/rpc/public",
]
```

Set the `load_balancing_strategy` field to one of the following values:
- `"RoundRobin"`
- `"LeastConnections"`
- `"Random"`

## Best Practices

1. **Understand Your Workload**: Choose a strategy that best fits your specific use case and the characteristics of your nodes.

2. **Monitor and Adjust**: Regularly monitor the performance of your nodes and adjust the strategy if needed. You can use the `bunsan nodes` command or the `/health` endpoint to check node status and load.

3. **Combine Strategies**: Consider using different strategies for different chains based on their specific requirements and node characteristics.

4. **Test Performance**: Use the `bunsan benchmark` command to test the performance of different strategies and find the optimal configuration for your setup.

5. **Consider Node Capacity**: If you have nodes with significantly different capacities, the Least Connections strategy might be the most suitable.

6. **Update Regularly**: Keep your Bunsan installation up to date to benefit from improvements and potential new strategies in future releases.

## Implementing Custom Strategies

While Bunsan provides three built-in strategies, advanced users might want to implement custom load balancing strategies. Here's a general outline of how to add a new strategy:

1. Create a new struct in `load_balancer.rs` that implements the `LoadBalancingStrategy` trait.
2. Implement the `select_node` method for your new strategy.
3. Add a new variant to the `StrategyType` enum in `load_balancer.rs`.
4. Update the `create_strategy` method in the `StrategyType` impl to return your new strategy.
5. Update the configuration parsing logic to recognize your new strategy type.
6. Update the documentation and this Load Balancing Strategies page.

Here's a simplified example of how a custom strategy might be implemented:

```rust
pub struct MyCustomStrategy;

impl LoadBalancingStrategy for MyCustomStrategy {
    fn select_node(&self, nodes: &[Arc<NodeHealth>]) -> Option<Arc<NodeHealth>> {
        // Your custom node selection logic here
    }

    fn as_any(&self) -> &dyn Any {
        self
    }
}
```

Remember to thoroughly test any custom strategies before using them in a production environment.

By leveraging these load balancing strategies effectively, you can optimize the performance, reliability, and efficiency of your Bunsan RPC load balancer across multiple chains and nodes.