# ecommerce-spring-cloud-api-gateway

API Gateway for the Spring Cloud microservices demo project.

## What This Service Does

This is the **single entry point** of the system. All client requests arrive here and are routed to the appropriate downstream microservice based on the request path.

It is built with **Spring Cloud Gateway** (MVC/servlet stack) and integrates with **Eureka** for dynamic service resolution — no hardcoded host or port for any downstream service.

## Route Configuration

Routes are not defined locally. They are loaded at startup from `api-gateway.yml` in the `spring-cloud-config-repo`:

| Route ID | Path Prefix | Target |
|---|---|---|
| `product-service` | `/api/products/**` | `lb://product-service` |
| `inventory-service` | `/api/inventory/**` | `lb://inventory-service` |
| `order-service` | `/api/orders/**` | `lb://order-service` |

`lb://` means the gateway resolves the service address through Eureka with client-side load balancing.

## Key Configuration

| Property | Value | Why |
|---|---|---|
| `server.port` | `8080` | Exposed entry point for all clients |
| `spring.application.name` | `api-gateway` | Used by Config Server and Eureka to identify this service |
| `spring.cloud.config.uri` | `http://localhost:8888` | Where to fetch the externalized configuration |

## How to Run

```bash
./mvnw spring-boot:run
```

Config Server and Discovery Server must already be running before starting this service.

## Stack

| Component | Version |
|---|---|
| Java | 21 |
| Spring Boot | 4.0.6 |
| Spring Cloud | 2025.1.1 |
| Gateway | via `spring-cloud-starter-gateway-server-webmvc` |
| Service Discovery | via `spring-cloud-starter-netflix-eureka-client` |
| Config Client | via `spring-cloud-starter-config` |

## Startup Order

This service must start **last**:

```
1. config-server      :8888
2. discovery-server   :8761
3. product-service    :8081
4. inventory-service  :8082
5. order-service      :8083
6. api-gateway        :8080   ← this service
```

---

# Project Overview — Spring Cloud Microservices Demo

An educational project to learn Spring Cloud by building a minimal e-commerce system using a microservices architecture.

## Goal

Implement the core Spring Cloud building blocks — centralized configuration, service discovery, inter-service communication, API routing, and resilience — all wired together in a realistic (but simple) distributed system.

## Architecture

```
[HTTP Client]
      |
[API Gateway :8080]
      |
      ├──→ [Product Service   :8081]
      ├──→ [Inventory Service :8082]
      └──→ [Order Service     :8083]
                  |
                  ├──→ [Product Service]    (via OpenFeign)
                  └──→ [Inventory Service]  (via OpenFeign)

All services register on      → [Eureka Discovery Server :8761]
All services read config from → [Config Server :8888]
Config Server reads from      → [config-repo on GitHub]
```

## Repository Structure (Polyrepo)

| # | Repository | Role |
|---|---|---|
| 1 | `spring-cloud-config-repo` | Plain YAML files, read by Config Server via Git |
| 2 | `spring-cloud-config-server` | Serves centralized configuration over HTTP |
| 3 | `spring-cloud-discovery-server` | Eureka — service registry |
| 4 | `spring-cloud-api-gateway` | Single entry point, routes requests to microservices |
| 5 | `spring-cloud-product-service` | Product CRUD |
| 6 | `spring-cloud-inventory-service` | Inventory CRUD |
| 7 | `spring-cloud-order-service` | Order orchestration, calls product and inventory |

## Spring Cloud Concepts Covered

| Concept | Component | Repository |
|---|---|---|
| Centralized configuration | Spring Cloud Config | `config-server` + `config-repo` |
| Service Discovery | Netflix Eureka | `discovery-server` |
| Client-side load balancing | Spring Cloud LoadBalancer | built into Feign and Gateway |
| Inter-service communication | OpenFeign | `order-service` |
| API Gateway / routing | Spring Cloud Gateway | `api-gateway` |
| Circuit Breaker (optional) | Resilience4j | `order-service` |

## Common Stack

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>4.0.6</version>
</parent>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-dependencies</artifactId>
      <version>2025.1.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

**Java:** 21