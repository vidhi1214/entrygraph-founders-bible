# API Contracts

**Status:** V1 Locked

**Version:** 1.0

---

# Purpose

This document defines the REST API contract for EntryGraph V1.

The API contract acts as an agreement between the Flutter application and the Spring Boot backend.

Changes to this document should be backward compatible whenever possible.

---

# API Principles

- RESTful APIs
- JSON request and response
- UUID identifiers
- Stateless authentication
- JWT Bearer Token
- Consistent response structure
- HTTP status codes follow REST conventions

---

# Standard Response

## Success

```json
{
  "success": true,
  "data": {},
  "message": null
}
```

---

## Error

```json
{
  "success": false,
  "data": null,
  "message": "Destination not found."
}
```

---

# Authentication APIs

## Login

Authentication is handled by Firebase Google Sign-In.

The backend validates the Firebase token and creates the user if required.

### POST

```
/api/v1/auth/login
```

### Request

```json
{
  "firebaseToken": "<firebase-id-token>"
}
```

### Response

```json
{
  "success": true,
  "data": {
    "jwtToken": "...",
    "user": {}
  }
}
```

---

# User APIs

## Get Current User

### GET

```
/api/v1/users/me
```

---

# Destination APIs

## Search Destinations

### GET

```
/api/v1/destinations/search?q=fort
```

Returns matching destinations.

---

## Get Destination

### GET

```
/api/v1/destinations/{destinationId}
```

Returns destination details.

---

## Get Claims

### GET

```
/api/v1/destinations/{destinationId}/claims
```

Returns all claims for the destination.

---

# Claim APIs

## Create Claim

### POST

```
/api/v1/claims
```

### Request

```json
{
  "destinationId": "...",
  "category": "ACCESS",
  "title": "Visitor entrance",
  "description": "Use Gate 2.",
  "imageUrl": null
}
```

---

## Get Claim

### GET

```
/api/v1/claims/{claimId}
```

---

## Verify Claim

### POST

```
/api/v1/claims/{claimId}/verify
```

### Request

```json
{
  "verificationType": "VERIFY"
}
```

---

# Upload APIs

## Upload Photo

### POST

```
/api/v1/uploads/image
```

Returns Cloudinary image URL.

---

# HTTP Status Codes

| Status | Meaning |
|---------|----------|
| 200 | Success |
| 201 | Resource Created |
| 400 | Invalid Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 500 | Internal Server Error |

---

# Authentication

Every endpoint except login requires:

```
Authorization: Bearer <JWT>
```

---

# Versioning

All APIs are versioned.

```
/api/v1/
```

Future breaking changes will use:

```
/api/v2/
```

---

# Out of Scope (V1)

The following APIs are intentionally excluded.

- AI
- Reputation
- Rewards
- Communities
- Notifications
- Admin Dashboard
- Analytics
## Create Claim

### Purpose

Creates a new Claim for a Destination.

### Endpoint

POST /api/v1/claims

### Authentication

Required

### Request

...

### Response

...

### Validation

...

### Error Cases

...