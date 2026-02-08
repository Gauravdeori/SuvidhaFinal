# SUVIDHA Backend - API Documentation

## Smart Urban Virtual Interactive Digital Helpdesk Assistant (SUVIDHA) - 2026
### Government of India (C-DAC, MeitY) Hackathon Project

---

## Overview

This document provides comprehensive API documentation for the SUVIDHA backend system. The backend is built using Lovable Cloud (PostgreSQL + Edge Functions) and follows RESTful API design principles with JWT-based authentication.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        SUVIDHA KIOSK                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │  React UI   │  │   Zustand   │  │ React Query │              │
│  │  (Touch)    │  │   (State)   │  │  (Caching)  │              │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘              │
└─────────┼────────────────┼────────────────┼─────────────────────┘
          │                │                │
          └────────────────┼────────────────┘
                           │
                    ┌──────▼──────┐
                    │   API Layer │
                    │  (api.ts)   │
                    └──────┬──────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
    ┌─────▼─────┐   ┌──────▼──────┐   ┌─────▼─────┐
    │   Auth    │   │   Citizen   │   │   Admin   │
    │ Functions │   │  Functions  │   │ Functions │
    └─────┬─────┘   └──────┬──────┘   └─────┬─────┘
          │                │                │
          └────────────────┼────────────────┘
                           │
                    ┌──────▼──────┐
                    │  PostgreSQL │
                    │  (Supabase) │
                    └─────────────┘
```

## Technology Stack

- **Runtime**: Deno (Edge Functions)
- **Database**: PostgreSQL (Supabase)
- **Authentication**: JWT-based with OTP verification
- **ORM**: Supabase Client (query builder)
- **Frontend**: React + TypeScript + Tailwind CSS

---

## Database Schema

### Tables

| Table | Description |
|-------|-------------|
| `profiles` | User profiles linked to auth.users |
| `user_roles` | Role assignments (citizen/admin) |
| `kiosk_sessions` | Active kiosk session tracking |
| `service_requests` | New service applications |
| `complaints` | Citizen complaints |
| `bills` | Utility bills |
| `payments` | Payment transactions |
| `receipts` | Digital receipts |
| `audit_logs` | DPDP Act compliance logging |
| `otp_verifications` | OTP storage for authentication |

### ENUMs

```sql
app_role: 'citizen' | 'admin'
service_type: 'electricity' | 'gas' | 'water' | 'waste' | 'municipal'
request_status: 'submitted' | 'under_review' | 'approved' | 'in_progress' | 'completed' | 'rejected'
payment_status: 'pending' | 'processing' | 'completed' | 'failed' | 'refunded'
payment_method: 'cash' | 'card' | 'upi' | 'netbanking' | 'wallet'
```

---

## API Endpoints

### Authentication Module

#### POST /auth-login
Generate and send OTP to mobile number.

**Request:**
```json
{
  "phone": "9876543210",
  "kiosk_id": "KIOSK-001"
}
```

**Response:**
```json
{
  "success": true,
  "message": "OTP sent successfully",
  "phone": "9876******",
  "expires_in": 300,
  "demo_otp": "123456"  // DEMO ONLY - Remove in production
}
```

#### POST /auth-verify-otp
Verify OTP and authenticate user.

**Request:**
```json
{
  "phone": "9876543210",
  "otp": "123456",
  "kiosk_id": "KIOSK-001",
  "name": "Citizen Name"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Logged in successfully",
  "user": {
    "id": "uuid",
    "phone": "9876543210",
    "name": "Citizen Name",
    "role": "citizen"
  },
  "session": {
    "id": "session-uuid",
    "kiosk_id": "KIOSK-001"
  }
}
```

---

### Citizen Services Module

#### GET /citizen-profile
Get authenticated user's profile.

**Headers:** `Authorization: Bearer <token>`

**Response:**
```json
{
  "success": true,
  "profile": {
    "id": "uuid",
    "phone": "9876543210",
    "name": "Citizen Name",
    "email": "citizen@example.com",
    "address": "123 Main Street",
    "is_verified": true,
    "role": "citizen"
  }
}
```

#### PUT /citizen-profile
Update user profile.

**Request:**
```json
{
  "name": "Updated Name",
  "email": "new@email.com",
  "address": "New Address"
}
```

#### POST /citizen-service-request
Create new service request.

**Request:**
```json
{
  "service_type": "electricity",
  "category": "New Connection",
  "description": "Request for new electricity connection",
  "documents": ["doc1.pdf"],
  "kiosk_id": "KIOSK-001",
  "priority": 3
}
```

**Response:**
```json
{
  "success": true,
  "message": "Service request created successfully",
  "ticket_id": "SUV-08120930-A1B2",
  "request": { ... }
}
```

#### GET /citizen-service-request
List user's service requests.

**Query Parameters:**
- `status`: Filter by status
- `service_type`: Filter by service type
- `limit`: Number of results (default: 50)
- `offset`: Pagination offset

#### POST /citizen-complaint
Register a new complaint.

**Request:**
```json
{
  "service_type": "water",
  "category": "Low Pressure",
  "description": "Water pressure very low since morning",
  "location": "Sector 15, Block A",
  "documents": [],
  "priority": 2
}
```

#### GET /citizen-complaint
List user's complaints.

#### GET /citizen-status
Get status of ticket by ID or phone.

**Query Parameters:**
- `ticket_id`: Ticket ID (e.g., SUV-08120930-A1B2)
- `phone`: Mobile number for bulk lookup

**Response:**
```json
{
  "success": true,
  "type": "complaint",
  "ticket": {
    "ticket_id": "SUV-08120930-A1B2",
    "status": "in_progress",
    "admin_remarks": "Technician dispatched"
  },
  "timeline": [
    { "status": "submitted", "label": "Submitted", "completed": true },
    { "status": "under_review", "label": "Under Review", "completed": true },
    { "status": "in_progress", "label": "In Progress", "current": true },
    { "status": "completed", "label": "Completed", "completed": false }
  ]
}
```

---

### Billing & Payments Module

#### GET /billing-bills
Get outstanding bills.

**Response:**
```json
{
  "success": true,
  "bills": [
    {
      "id": "uuid",
      "bill_number": "ELE202602000001",
      "service_type": "electricity",
      "amount": "1250.00",
      "due_date": "2026-02-28",
      "is_paid": false
    }
  ],
  "summary": {
    "total_bills": 3,
    "unpaid_count": 2,
    "total_outstanding": "2500.00",
    "grand_total": "2550.00"
  }
}
```

#### POST /billing-pay
Process bill payment.

**Request:**
```json
{
  "bill_id": "uuid",
  "payment_method": "upi",
  "kiosk_id": "KIOSK-001"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Payment successful",
  "payment": {
    "transaction_id": "TXN20260208120930ABC123",
    "amount": 1250.00,
    "status": "completed"
  },
  "receipt": {
    "receipt_number": "RCP20260208123456"
  }
}
```

#### GET /billing-receipt
Get receipt by transaction ID.

---

### Admin Module

#### GET /admin-kiosk-usage
Get kiosk usage statistics (Admin only).

**Response:**
```json
{
  "success": true,
  "overview": {
    "total_sessions": 150,
    "active_sessions": 12,
    "service_requests": 45,
    "complaints": 23,
    "successful_payments": 67
  },
  "kiosk_breakdown": [
    { "kiosk_id": "KIOSK-001", "sessions": 50, "active": 3 }
  ],
  "daily_sessions": [
    { "date": "2026-02-07", "count": 25 }
  ]
}
```

#### GET /admin-complaints
List all complaints and service requests.

#### PUT /admin-complaints
Update ticket status.

**Request:**
```json
{
  "ticket_id": "SUV-08120930-A1B2",
  "type": "complaint",
  "status": "in_progress",
  "admin_remarks": "Technician assigned",
  "priority": 1
}
```

#### GET /admin-reports
Generate reports.

**Query Parameters:**
- `type`: 'summary' | 'service' | 'kiosk' | 'audit' | 'all'
- `start_date`: ISO date string
- `end_date`: ISO date string

---

## Security Features

### Row Level Security (RLS)

All tables have RLS policies ensuring:
- Citizens can only access their own data
- Admins can view all data
- No privilege escalation is possible

### Security Functions

```sql
-- Check user role without RLS recursion
public.has_role(user_id, role) → boolean
public.is_admin(user_id) → boolean
public.is_citizen(user_id) → boolean
```

### Audit Logging

All sensitive operations are logged to `audit_logs` table for DPDP Act compliance.

---

## Error Handling

All endpoints return consistent error format:

```json
{
  "success": false,
  "error": "Error message description"
}
```

HTTP Status Codes:
- `200`: Success
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `403`: Forbidden
- `404`: Not Found
- `405`: Method Not Allowed
- `429`: Too Many Requests
- `500`: Internal Server Error

---

## Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# The API is automatically deployed via Lovable Cloud
```

