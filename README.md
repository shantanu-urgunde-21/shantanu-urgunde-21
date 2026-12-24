<p align="center">
  <img src="./assets/header.svg" alt="Shantanu S. Urgunde" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shantanu-urgunde/">
    <img src="https://img.shields.io/badge/LinkedIn-shantanu--urgunde-1f6feb?style=flat-square&labelColor=0d1117" alt="LinkedIn" />
  </a>
  <a href="https://codeforces.com/profile/urgundeshantanu">
    <img src="https://img.shields.io/badge/Codeforces-Expert%201647-1f6feb?style=flat-square&logo=codeforces&logoColor=white&labelColor=0d1117" alt="Codeforces" />
  </a>
  <img src="https://img.shields.io/badge/ICPC%20India-Under%20500-238636?style=flat-square&labelColor=0d1117" alt="ICPC" />
  <a href="mailto:shantanu.urgunde.24033@iitgoa.ac.in">
    <img src="https://img.shields.io/badge/Email-iitgoa.ac.in-30363d?style=flat-square&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email" />
  </a>
</p>

### About Me

Third-year Mathematics & Computing undergrad at **IIT Goa**, building distributed and backend systems in **Go**, **C++20**, and **Python**—from high-throughput L7 networking to stateful streaming and bounded RL control.

- Lead ML/DL preparation for IIT Goa's Inter-IIT Tech Meet team
- **Codeforces Expert** (Rating: 1647) · **Under 500** in ICPC India Preliminary Round
- **Top 20 / 450+ teams**, Clear Skies Hackathon (Operation Dronagiri, DST)

### Featured Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/shantanu-urgunde-21/JerryCop"><strong>JerryCop</strong></a> · <code>Go</code><br/><br/>
      Handwritten concurrent L7 reverse proxy in Go with longest-prefix routing, semaphore concurrency limiting, 64-shard per-IP token bucket, and 32 KB <code>sync.Pool</code> buffer reuse. Optional pluggable adaptive router (<code>pkg/bgp2c</code>) adds passive failover and bandit-guided P2C.<br/><br/>
      <sub><strong>~30k req/s</strong> (within 8% of NGINX, +30.7% vs Go stdlib) · <strong>14.8×</strong> speedup under latency skew</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/shantanu-urgunde-21/atcd"><strong>atcd</strong></a> · <code>Go</code> <code>gRPC</code> <code>PyTorch</code><br/><br/>
      Adaptive traffic controller pairing a lock-free Go gRPC gateway with Residual-PPO and a Simplex safety shield to tune concurrency and replicas under strict latency bounds.<br/><br/>
      <sub><strong>1,614.8 req/s</strong> @ 40.6 ms p99 vs 761.3 req/s Envoy v1.31 · 13.3 ns gate (0 allocs)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/shantanu-urgunde-21/axioma"><strong>axioma</strong></a> · <code>Python</code> <code>NetworkX</code> <code>Hybrid RAG</code>code> <code>LanceDB</code><br/><br/>
      Course-scoped math concept graph engine replacing flat PDF RAG with write-time DAG invariants, SHA-256 idempotency, and transactional cascade GC.<br/><br/>
      <sub><strong>91.7%</strong> Recall@5 vs 78.3% flat vector · 103.3 avg context tokens</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/shantanu-urgunde-21/realtime_news_ingestion_quant_pipeline"><strong>quant-stream-engine</strong></a> · <code>Python</code> <code>Kafka</code> <code>ClickHouse</code><br/><br/>
      5-microservice streaming pipeline using Pathway's Rust core for 250-min sliding <code>asof_join</code> windows over market ticks and news across 240+ equities.<br/><br/>
      <sub>Up to <strong>90× real-time</strong> replay · crash-safe stateful window persistence</sub>
    </td>
  </tr>
</table>

### Core Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,cpp,python,docker,kafka,postgres,prometheus,pytorch,linux,aws,git&theme=dark&perline=11" alt="Core Stack" />
</p>

<!-- Uncomment after generating ./assets/isocalendar.svg
### Commit Activity

<p align="center">
  <img src="./assets/isocalendar.svg" alt="Isometric Commit Calendar" />
</p>
-->
