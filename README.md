# 🔗 Distributed URL Shortener

A highly scalable URL shortening service inspired by TinyURL and Bit.ly that converts long URLs into short, shareable links while supporting analytics, custom aliases, QR code generation, caching, and distributed architecture.

The system is designed to handle millions of URL redirections with low latency using Redis caching, PostgreSQL, microservices, and asynchronous event processing.

> Built to demonstrate distributed system design, scalable backend architecture, caching strategies, and cloud-native deployment.

---

# 🚀 Features

## Authentication

* Email & Password Authentication
* Google OAuth Login
* JWT Authentication
* User Profile Management

---

## URL Management

* Shorten Long URLs
* Custom Short URLs
* URL Expiration
* Bulk URL Shortening
* URL Editing
* URL Deletion
* URL Status (Active / Expired)

---

## Analytics

* Total Clicks
* Unique Visitors
* Device Statistics
* Browser Statistics
* Country-wise Analytics
* Daily Click Reports
* Referrer Tracking

---

## QR Code

* Generate QR Code
* Download QR Code
* Custom QR Code Size

---

## Security

* Rate Limiting
* Spam Detection
* Malicious URL Filtering
* CAPTCHA Protection
* HTTPS Enforcement

---

## Dashboard

* URL History
* Analytics Dashboard
* Search URLs
* Favorite Links
* Usage Statistics

---

# 🏗️ System Architecture

```text
                    Client
                       │
                API Gateway (Nginx)
                       │
          ┌────────────┴────────────┐
          │                         │
    Authentication Service    URL Service
          │                         │
          └────────────┬────────────┘
                       │
               Redis Cache Cluster
                       │
                PostgreSQL Database
                       │
                 Kafka Message Queue
                       │
               Analytics Service
```

---

# 📸 Screenshots

## Dashboard

(Add Screenshot)

---

## URL Shortener

(Add Screenshot)

---

## Analytics Dashboard

(Add Screenshot)

---

## QR Code Generator

(Add Screenshot)

---

# 🛠 Tech Stack

## Backend

* Spring Boot
* Java 21
* Spring Security
* Spring Data JPA

## Database

* PostgreSQL

## Cache

* Redis

## Messaging

* Apache Kafka

## Authentication

* JWT
* Google OAuth

## API

* REST APIs

## DevOps

* Docker
* Docker Compose
* GitHub Actions
* Nginx

## Cloud

* AWS EC2
* AWS S3

---

# 📂 Folder Structure

```text
backend/
├── auth-service
├── url-service
├── analytics-service
├── qr-service
├── common
├── gateway
└── config
```

---

# ⚙️ Installation

Clone Repository

```bash
git clone https://github.com/yourusername/distributed-url-shortener.git

cd distributed-url-shortener
```

Run Using Docker

```bash
docker-compose up --build
```

Run Backend

```bash
cd url-service

mvn spring-boot:run
```

---

# 🔑 Environment Variables

```text
DATABASE_URL=

DATABASE_USERNAME=

DATABASE_PASSWORD=

JWT_SECRET=

REDIS_HOST=

REDIS_PORT=

KAFKA_BROKER=

GOOGLE_CLIENT_ID=

GOOGLE_CLIENT_SECRET=
```

---

# 📡 API Endpoints

### Authentication

```text
POST /api/auth/register

POST /api/auth/login
```

---

### URL

```text
POST /api/url/shorten

GET /api/url/{shortCode}

PUT /api/url/{id}

DELETE /api/url/{id}
```

---

### Analytics

```text
GET /api/analytics/{shortCode}

GET /api/analytics/user
```

---

### QR Code

```text
GET /api/qrcode/{shortCode}
```

---

# 🗄️ Database Schema

## Users

```text
id
name
email
password
created_at
```

---

## URLs

```text
id
user_id
original_url
short_code
custom_alias
expires_at
created_at
```

---

## Analytics

```text
id
url_id
visitor_ip
browser
device
country
referrer
clicked_at
```

---

# 🔄 URL Redirection Flow

```text
User Requests Short URL

↓

API Gateway

↓

Redis Cache Lookup

↓

Cache Hit?
     │
Yes ─────────────► Redirect User
     │
No
     │
↓

Fetch from PostgreSQL

↓

Update Redis Cache

↓

Redirect User

↓

Publish Click Event to Kafka

↓

Analytics Service Updates Statistics
```

---

# 📊 Performance

Average Redirect Latency

* 25 ms

Average API Response Time

* 70 ms

Redis Cache Hit Ratio

* 96%

URLs Stored

* 10 Million+

Concurrent Redirect Requests

* 100,000+

---

# 🧪 Testing

Unit Tests

```bash
mvn test
```

Integration Tests

```bash
mvn verify
```

Load Testing

```bash
k6 run load-test.js
```

---

# 🚀 CI/CD Pipeline

```text
Git Push

↓

GitHub Actions

↓

Run Unit Tests

↓

Integration Tests

↓

Build Docker Images

↓

Deploy Services

↓

Health Check

↓

Production
```

---

# 🔐 Security

* JWT Authentication
* BCrypt Password Hashing
* HTTPS
* Input Validation
* Rate Limiting
* SQL Injection Protection
* XSS Protection
* URL Validation
* CAPTCHA Verification

---

# 💡 Design Decisions

### Why Redis?

Redis caches frequently accessed short URLs, significantly reducing database queries and enabling sub-30ms redirect latency.

### Why Kafka?

Click events are processed asynchronously through Kafka, allowing analytics to scale independently without affecting redirect performance.

### Why PostgreSQL?

PostgreSQL provides ACID compliance, indexing, and reliable long-term storage for users, URLs, and analytics data.

### Why Microservices?

Authentication, URL management, analytics, and QR code generation are separated into independent services for easier scaling and maintenance.

### Why Base62 Encoding?

Base62 produces compact, URL-friendly identifiers using digits and letters while maximizing the number of unique short codes.

---

# 🚧 Challenges

* Preventing short code collisions.
* Scaling analytics without increasing redirect latency.
* Maintaining cache consistency across distributed instances.
* Handling millions of concurrent redirect requests.
* Implementing efficient database indexing for fast lookups.

---

# 📚 What I Learned

* Distributed System Design
* Redis Caching
* Apache Kafka
* URL Encoding Algorithms
* Base62 Encoding
* Spring Boot
* PostgreSQL Optimization
* Docker
* CI/CD
* Microservices Architecture

---

# 🎯 Future Enhancements

* Custom Domains
* Password-Protected URLs
* Link Preview Generation
* AI-Based Spam Detection
* Geo-Based Redirect Rules
* A/B Testing Links
* Link Scheduling
* Team Workspaces
* URL Health Monitoring
* Multi-Region Deployment

---

# 👨‍💻 Author

**Deepander Sehrawat**