---

## Postman Collection

Import the following curl commands to test the API:

```bash
# Request OTP
curl -X POST \
  'https://hhnitxtwvlralyzsgppi.supabase.co/functions/v1/auth-login' \
  -H 'Content-Type: application/json' \
  -d '{"phone": "9876543210", "kiosk_id": "KIOSK-001"}'

# Verify OTP
curl -X POST \
  'https://hhnitxtwvlralyzsgppi.supabase.co/functions/v1/auth-verify-otp' \
  -H 'Content-Type: application/json' \
  -d '{"phone": "9876543210", "otp": "123456"}'

# Get Profile (authenticated)
curl -X GET \
  'https://hhnitxtwvlralyzsgppi.supabase.co/functions/v1/citizen-profile' \
  -H 'Authorization: Bearer <your-jwt-token>'

# Create Service Request
curl -X POST \
  'https://hhnitxtwvlralyzsgppi.supabase.co/functions/v1/citizen-service-request' \
  -H 'Authorization: Bearer <your-jwt-token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "service_type": "electricity",
    "category": "New Connection",
    "description": "Need new connection for residential property"
  }'
```

---

## Compliance

### DPDP Act 2023

- Personal data is encrypted at rest
- Aadhaar numbers are hashed (not stored in plain text)
- Audit logging for all data access
- Data minimization principles followed

### C-DAC SUVIDHA Guidelines

- ✅ JWT-based authentication
- ✅ Role-based access control
- ✅ Modular API architecture
- ✅ Comprehensive audit logging
- ✅ Mock payment gateway support
- ✅ Digital receipt generation
- ✅ Multi-service support (Electricity, Gas, Water, Waste)

---

## Contact

For hackathon evaluation support, refer to the source code structure in:
- `supabase/functions/` - Edge Functions
- `src/lib/api.ts` - API Client
- `src/lib/hooks.ts` - React Query Hooks
