# System Architecture

**Status:** V1 Locked

---

# Objective

This document defines the high-level architecture of EntryGraph V1.

The goal is to keep the system simple, scalable enough for early validation, and easy to develop by a small team.

---

# Architecture Overview

```text
                Flutter Mobile App
                        │
          Google Sign-In / Firebase Auth
                        │
                        ▼
                Spring Boot REST API
                        │
        ┌───────────────┼────────────────┐
        │               │                │
        ▼               ▼                ▼
 Destination Service  Claim Service  Verification Service
                        │
                        ▼
                   PostgreSQL
                        │
                        ▼
              Cloudinary (Photos)
```

---

# Components

## Flutter App

Responsibilities:

- User Authentication
- Search Destinations
- View Destination Details
- View Claims
- Create Claims
- Verify Claims

Flutter never talks directly to the database.

---

## Spring Boot API

Responsibilities:

- Authentication
- Business Logic
- Validation
- Authorization
- REST APIs

The backend is the single source of truth.

---

## PostgreSQL

Stores:

- Users
- Destinations
- Claims
- Claim Verifications

PostgreSQL is the primary database for V1.

---

## Cloudinary

Stores:

- Claim Photos

Only image URLs are stored in PostgreSQL.

---

# Request Flow

```text
User

↓

Flutter

↓

REST API

↓

Service Layer

↓

Repository Layer

↓

PostgreSQL

↓

Response

↓

Flutter UI
```

---

# Design Principles

- Mobile-first
- Backend-first development
- Stateless REST APIs
- Simple relational database
- No microservices
- No event-driven architecture
- No caching layer
- No message queues

---

# V1 Scope

Included:

- Login
- Search Destination
- View Claims
- Create Claim
- Upload Photo
- Verify Claim

Excluded:

- AI
- Rewards
- Reputation
- Communities
- Enterprise Features
- Offline Mode
- Notifications

---

# Future Evolution

The architecture is intentionally modular.

Future versions may introduce:

- Evidence Engine
- Confidence Engine
- Reputation Engine
- AI Recommendation Engine
- Community Features

These are outside the scope of V1.