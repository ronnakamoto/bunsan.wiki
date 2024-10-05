# Benchmarking

Bunsan includes a built-in benchmarking tool that allows you to evaluate and compare the performance of different load balancing strategies and configurations. This page explains how to use the benchmarking tool, interpret the results, and apply the insights to optimize your Bunsan setup.

## Running a Benchmark

To run a benchmark using Bunsan's CLI, use the following command:

```bash
bunsan benchmark [--duration <seconds>] [--requests-per-second <count>]
```

Options:
- `--duration <seconds>`: Specify the duration of the benchmark (default: 60 seconds)
- `--requests-per-second <count>`: Specify the number of requests per second (default: 100)

Example:
```bash
bunsan benchmark --duration 120 --requests-per-second 200
```

This command will run a benchmark for 120 seconds, simulating 200 requests per second.

## Understanding Benchmark Results

After running a benchmark, Bunsan will provide a detailed report. Here's an example of what the output might look like:

```
Benchmark Results:
Chain: Ethereum - Ethereum Mainnet (ID: 1)
Strategy: LeastConnections
Total requests: 24000
Total time: 120.05 seconds
Requests per second: 199.92
Average latency: 15.23 ms
Max latency: 87.45 ms
Min latency: 5.12 ms
-----------------------
Chain: Optimism - Optimism (ID: 10)
Strategy: RoundRobin
Total requests: 24000
Total time: 120.03 seconds
Requests per second: 199.95
Average latency: 18.76 ms
Max latency: 95.32 ms
Min latency: 6.89 ms
-----------------------
```

Let's break down what each metric means:

- **Chain**: The blockchain network being tested
- **Strategy**: The load balancing strategy used for this chain
- **Total requests**: The total number of requests processed during the benchmark
- **Total time**: The actual duration of the benchmark
- **Requests per second**: The average number of requests processed per second
- **Average latency**: The average time taken to process a request
- **Max latency**: The longest time taken to process a single request
- **Min latency**: The shortest time taken to process a single request

## Interpreting Benchmark Results

When interpreting benchmark results, consider the following:

1. **Requests per second (RPS)**: This metric indicates the throughput of your Bunsan instance. Higher is generally better, but make sure it meets your requirements.

2. **Average latency**: This represents the typical response time users will experience. Lower is better, but it should be balanced with throughput.

3. **Max latency**: This shows the worst-case scenario for response times. Occasional spikes are normal, but consistent high max latency might indicate issues.

4. **Min latency**: This represents the best-case scenario. It can help you understand the potential of your setup under ideal conditions.

5. **Consistency**: Compare results across different chains and strategies. Consistent performance is often preferable to highly variable performance.

## Using Benchmark Results to Optimize Your Setup

Here are some ways to use benchmark results to improve your Bunsan configuration:

1. **Compare Strategies**: Run benchmarks with different load balancing strategies for each chain. Choose the strategy that provides the best balance of throughput and latency for your needs.

2. **Identify Bottlenecks**: If a particular chain consistently underperforms, it might indicate issues with the RPC nodes for that chain. Consider adding more nodes or investigating the performance of individual nodes.

3. **Optimize Node Selection**: If you see high max latency values, you might need to add more high-performance nodes or remove underperforming ones.

4. **Adjust Connection Pool**: If you're not reaching your desired RPS, you might need to adjust the connection pool settings in your configuration.

5. **Scale Resources**: If you're hitting performance limits across all chains, consider running Bunsan on more powerful hardware or distributing load across multiple instances.

## Best Practices for Benchmarking

1. **Realistic Scenarios**: Set the `--requests-per-second` parameter to a value that reflects your expected real-world load.

2. **Adequate Duration**: Use a sufficient `--duration` to allow for warm-up and to capture a representative sample of performance. At least 60 seconds is recommended for most cases.

3. **Multiple Runs**: Perform multiple benchmark runs and average the results to account for variations.

4. **Isolate Variables**: When comparing configurations, change only one variable at a time (e.g., load balancing strategy) to clearly understand its impact.

5. **Production-Like Environment**: Run benchmarks in an environment that closely mirrors your production setup for the most relevant results.

6. **Regular Benchmarking**: Perform benchmarks regularly, especially after making configuration changes or updating Bunsan.

7. **Monitor System Resources**: While benchmarking, monitor CPU, memory, and network usage to identify any system-level bottlenecks.

## Advanced Benchmarking

For more advanced benchmarking scenarios, consider the following:

1. **Custom RPC Methods**: The built-in benchmark uses `eth_blockNumber`. For more realistic testing, you might want to create a custom benchmarking tool that uses a mix of RPC methods typical for your use case.

2. **Load Testing**: For stress testing, gradually increase the `--requests-per-second` parameter until you find the maximum throughput your setup can handle.

3. **Long-Running Tests**: For stability testing, run benchmarks for extended periods (hours or days) to identify any performance degradation over time.

4. **Multi-Instance Testing**: If you're running multiple Bunsan instances, benchmark the entire system to ensure load is properly distributed.

Remember that while benchmarking is a powerful tool for optimizing your Bunsan setup, real-world performance may vary. Always monitor your production environment and be prepared to make adjustments based on actual usage patterns.

By regularly benchmarking and optimizing your Bunsan configuration, you can ensure that your RPC load balancer provides the best possible performance and reliability for your blockchain applications.