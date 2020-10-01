## Design a system to benchmark trades both in near-realtime and historical modes

## Environment
There are two active streams:
* stream of quotes (small payload but 100k events per seconds)
* stream of orders (small payload, 2k events per seconds)

## Benchmark
It's a simple function that requires an order and list of all quotes happens in between [10 minutes before the trade, 10 minutes after the trade]. The result of the benchmark is a list of deltas between quote prices and the order price.

## Near-realtime mode
Create a stream of benchmark results

## Historical mode
Add an ability to analyze the data in the past