# System Design Roadmap: Complete Summary

Below is an overview of every chapter in the roadmap, with a short explanation of each topic.

## Introduction

- **What is System Design?**: An introduction to the discipline of designing software systems that meet functional and non-functional requirements at scale.
- **How to approach System Design?**: A structured method for breaking down design problems, clarifying requirements, estimating capacity, and iterating on a solution.

## Performance vs Scalability

- **Performance vs Scalability**: Performance measures how fast a single system responds, while scalability measures how well it handles growing load by adding resources.

## Latency vs Throughput

- **Latency vs Throughput**: Latency is the time taken to complete one request; throughput is the number of requests handled per unit of time. Optimizing one can affect the other.

## Consistency Patterns

- **Consistency Patterns**: Overview of how distributed systems guarantee that data reads reflect writes, trading off correctness against speed.
- **Weak Consistency**: After a write, reads may or may not see the new value.
- **Eventual Consistency**: Replicas converge to the same value given enough time without new updates.
- **Strong Consistency**: Every read returns the most recent write, as if there were a single copy of the data.

## Availability vs Consistency

- **Availability vs Consistency**: Explores the tension between keeping a system responsive and keeping its data identical across nodes.
- **CAP Theorem**: In the presence of a network partition, a distributed system must choose between consistency and availability.

## Availability Patterns

- **Availability Patterns**: Techniques for keeping systems running despite failures.
- **Replication**: Copying data or services across multiple nodes so that one failure does not cause an outage.
- **Fail-Over**: Switching traffic to a standby component when the primary fails, either actively or passively.
- **Availability in Numbers**: Using percentages (such as "three nines") and downtime calculations to quantify availability targets.

## Background Jobs

- **Background Jobs**: Moving long-running or non-interactive work out of the request path.
- **Event-Driven**: Jobs are triggered by events such as user actions or messages.
- **Schedule Driven**: Jobs run at fixed times or intervals, such as nightly reports.
- **Returning Results**: Strategies for delivering results of background work back to users or systems.

## Domain Name System

- **Domain Name System**: How DNS translates human-readable domain names into IP addresses, including its hierarchy and caching behavior.

### Content Delivery Networks

- **Content Delivery Networks**: Geographically distributed servers that cache and serve content closer to users.
- **Pull CDNs**: The CDN fetches content from the origin on the first request and caches it.
- **Push CDNs**: Content is uploaded to the CDN proactively, suited to infrequently changing assets.

## Load Balancers

- **Load Balancers**: Distributing incoming traffic across multiple servers to improve reliability and throughput.
- **LB vs Reverse Proxy**: Comparing the two roles and when each is appropriate.
- **Load Balancing Algorithms**: Methods such as round robin, least connections, and IP hashing.
- **Layer 7 Load Balancing**: Routing based on application-level data such as HTTP headers or URLs.
- **Layer 4 Load Balancing**: Routing based on transport-level data such as IP address and port.
- **Horizontal Scaling**: Adding more machines to handle load, as opposed to upgrading a single machine.

## Application Layer

- **Application Layer**: The part of the architecture where business logic lives and where scaling decisions often get made.
- **Microservices**: Splitting an application into small, independently deployable services.
- **Service Discovery**: Mechanisms that let services find each other dynamically as instances come and go.

## Databases

- **Databases**: Choosing and scaling storage for application data.
- **SQL vs NoSQL**: Comparing relational and non-relational databases on schema, scaling, and consistency.

### NoSQL

- **Key-Value Store**: Simple lookups by key, very fast and scalable.
- **Document Store**: Stores semi-structured documents such as JSON.
- **Wide Column Store**: Column-family storage suited to large-scale analytical and write-heavy workloads.
- **Graph Databases**: Models entities and relationships, ideal for social and recommendation systems.

### RDBMS

- **SQL Tuning**: Improving query performance through indexes, query rewriting, and execution plan analysis.
- **Denormalization**: Duplicating data to reduce expensive joins at read time.
- **Federation**: Splitting databases by function, such as separate user and product databases.
- **Sharding**: Partitioning data horizontally across multiple database instances.
- **Replication**: Keeping copies of a database to improve read capacity and durability.

## Caching

- **Caching**: Storing frequently accessed data in fast storage to reduce load and latency.

### Strategies

- **Cache Aside**: The application checks the cache first and loads from the database on a miss.
- **Write-through**: Writes go to the cache and database together, keeping them in sync.
- **Write-behind**: Writes go to the cache first and are persisted to the database asynchronously.
- **Refresh Ahead**: The cache proactively refreshes entries before they expire.

### Types of Caching

- **Application Caching**: Caches kept in memory within the application process.
- **Database Caching**: Caching query results or rows inside the database layer.
- **Web Server Caching**: Caching responses at the web server level.
- **CDN Caching**: Caching content at edge locations.
- **Client Caching**: Browser or device-side caching of resources.

## Asynchronism

- **Asynchronism**: Decoupling producers and consumers so work can happen later rather than blocking the caller.
- **Task Queues**: Queues of units of work processed by workers.
- **Back Pressure**: Signaling upstream producers to slow down when consumers cannot keep up.
- **Message Queues**: Durable channels for passing messages between services.

## Idempotent Operations

- **Idempotent Operations**: Designing operations so repeating them produces the same result, which is essential for safe retries.

## Communication

