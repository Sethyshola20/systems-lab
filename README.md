# Systems Lab

Hands-on systems engineering across two infrastructure tracks: **LLM inference serving** and **low-latency trading systems**.

Every project has one role, one measurable target, and a reproducible result recorded alongside the code. This repository is the index; each project lives in its own repository.

## Tracks

| Track | Focus | Projects |
| --- | --- | --- |
| **Inference Lab** | Serve, measure and optimize an open LLM end-to-end | tokenizer · bench · kv-cache · batching · quantization · bottleneck |
| **HFT Lab** | Build and measure low-latency market-data infrastructure in C++ and Rust | order-book · market-data-replay · latency-bench · queue · streaming-service |

## Project map

| Project | Track | Role | Status |
| --- | --- | --- | --- |
| [tokenizer](https://github.com/Sethyshola20/toukenizer) | Inference | Byte-level BPE front end: training, encoding, decoding, CLI and HTTP API | **Working** — benchmarked |
| bench | Inference | Baseline GPU serving benchmark (TTFT, ITL, tokens/s, cost) | Planned |
| kv-cache | Inference | Prefix/KV-cache memory and TTFT trade-off | Planned |
| batching | Inference | Continuous batching: throughput/latency frontier | Planned |
| quantization | Inference | FP16 vs AWQ/GPTQ/FP8: speed and accuracy delta | Planned |
| bottleneck | Inference | Capstone: one owned bottleneck, before/after | Planned |
| order-book | HFT | C++20 single-instrument limit order book and matching engine | Planned |
| market-data-replay | HFT | Exchange-feed subset decoder and deterministic replay | Planned |
| latency-bench | HFT | Latency measurement harness: percentiles, bursts, profiles | Planned |
| queue | HFT | Bounded queues and backpressure policy | Planned |
| streaming-service | HFT | Durable Rust log/offset streaming service | Planned |

## Measured results

`inference-lab/tokenizer` is the first completed stage. On a 1,336,390-byte sample (Apple M4, rustc 1.99.1, release):

| Implementation | Vocab | Tokens | Bytes/token | Median encode |
| --- | ---: | ---: | ---: | ---: |
| **Toukenizer (Rust, from scratch)** | 1,756 | 466,819 | 2.86 | **795.27 ms** |
| tiktoken `cl100k_base` | 100,277 | 339,782 | 3.93 | 49.24 ms |

Both round-trip exactly. Full table, commands and invariants: [results/baseline.md](https://github.com/Sethyshola20/toukenizer/blob/master/results/baseline.md).

## Layout

```text
systems-lab/
├── inference-lab/          # LLM inference serving track
│   ├── tokenizer/          # working Rust BPE tokenizer + benchmark
│   ├── bench/              # baseline serving benchmark
│   ├── kv-cache/           # prefix caching
│   ├── batching/           # continuous batching
│   ├── quantization/       # precision/accuracy trade-off
│   └── bottleneck/         # capstone
└── hft-lab/                # low-latency trading systems track
    ├── order-book/         # C++20 matching engine
    ├── market-data-replay/ # feed decoding + deterministic replay
    ├── latency-bench/      # measurement harness
    ├── queue/              # bounded queues / backpressure
    └── streaming-service/  # durable log/offset service
```

Each project folder contains a `README.md` (role, scope, target metric, status) and `docs/ROADMAP.md` (milestones). Results live under `results/`.

## Working method

- Correctness first: invariants and tests before optimization.
- Measure before changing: one change, one before/after table.
- Every number cites the command that produced it.
- Roadmap projects stay scoped to a single measurable outcome.
