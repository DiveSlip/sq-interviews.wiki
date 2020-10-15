## Design a system to stream benchmark results in near-realtime and historical modes

## Environment
There are two active streams:
* stream of quotes (small payload but 100k events per seconds)
* stream of orders (small payload, 2k events per seconds)

Stream is just an abstraction. It is assumed to be easily plugged to any type of framework.

## Benchmark
It's a result of simple function that requires one order and a quote as input: benchmark = f(order, quote).

Benchmark should be applied to a trade and **all** quotes happened in between [10 minutes before the trade, 10 minutes after the trade]. 

## Near-realtime mode
Create a stream of benchmark results. Each new quote should produce a new benchmark for trades that are currently evaluated. Moreover, as soon as a new trade appears, benchmark results should be streamed for quotes from [10 minutes before the trade, now] time frame.

## Historical mode
Add an ability to analyze the data in the past on demand.