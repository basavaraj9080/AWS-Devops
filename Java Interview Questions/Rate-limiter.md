# Rate Limiter in Spring Boot Using Resilience4j

## Introduction

In this video, we explore another important **resilience pattern** called **Rate Limiter**.

We will cover:

1. The problem with too many requests
2. What rate limiting is
3. Why rate limiting is needed
4. Where a rate limiter fits in a microservices architecture
5. How to implement rate limiting using Resilience4j in Spring Boot
6. Configuration options
7. Fallback and error handling

---

# The Problem: Too Many Requests

Consider the following microservices architecture:

```text
Client
   |
API Gateway
   |
Order Service
   |
Inventory Service
   |
Database
```

Suppose the **Inventory Service** can handle:

```text
100 requests per second
```

Everything works fine when traffic stays within this limit.

## What Happens During a Traffic Spike?

If the Inventory Service suddenly receives:

```text
10,000 requests per second
```

the following issues can occur:

- Thread exhaustion
- CPU utilization reaching 100%
- Database connection pool exhaustion
- Increased response times
- Service crashes

If the Inventory Service crashes, dependent services such as the Order Service may also fail, potentially impacting the entire system.

---

# What Is Rate Limiting?

**Rate Limiting** controls how many requests are allowed within a specific period of time.

## Example

Assume:

```text
5 requests per second
```

Behavior:

```text
Request #1 → Allowed
Request #2 → Allowed
Request #3 → Allowed
Request #4 → Allowed
Request #5 → Allowed
Request #6 → Rejected (Too Many Requests)
```

When the next second begins, the quota is refreshed:

```text
Next second:
5 more requests allowed
```

This prevents services from being overloaded.

---

# Why Do We Need Rate Limiting?

## 1. Traffic Spikes

Rate limiting protects services from sudden increases in traffic that could otherwise overload the system.

---

## 2. DDoS Attacks

Attackers may flood a system with large numbers of requests.

Rate limiting helps mitigate:

```text
Distributed Denial of Service (DDoS)
Request Flooding
```

---

## 3. Misbehaving Clients

Some clients continuously send requests due to bugs or poor implementation.

Rate limiting ensures:

```text
Excessive requests are rejected
```

---

## 4. Protecting Expensive APIs

Some APIs consume significant resources.

Example:

```text
Basic Plan   → 10 requests/sec
Premium Plan → 100 requests/sec
```

Rate limiting can enforce these quotas.

---

# Where Does Rate Limiting Fit?

## Option 1: API Gateway

```text
Client
   |
Rate Limiter
   |
API Gateway
   |
Services
```

Requests are blocked before entering the system.

---

## Option 2: Service-to-Service Calls

```text
Order Service
      |
Rate Limiter
      |
Inventory Service
```

Example:

- Order Service can handle high traffic
- Inventory Service cannot

A rate limiter can be placed before Inventory Service calls.

---

## Summary

Rate limiting can protect:

- Incoming traffic
- Outgoing service calls

The implementation remains largely the same regardless of where it is applied.

---

# Implementing Rate Limiter in Spring Boot

## Step 1: Add Resilience4j Dependency

Add the dependency to `pom.xml`:

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
```

Reload Maven after adding the dependency.

---

## Step 2: Add the @RateLimiter Annotation

```java
@RateLimiter(
    name = "inventoryService",
    fallbackMethod = "inventoryFallback"
)
public InventoryResponse getInventory() {
    ...
}
```

### Parameters

#### name

Identifies the rate limiter configuration.

```java
name = "inventoryService"
```

#### fallbackMethod

Called when requests are rejected.

```java
fallbackMethod = "inventoryFallback"
```

---

## Step 3: Create a Fallback Method

```java
public InventoryResponse inventoryFallback(Throwable throwable) {

    System.out.println("Fallback triggered");

    return new InventoryResponse(0);
}
```

Whenever rate limiting rejects a request, this method is executed.

---

## Step 4: Configure Rate Limiter

Add configuration to:

```yaml
application.yml
```

Example:

```yaml
resilience4j:
  ratelimiter:
    instances:
      inventoryService:
        limitForPeriod: 2
        limitRefreshPeriod: 10s
        timeoutDuration: 0s
```

---

# Understanding Configuration Parameters

## 1. limitForPeriod

Maximum requests allowed during a single period.

```yaml
limitForPeriod: 2
```

Meaning:

```text
Only 2 requests are allowed
```

---

## 2. limitRefreshPeriod

Defines the time window.

```yaml
limitRefreshPeriod: 10s
```

Meaning:

```text
2 requests every 10 seconds
```

---

## 3. timeoutDuration

Defines how long a request waits for permission.

```yaml
timeoutDuration: 0s
```

Meaning:

```text
Reject immediately
```

No waiting is performed.

---

## Example Flow

Configuration:

```yaml
limitForPeriod: 2
limitRefreshPeriod: 10s
```

Timeline:

```text
0-10 sec

