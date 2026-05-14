# WhatsApp Field Officer Verifier Microservice

A sanitized case study of a low-latency verification microservice built to support operational field teams using WhatsApp-based workflows.

This project demonstrates how I used cloud infrastructure, API design, caching, and automated data synchronization to reduce lookup latency, avoid unnecessary real-time analytical queries, and improve operational response speed.

## Project Summary

Field Officer verification required fast responses inside a WhatsApp workflow. The existing approach depended on querying analytical data sources directly, which introduced latency, timeout risk, and unnecessary query costs.

I designed a FastAPI microservice backed by Redis to serve verification requests quickly, while using BigQuery as the source of truth for analytical and operational records.

The system synchronized data from BigQuery into Redis on a scheduled basis, allowing real-time WhatsApp verification requests to be served from a low-latency cache.

---

## Business Problem

Operational teams needed a faster and more reliable way to verify Field Officers through WhatsApp.

The previous workflow had several issues:

- Direct BigQuery lookups were too slow for real-time user interaction
- Analytical queries created timeout risk during peak usage
- Repeated real-time lookups increased unnecessary query cost
- Verification workflows needed to scale across multiple markets
- The system needed to support lookup by more than one identifier

---

## Objective

Build a reliable verification layer that could:

- Respond to WhatsApp verification requests almost instantly
- Avoid real-time BigQuery queries during user-facing verification
- Support lookup by phone number and user ID
- Refresh operational data automatically
- Provide a repeatable deployment pattern for future markets

---

## My Role

I was responsible for:

- Designing the service architecture
- Building the FastAPI API layer
- Designing the Redis lookup strategy
- Automating BigQuery-to-Redis data synchronization
- Packaging the service with Docker
- Preparing the service for deployment on GCP Compute Engine
- Structuring the workflow for repeatable use across markets

---

## Architecture Overview

```mermaid
flowchart LR
    A[BigQuery Source Data] --> B[Scheduled Python Sync Job]
    B --> C[Data Cleaning & Validation]
    C --> D[Redis Cache]

    E[WhatsApp Request] --> F[FastAPI Verification Service]
    F --> D
    D --> F
    F --> G[Verification Response]

    H[Cloud Scheduler] --> B
    I[GCP Compute Engine] --> F
```

---

## System Components

### 1. BigQuery

BigQuery acted as the source of truth for Field Officer records and operational reference data. It stored the verified data used to refresh the serving layer.

### 2. Python Sync Job

A scheduled Python job extracted the latest approved records from BigQuery, transformed them into a cache-friendly format, and loaded them into Redis.

The sync job handled:

- Data extraction
- Basic validation
- Key formatting
- Redis refresh
- Error logging

### 3. Redis

Redis served as the low-latency lookup layer. Instead of querying BigQuery during every WhatsApp request, the API checked Redis directly.

The cache supported dual-key indexing:

- Phone number lookup
- User ID lookup

### 4. FastAPI

FastAPI exposed a lightweight verification endpoint for the WhatsApp workflow. The API accepted an identifier, checked Redis, and returned a structured verification response.

### 5. Docker

Docker was used to package the service and make deployment more repeatable.

### 6. GCP Compute Engine

The service was deployed on GCP Compute Engine to provide a stable cloud runtime environment.

### 7. Cloud Scheduler

Cloud Scheduler triggered the sync workflow at defined intervals to keep Redis updated.

![Process map showing the workflow architecture](assets/process-map.png)

---

## Technical Stack

- **Language:** Python
- **API Framework:** FastAPI
- **Cache Layer:** Redis
- **Data Warehouse:** BigQuery
- **Containerization:** Docker
- **Deployment:** GCP Compute Engine
- **Orchestration:** Cloud Scheduler
- **Package Manager:** uv Python packaging

---

## Key Design Decisions

### 1. Redis Instead of Real-Time BigQuery Queries

BigQuery is excellent for analytical workloads, but it is not ideal as a real-time lookup engine for high-frequency user-facing requests. Redis was introduced as the serving layer because it provides much faster key-value lookups.

### 2. Scheduled Sync Instead of Request-Time Querying

The system separates analytical storage from real-time serving. BigQuery remains the source of truth, while Redis holds a refreshed operational snapshot.

### 3. Dual-Key Indexing

Verification needed to support more than one lookup path. The cache was designed to support lookup by:

- Phone number
- User ID

This made the service more flexible for different operational workflows.

### 4. Dockerized Deployment

Docker improved repeatability and made the service easier to deploy, move, and maintain.

---

## Impact

- ✓ Achieved sub-5ms lookup latency from the Redis serving layer
- ✓ Reduced real-time BigQuery query cost for verification requests
- ✓ Improved response reliability for WhatsApp-based operational workflows
- ✓ Created a scalable pattern for multi-market verification use cases
- ✓ Reduced dependency on manual verification and slow data lookups

---

## Before vs After

| Area | Before | After |
|------|--------|-------|
| **Verification lookup** | Direct analytical query | Redis-backed API lookup |
| **Response speed** | Slower and timeout-prone | Sub-5ms cache lookup |
| **Query cost** | Real-time BigQuery cost | No real-time BigQuery lookup cost |
| **Scalability** | Harder to reuse | Repeatable architecture |
| **Lookup options** | Limited | Phone and user ID lookup |
---

## Example API Behavior

This is a simplified, sanitized example.

**Request:**

```json
{
  "identifier": "+254700000000"
}
```

**Response:**

```json
{
  "status": "verified",
  "field_officer_id": "FO-12345",
  "market": "KE",
  "active": true
}
```
---

## Lessons Learned

- Analytical databases should not always be used as real-time serving systems
- Caching can dramatically improve user-facing workflow performance
- Separating source-of-truth storage from low-latency serving improves reliability
- Small automation systems can have large operational impact when placed at the right workflow bottleneck
- Good data architecture is not just about tools; it is about matching the system design to the business problem
---

## Privacy Notice

This is a sanitized public case study.

It does not include:

- Private company data
- Production credentials
- Internal endpoints
- Real user records
- Proprietary business rules
- Production source code

All examples are simplified for portfolio demonstration purposes.

---

## Author

**Jackson Mwangi**  
Data & Operations Analyst | Analytics Engineer  
Nairobi, Kenya

- LinkedIn: [linkedin.com/in/waraga](https://www.linkedin.com/in/waraga)
- GitHub: [github.com/MwangiWaraga](https://github.com/MwangiWaraga)