- **Communication**: How components talk to each other.
- **HTTP**: The foundational request-response protocol of the web.
- **TCP**: A reliable, connection-oriented transport protocol.
- **UDP**: A fast, connectionless transport protocol that trades reliability for speed.
- **RPC**: Calling remote procedures as if they were local function calls.
- **gRPC**: A high-performance RPC framework using Protocol Buffers.
- **GraphQL**: A query language that lets clients request exactly the data they need.
- **REST**: An architectural style for APIs based on resources and HTTP methods.

## Performance Antipatterns

- **Performance Antipatterns**: Common mistakes that degrade system performance.
- **Improper Instantiation**: Creating resources repeatedly instead of reusing them.
- **Monolithic Persistence**: Forcing many services to share one database.
- **Noisy Neighbor**: One tenant or workload consuming resources that affect others.
- **Synchronous I/O**: Blocking threads while waiting on slow I/O operations.
- **Extraneous Fetching**: Retrieving more data than needed.
- **Busy Database**: Pushing too much computation onto the database.
- **Busy Frontend**: Overloading the client or frontend with processing.
- **Chatty I/O**: Making many small network calls where one batched call would do.
- **Retry Storm**: Aggressive retries amplifying an outage.
- **No Caching**: Repeatedly computing or fetching data that could be cached.

## Monitoring

- **Monitoring**: Observing system health and behavior in production.
- **Health Monitoring**: Checking whether services are up and functioning.
- **Availability Monitoring**: Measuring uptime from the user's perspective.
- **Performance Monitoring**: Tracking latency, throughput, and resource usage.
- **Security Monitoring**: Detecting suspicious activity and threats.
- **Usage Monitoring**: Understanding how features and resources are consumed.
- **Instrumentation**: Adding code hooks that emit metrics, logs, and traces.
- **Visualization & Alerts**: Dashboards and notifications that surface problems quickly.

## Cloud Design Patterns

- **Cloud Design Patterns**: Reusable solutions for common cloud architecture challenges.

### Messaging

- **Sequential Convoy**: Processing related messages in order.
- **Scheduling Agent Supervisor**: Coordinating distributed tasks through a supervisor.
- **Queue-based Load Leveling**: Using queues to smooth out spikes in demand.
- **Publisher/Subscriber**: Broadcasting messages to multiple interested consumers.
- **Priority Queue**: Processing urgent messages before others.
- **Pipes and Filters**: Breaking work into a chain of reusable processing steps.
- **Competing Consumers**: Multiple workers pulling from the same queue for parallel processing.
- **Choreography**: Services react to events without a central coordinator.
- **Claim Check**: Storing large payloads externally and passing only a reference in messages.
- **Async Request Reply**: Returning results asynchronously to a client that polls or receives a callback.

### Data Management

- **Valet Key**: Granting temporary, limited access to a resource.
- **Static Content Hosting**: Serving static files from cheap, scalable storage.
- **Sharding**: Partitioning data across nodes.
- **Materialized View**: Precomputing query results for faster reads.
- **Index Table**: Creating indexes on fields that are frequently queried.
- **Event Sourcing**: Storing state as a sequence of events.
- **CQRS**: Separating read and write models for independent optimization.
- **Cache-Aside**: The application manages cache population on demand.

### Design & Implementation

- **Strangler Fig**: Gradually replacing a legacy system piece by piece.
- **Sidecar**: Deploying helper components alongside a main service.
- **Static Content Hosting**: Serving static assets efficiently.
- **Leader Election**: Choosing a single coordinator among distributed nodes.
- **CQRS**: Separate command and query paths.
- **Pipes & Filters**: Composable processing stages.
- **Ambassador**: A helper proxy handling connectivity concerns for a service.
- **Gateway Routing**: Routing requests to backend services through a single gateway.
- **Gateway Offloading**: Moving shared concerns such as SSL to the gateway.
- **Gateway Aggregation**: Combining multiple backend calls into one client request.
- **External Config Store**: Storing configuration outside the deployable artifact.
- **Compute Resource Consolidation**: Combining workloads onto fewer resources to save cost.
- **Backends for Frontend**: Dedicated backend services tailored to each client type.
- **Anti-Corruption Layer**: A translation layer protecting a new system from legacy models.

## Reliability Patterns

- **Reliability Patterns**: Techniques for keeping systems dependable under failure.

### Resiliency

- **Bulkhead**: Isolating components so failures do not cascade.
- **Circuit Breaker**: Stopping calls to a failing service to give it time to recover.
- **Compensating Transaction**: Undoing completed steps when a multi-step operation fails.
- **Leader Election**: Electing a coordinator to avoid conflicting actions.
- **Health Endpoint Monitoring**: Exposing endpoints that report service health.
- **Queue-Based Load Leveling**: Buffering requests to absorb bursts.
- **Retry**: Reattempting transient failures with sensible backoff.
- **Scheduler Agent Supervisor**: Coordinating and recovering scheduled work.

### High Availability

- **Deployment Stamps**: Replicating complete deployments to scale and isolate.
- **Geodes**: Deploying services across regions for geographic resilience.
- **Bulkhead**: Partitioning resources for isolation.
- **Health Endpoint Monitoring**: Detecting unhealthy instances early.
- **Circuit Breaker**: Preventing cascading unavailability.

### Availability

- **Deployment Stamps**: Multiple deployments for availability.
- **Geodes**: Regional redundancy.
- **Throttling**: Limiting request rates to protect capacity.
- **Health Endpoint Monitoring**: Automated health checks.
- **Queue-Based Load Leveling**: Smoothing demand spikes.

### Security

- **Federated Identity**: Delegating authentication to a trusted identity provider.
- **Gatekeeper**: A protected front-end that validates requests before they reach services.
- **Valet Key**: Issuing scoped access tokens for direct resource access.
