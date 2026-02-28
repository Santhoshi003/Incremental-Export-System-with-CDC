CDC Export System – Application-Level Change Data Capture 

Objective 🎯

Build a production-ready, fully containerized data export system that applies Change Data Capture (CDC) principles to efficiently synchronize large datasets.

This project demonstrates:

• Stateful CDC using watermarking
• Efficient full, incremental, and delta exports
• Asynchronous background processing
• Handling large datasets (100,000+ rows)
• Production-grade containerization and automated testing

The system simulates real-world backend data pipelines used to sync operational databases with downstream systems such as data warehouses, analytics platforms, or microservices.

---

Background – CDC and Watermarking 💧

Exporting complete datasets repeatedly becomes inefficient at scale. Change Data Capture (CDC) solves this by exporting only records that have changed since the last export.

This implementation uses:

• updated_at timestamps
• Soft deletes using is_deleted
• Consumer-specific high-water marks

Each consumer maintains independent export state, preventing:

• Duplicate exports
• Data loss
• Cross-consumer conflicts

---

Architecture Overview 🏗

Client
│
│ REST API
▼
FastAPI Application (Docker)
• Full Export Service
• Incremental Export Service
• Delta Export Service
• Watermark Manager
• CSV Writer
• Background Jobs
│
▼
PostgreSQL Database (Docker)
• users table
• watermarks table

Docker Compose orchestrates the services.
PostgreSQL stores user records and watermark state.
Exports run asynchronously and CSV files are written to a shared output directory.

---

Tech Stack 🧰

Language: Python 3.10
Framework: FastAPI
Database: PostgreSQL 13
ORM: SQLAlchemy
Containerization: Docker, Docker Compose
Testing: Pytest, pytest-cov

---

Running the Project 🐳

Prerequisites
• Docker
• Docker Compose

Start the system:

docker-compose up --build

Verify containers:

docker-compose ps

Expected:
• db → healthy
• app → running on port 8080

---

Health Check ❤️

curl [http://localhost:8080/health](http://localhost:8080/health)

Expected response:
{
"status": "ok",
"timestamp": "ISO_8601_TIMESTAMP"
}

---

Database Seeding 🌱

The database is automatically seeded during startup.

Seed guarantees:

• At least 100,000 users
• At least 1% soft-deleted users
• Timestamps distributed across multiple days
• Idempotent execution

---

Export APIs 📤

All exports run asynchronously and generate CSV files inside the output directory.

Full Export
Exports all non-deleted users.

POST [http://localhost:8080/exports/full](http://localhost:8080/exports/full)
Header: X-Consumer-ID: consumer-1

Incremental Export
Exports users updated after the consumer’s last watermark.

POST [http://localhost:8080/exports/incremental](http://localhost:8080/exports/incremental)
Header: X-Consumer-ID: consumer-1

Delta Export
Exports changes along with operation type (INSERT, UPDATE, DELETE).

POST [http://localhost:8080/exports/delta](http://localhost:8080/exports/delta)
Header: X-Consumer-ID: consumer-3

---

Watermark Behavior 🔐

• Each consumer maintains independent state
• Watermarks update only after successful export
• Failed exports do not advance watermarks
• Prevents duplication and ensures consistency

---

Testing 🧪

Run tests:

docker-compose exec app pytest --cov=app

Coverage result: 84%
This exceeds the required 70% minimum coverage ✔

---

Environment Variables ⚙

DATABASE_URL=postgresql://user:password@db:5432/mydatabase
PORT=8080
EXPORT_DIR=/app/output

---

Demo Video 🎥

Project demonstration video:
[https://drive.google.com/file/d/1hNTmGSpy4wqxZjQTRFGcQCCsJMHkfZLZ/view?usp=drive_link](https://drive.google.com/file/d/1hNTmGSpy4wqxZjQTRFGcQCCsJMHkfZLZ/view?usp=drive_link)

---

Final Notes 🏁

This project demonstrates real-world backend engineering capabilities including:

• Stateful data processing
• Change Data Capture design patterns
• Asynchronous job execution
• Scalable system architecture
• Production-ready testing and deployment

The architecture closely reflects patterns used in modern backend systems and large-scale data pipeline infrastructures.

---
