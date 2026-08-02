# Database Schema

**Status:** V1 Locked

**Version:** 1.0

---

# Purpose

This document defines the relational database schema for EntryGraph V1.

The schema is intentionally simple to enable rapid product development while remaining extensible for future versions.

---

# Design Principles

- PostgreSQL is the primary data store.
- Every table uses UUID as the primary key.
- Every table contains audit timestamps.
- Relationships are enforced using foreign keys.
- Images are stored in Cloudinary. Only URLs are stored in PostgreSQL.
- Every business rule should be enforceable using the schema whenever possible.

---

# Entity Relationship Diagram

```text
User
 │
 ├──────────────┐
 │              │
 ▼              ▼
Claim      ClaimVerification
 │
 ▼
Destination
```

---

# Tables

## users

### Purpose

Stores authenticated users.

### Columns

| Column | Type | Nullable | Description |
|---------|------|----------|-------------|
| id | UUID | No | Primary Key |
| firebase_uid | VARCHAR(128) | No | Firebase User ID |
| name | VARCHAR(120) | No | Display Name |
| email | VARCHAR(255) | No | Email Address |
| profile_image_url | TEXT | Yes | Profile Picture |
| created_at | TIMESTAMP | No | Creation Time |
| updated_at | TIMESTAMP | No | Last Updated |

### Constraints

- email must be unique
- firebase_uid must be unique

---

## destinations

### Purpose

Represents a searchable physical destination.

### Columns

| Column | Type | Nullable | Description |
|---------|------|----------|-------------|
| id | UUID | No | Primary Key |
| google_place_id | VARCHAR(255) | Yes | Google Place ID |
| name | VARCHAR(255) | No | Destination Name |
| address | TEXT | No | Full Address |
| latitude | DECIMAL(10,7) | No | Latitude |
| longitude | DECIMAL(10,7) | No | Longitude |
| destination_type | DestinationType | No | Destination Category |
| created_at | TIMESTAMP | No | Creation Time |
| updated_at | TIMESTAMP | No | Last Updated |

---

## claims

### Purpose

Stores independently verifiable statements about destinations.

### Columns

| Column | Type | Nullable | Description |
|---------|------|----------|-------------|
| id | UUID | No | Primary Key |
| destination_id | UUID | No | FK → destinations |
| created_by | UUID | No | FK → users |
| category | ClaimCategory | No | Claim Category |
| title | VARCHAR(255) | No | Short Claim Title |
| description | TEXT | No | Detailed Explanation |
| image_url | TEXT | Yes | Supporting Image |
| status | ClaimStatus | No | Claim Status |
| created_at | TIMESTAMP | No | Creation Time |
| updated_at | TIMESTAMP | No | Last Updated |

---

## claim_verifications

### Purpose

Stores community verification for claims.

### Columns

| Column | Type | Nullable | Description |
|---------|------|----------|-------------|
| id | UUID | No | Primary Key |
| claim_id | UUID | No | FK → claims |
| user_id | UUID | No | FK → users |
| verification_type | VerificationType | No | VERIFY / DISPUTE |
| created_at | TIMESTAMP | No | Verification Time |

### Constraints

A user can verify a claim only once.

Unique Constraint:

(claim_id, user_id)

---

# Relationships

## User

- Creates many Claims.
- Verifies many Claims.

---

## Destination

- Has many Claims.

---

## Claim

- Belongs to one Destination.
- Created by one User.
- Has many Verifications.

---

## Claim Verification

- Belongs to one User.
- Belongs to one Claim.

---

# Enums

## ClaimCategory

- ACCESS
- WAYFINDING
- PARKING
- SECURITY
- ACCESSIBILITY
- FACILITY
- POLICY
- LOCAL_CONDITION
- TEMPORARY_EVENT
- OTHER

---

## ClaimStatus

- PENDING
- VERIFIED
- DISPUTED
- ARCHIVED

---

## VerificationType

- VERIFY
- DISPUTE

---

## DestinationType

- APARTMENT
- OFFICE
- HOSPITAL
- MALL
- AIRPORT
- METRO_STATION
- RESTAURANT
- HOTEL
- SCHOOL
- COLLEGE
- BANK
- GOVERNMENT_OFFICE
- WAREHOUSE
- PARK
- OTHER

---

# Indexes

## users

- email
- firebase_uid

---

## destinations

- google_place_id
- name
- latitude
- longitude

---

## claims

- destination_id
- created_by
- category
- status

---

## claim_verifications

- claim_id
- user_id

---

# Business Rules

1. Every Claim belongs to exactly one Destination.

2. Every Claim is created by exactly one User.

3. Every Verification belongs to one Claim and one User.

4. A User cannot verify the same Claim twice.

5. Images are optional.

6. A Claim may exist without any Verification.

7. Destination records are immutable except for administrative updates.

---

# Deferred to V2

The following entities are intentionally excluded from V1.

- Evidence
- Confidence
- Reputation
- Communities
- Mapper Levels
- Rewards
- Version History
- Moderation Queue
- Notifications
- AI-generated Claims

## Future Compatibility

Evidence will be introduced as a first-class entity in V2.

The existing image_url column on Claim will migrate to the Evidence model without requiring changes to the Claim API.