# QuorumScale — Redis Cluster, Nginx LB & Architecture Simulator

![QuorumScale Simulator Preview](./screenshots/preview.png)

**QuorumScale** is an interactive distributed systems architecture simulator for modeling **Nginx load balancers**, **Redis clusters & caches**, **read replicas**, **message queues**, **circuit breakers**, and **failover cascades** using a discrete-event traffic engine in the browser.

> **Attribution:** Customized from the MIT-licensed [workersio/breakscale](https://github.com/workersio/breakscale) project. The original MIT license is preserved intact in [`LICENSE`](./LICENSE).

## Topology Presets & Live Stress Telemetry

![QuorumScale Metrics & Topology View](./screenshots/secondary.png)

## Highlights

- **Discrete-Event Simulation Engine**: Real queueing behavior, tail-latency percentile tracking (p50/p95/p99), saturation curves, and live request flow visualization directly in the browser.
- **High-Availability Building Blocks**: Wire together Nginx reverse proxies, load balancers, Redis cache clusters, primary/replica databases, sharded stores, Kafka/message queues, rate limiters, and circuit breakers.
- **Fault Injection & Failover Testing**: Trigger node crashes, slow downstreams, link loss, and retry storms to verify graceful degradation and redundancy.
- **Preset Architecture Library**: Load production-inspired topologies immediately and compare throughput, latency, and cost metrics in real time.

## Tech Stack

- **Simulation Core:** TypeScript Discrete-Event Engine
- **UI & Canvas:** React 19 + Vite
- **Icons:** Lucide React
- **Architecture Patterns:** Redis Cluster, Nginx / Load Balancing, Queues, Circuit Breakers

## Local Development

```bash
npm install --legacy-peer-deps
npm run dev
```

Build and preview the production bundle:

```bash
npm run build
npm run preview
```

## License

MIT — see [`LICENSE`](./LICENSE). Upstream project copyright belongs to the original `Breakscale` contributors.
