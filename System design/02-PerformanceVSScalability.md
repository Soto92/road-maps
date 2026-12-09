# Performance vs Scalability

## Overview

Performance and scalability describe different problems. A **performance problem** appears when the system is slow for a single user. A **scalability problem** appears when the system is fast for one user but degrades as load increases. A system can be fast but not scalable, or scalable but not especially fast for any individual request.

## Performance

Performance is about how quickly and efficiently a system handles a unit of work. It is usually measured with:

- **Latency** — time to complete one request (p50, p95, p99).
- **Throughput** — requests or operations completed per unit of time.
- **Resource efficiency** — CPU, memory, disk, and network consumed per request.

Performance is often improved by optimizing algorithms, reducing round trips, adding indexes, caching, batching, and removing unnecessary work.

## Scalability

Scalability is the ability of a system to handle growth—more users, data, or traffic—without a disproportionate loss of performance. It is improved by adding resources (horizontal or vertical scaling), partitioning work, replicating data, and removing bottlenecks.

Two useful distinctions:

- **Vertical scaling (scale up)** — make one machine bigger. Simple, but bounded by hardware and often expensive.
- **Horizontal scaling (scale out)** — add more machines. More resilient and elastic, but requires statelessness, partitioning, and coordination.

## Comparison

| Aspect | Performance | Scalability |
| --- | --- | --- |
| Question answered | How fast is one request? | How well does the system handle growth? |
| Typical symptom | Slow response for a single user | Fast for one user, slow under load |
| Main levers | Algorithms, indexes, caching, batching | Replication, sharding, load balancing, async processing |
| Failure mode | Consistently slow | Sudden degradation at a threshold |
| Cost profile | Often lower latency at higher cost per unit | Often higher total cost but more elasticity |

## Tradeoffs

- **Optimizing performance can hurt scalability.** A highly optimized single-node design may be hard to distribute.
- **Scaling out adds coordination cost.** Network hops, serialization, and consistency mechanisms can increase per-request latency.
- **Caching improves both, but adds staleness and invalidation complexity.**
- **Vertical scaling is simpler but has a hard ceiling and can create a single point of failure.**
- **Horizontal scaling improves fault tolerance but requires stateless services and careful data partitioning.**

## Use Cases

- Use performance tuning when a small number of users experience slow responses.
- Use scalability work when latency grows with traffic or when traffic is expected to spike.
- Use vertical scaling for quick relief or early-stage systems.
- Use horizontal scaling for internet-facing services, unpredictable demand, and high availability.

## Best Practices

- Measure before optimizing; identify the real bottleneck.
- Track both latency percentiles and throughput, not averages alone.
- Design for statelessness early if horizontal scaling is likely.
- Load test at expected and peak traffic, including failure scenarios.
- Separate performance work from scalability work so you can reason about each.

## Related Topics

- [Latency vs Throughput](03-LatencyVSThroughput.md)
- [Load Balancers](09-LoadBalancers.md)
- [Caching](12-Caching.md)
