```md
# Scalability
Scalability means **Scale + Availability**.

Assume we have one machine with **8GB RAM** and **4 Core CPUs**.  
The machine can handle a limited number of requests. If more requests come, then the machine should scale up.

There are 2 types of Scalability:

## 1. Vertical Scaling
- Vertical Scaling means making one machine more powerful by increasing system resources such as:
  - RAM
  - CPU
  - Storage

- Example:
  - Upgrade from:
    - 8GB RAM → 32GB RAM
    - 4 Core CPU → 16 Core CPU

- Problem:
  - There is a maximum hardware limit.
  - Beyond that limit, we cannot extend the system resources further.

- To overcome this problem, **Horizontal Scaling** comes into the picture.

---

## 2. Horizontal Scaling
- Horizontal Scaling means instead of increasing resources of the same machine, we add multiple machines.

- Example:
  - Add 50 machines with:
    - 8GB RAM
    - 4 Core CPUs

- These multiple small-capacity machines together can handle a very large number of requests.

- Horizontal Scaling is commonly used in:
  - Distributed Systems
  - Microservices Architecture
  - Cloud Applications

---

# Latency
- Latency means how much time an application takes to process a single request and send back the response.

- If the response comes very fast, then latency is low.

## Formula
- Fast Response = Low Latency
- Slow Response = High Latency

## Important Points
- Always design a system with **Low Latency**.
- To avoid latency problems:
  - Remove unnecessary API calls
  - Optimize database operations
  - Reduce network delay
  - Use caching mechanisms

---

# Throughput
- Throughput means how many requests an application can process within a certain amount of time.

## Example
- If an application receives 100 requests and processes all 100 requests in 1 second, then the throughput is high.

## Formula
- High Throughput = Maximum number of requests processed in minimum time
- Low Throughput = Minimum number of requests processed in maximum time

## To Improve Throughput
- Use:
  - Cache
  - Load Balancers
  - Efficient Database Queries
  - Asynchronous Processing
  - Message Queues

---

# Bottleneck
- Bottleneck means one component in the application slows down the entire system.

## Example
Consider a Three-Tier Architecture:
1. UI Layer
2. Backend Layer
3. Database Layer

- Assume:
  - UI Layer is optimized
  - Backend Layer is optimized
  - Database Layer is slow

- Because the Database Layer is slow, the entire application becomes slow.

- In this case:
  - **Database Layer is the Bottleneck**

---

# Availability
- Availability means how much time a system/application is up and running without failure.

- Higher availability means:
  - Less downtime
  - Better user experience

## Example
- 99.9% Availability
- 99.99% Availability

- Systems should be designed with **High Availability** whenever possible.

---

# Fault Tolerance
- Fault Tolerance means the application can continue processing requests even if failures occur.

## Example
- Assume an application is deployed on 2 servers:
  - Server 1
  - Server 2

- If Server 1 crashes:
  - Server 2 can still handle all incoming requests.

- This ensures the application continues working without interruption.

## Fault Tolerance Techniques
- Redundancy
- Replication
- Failover Mechanisms
- Load Balancers
- Distributed Systems
```