Request #1 → Allowed
Request #2 → Allowed
Request #3 → Rejected
```

After 10 seconds:

```text
Quota Refreshed

Request #1 → Allowed
Request #2 → Allowed
```

---

# What Happens When a Request Is Rejected?

The fallback method is executed.

Example:

```java
public InventoryResponse inventoryFallback(Throwable throwable) {
    return new InventoryResponse(0);
}
```

This may cause downstream business logic to show:

```text
Out of Stock
```

because quantity is returned as zero.

---

# Error Produced by Rate Limiter

Typical exception:

```text
Request not permitted

RateLimiter 'inventoryService'
does not permit further calls
```

The exception is available via:

```java
Throwable throwable
```

allowing custom logging and handling.

---

# Internal Working of Resilience4j Rate Limiter

Resilience4j uses a **proxy-based approach**.

```text
Order Service
      |
Spring Proxy
      |
Rate Limiter
      |
Inventory Service
```

The proxy:

1. Intercepts method calls
2. Checks available permissions
3. Allows requests if permissions exist
4. Rejects requests if permissions are exhausted
5. Invokes the fallback method

This is similar to how Retry, Circuit Breaker, and other Spring-based resilience patterns work.

---

# Rate Limiting Algorithms

Common rate-limiting algorithms include:

## 1. Fixed Window

```text
5 requests / 10 seconds
```

At the end of the window:

```text
Counter Resets
```

---

## 2. Sliding Window

Uses a continuously moving time window for more accurate request tracking.

---

## 3. Token Bucket

Requests consume tokens from a bucket that refills at a fixed rate.

---

## 4. Leaky Bucket

Processes requests at a constant rate and smooths traffic bursts.

---

# Which Algorithm Does Resilience4j Use?

Resilience4j uses a **cycle-based rate limiting mechanism**.

## Example

```text
Period = 10 seconds
Permissions = 5
```

### Cycle 1

```text
0-10 sec

Request 1 → Allowed
Request 2 → Allowed
Request 3 → Allowed
Request 4 → Allowed
Request 5 → Allowed
Request 6 → Rejected
```

### Cycle 2

```text
10-20 sec

Permissions Refreshed

Request 1 → Allowed
Request 2 → Allowed
Request 3 → Allowed
Request 4 → Allowed
Request 5 → Allowed
Request 6 → Rejected
```

This behavior is very similar to a **Fixed Window** implementation.

---

# Rate Limiter vs Retry

Consider:

```java
@RateLimiter
@Retry
```

Logically:

```text
Rate Limiter should execute before Retry
```

Reason:

- If a request is already rate-limited,
- Retrying immediately provides little value.

Preferred flow:

```text
Rate Limiter
      ↓
Retry
      ↓
Service Call
```

---

# Key Takeaways

- Rate limiting prevents service overload.
- Protects against traffic spikes and DDoS attacks.
- Controls client usage and API quotas.
- Can be applied at API Gateway or service level.
- Resilience4j provides simple Spring Boot integration through `@RateLimiter`.
- Fallback methods gracefully handle rejected requests.
- Resilience4j uses a cycle-based mechanism similar to a fixed-window algorithm.
- Rate limiting is an important resilience and fault-tolerance pattern in microservices.

---

## Example Configuration

```yaml
resilience4j:
  ratelimiter:
    instances:
      inventoryService:
        limitForPeriod: 2
        limitRefreshPeriod: 10s
        timeoutDuration: 0s
```

---

## Example Annotation

```java
@RateLimiter(
    name = "inventoryService",
    fallbackMethod = "inventoryFallback"
)
public InventoryResponse getInventory() {
    ...
}
```

---

## Example Fallback

```java
public InventoryResponse inventoryFallback(Throwable throwable) {
    return new InventoryResponse(0);
}
```

---

## Conclusion

Rate Limiting is a critical resilience pattern that protects microservices from traffic spikes, malicious users, and resource exhaustion. Using **Resilience4j**, implementing rate limiting in Spring Boot is simple through annotations, configuration properties, and fallback methods.

---
---

 <img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/9242bc3b-509e-497a-b14e-46f0103207ff" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/6216b68c-144b-4d2e-970b-023ad0487685" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/cbf53720-9af4-4002-9990-7adb46c1dcaa" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/3bb1acf7-f911-4edb-aa63-830c5bb7265f" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/abf46eeb-ca0b-4f4e-9061-3386e952e604" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/6a7cc800-ba1b-41d9-b440-610c03c29457" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/8328d890-1a44-4586-acf4-a2aa8d452da9" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/1053c8cb-572a-4d5f-abad-c129ac5be903" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/25bbd1ee-c941-492d-960b-abb6252723ae" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/754bc81a-9a38-4f76-a3aa-42d06292d18f" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/8f56e665-41e7-4ba5-8305-285d65beb005" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/ec393279-f458-40ec-9d14-500dee95d34c" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/fdacbf87-d49d-4d50-af7d-a7021c416cce" />
</br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/c5ebe17e-175b-4915-af12-b08cf24124ef" />


 
