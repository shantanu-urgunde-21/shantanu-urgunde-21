Shantanu S. Urgunde — B.Tech Mathematics & Computing @ IIT Goa. I build Go and C++20 systems infrastructure (networking, storage engines, adaptive traffic control) and applied ML/RL pipelines.

| System | Core Mechanism | Measured Result |
|---|---|---|
| [JerryCop](https://github.com/shantanu-urgunde-21/JerryCop) | Go L7 proxy + standalone `pkg/bgp2c` Fenwick bandit router, passive failover, `sync.Pool` | `skew10x` p99 `7.77` vs `103.91` Uniform P2C (`935.8` RPS); `Pick()` `147.7 ns` (`0 allocs`) |
| [lsm-kv](https://github.com/shantanu-urgunde-21/lsm-kv) | C++20 LSM engine: CRC32 WAL recovery, arena SkipList, Bloom SSTables, leveled compaction | `106,815 ops/s` rand buffered, `0.73 us` mmap hit p50, `3.27x` WA / `1.14x` SA, 50k-op ASan fuzz |
| [atcd](https://github.com/shantanu-urgunde-21/atcd) | Go gateway + gRPC control loop, Residual-PPO + Simplex safety shield | `1614.8 req/s` vs `761.3` Envoy v1.31 (`40.6 ms` p99); gate `13.30 ns/op` (`0 allocs`) |
| [axioma](https://github.com/shantanu-urgunde-21/axioma) | Course-scoped math concept atlas, SHA-256 idempotency, cascade GC, hybrid GraphRAG | `0.9167` Recall@5 vs `0.7833` flat vector (offline 30-query eval), `103.3` avg tokens |

Go · C++20 · Python · gRPC · Docker · Kafka · ClickHouse · Prometheus · PyTorch · ONNX · [LinkedIn](https://www.linkedin.com/in/shantanu-urgunde/) · [Codeforces](https://codeforces.com/profile/shantanu) · shantanu.urgunde.24033@iitgoa.ac.in
