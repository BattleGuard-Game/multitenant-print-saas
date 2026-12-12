# Multi-Tenant Print SaaS - API Reference

## Overview

This document describes all API endpoints for the Multi-Tenant Print SaaS platform, including authentication, request/response formats, and error handling.

---

## 🔐 Authentication

### Clerk Authentication
Most endpoints require Clerk session token. Extract from `Authorization` header:
```
Authorization: Bearer <clerk_jwt_token>
```

### Role Detection
After Clerk verification, roles are determined by user metadata:
- `SUPER_ADMIN`: Has access to all admin routes
- `SHOP_OWNER`: Has access to shop-specific routes
- `CUSTOMER`: Session/phone tracking only

```typescript
type UserRole = 'SUPER_ADMIN' | 'SHOP_OWNER' | 'CUSTOMER'
```

---

## 👑 Super Admin API (`/_internal/admin/*`)

### 1. List All Shops
**Endpoint:** `GET /_internal/admin/shops`
**Auth:** Clerk (SUPER_ADMIN required)
**Description:** Retrieve all registered shops with metadata.

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "owner_clerk_id": "user_abc123",
      "name": "QuickPrint Shop",
      "slug": "quickprint",
      "bw_price": 2.0,
      "color_price": 10.0,
      "razorpay_key_id": "rzp_test_xxx",
      "is_online": true,
      "status": "active",
      "created_at": "2024-01-15T10:00:00Z",
      "total_prints_30d": 124,
      "tunnel_last_seen": "2024-01-20T14:30:00Z"
    }
  ]
}
```

### 2. Create New Shop
**Endpoint:** `POST /_internal/admin/shops`
**Auth:** Clerk (SUPER_ADMIN required)
**Body:**
```json
{
  "owner_clerk_id": "user_abc123",
  "name": "New Print Shop",
  "bw_price": 2.0,
  "color_price": 10.0
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 42,
    "owner_clerk_id": "user_abc123",
    "name": "New Print Shop",
    "slug": "newprint-shop",
    "bw_price": 2.0,
    "color_price": 10.0,
    "razorpay_key_id": null,
    "is_online": false,
    "status": "pending",
    "qr_code_url": "https://api.domain.com/qr/newprint-shop",
    "subdomain": "newprint-shop.domain.com"
  }
}
```

### 3. Toggle Shop Status
**Endpoint:** `PUT /_internal/admin/shops/:id/status`
**Auth:** Clerk (SUPER_ADMIN required)
**Body:**
```json
{
  "status": "suspended"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 42,
    "status": "suspended"
  }
}
```

### 4. Broadcast Announcement
**Endpoint:** `POST /_internal/admin/announcements`
**Auth:** Clerk (SUPER_ADMIN required)
**Body:**
```json
{
  "title": "Server Maintenance",
  "message": "Scheduled maintenance on Jan 25, 2AM-4AM IST",
  "shops": ["all"]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "sent_to": 42,
    "timestamp": "2024-01-20T10:00:00Z"
  }
}
```

### 5. Get Analytics
**Endpoint:** `GET /_internal/admin/analytics`
**Auth:** Clerk (SUPER_ADMIN required)
**Query Params:** `days` (default: 30)

**Response:**
```json
{
  "success": true,
  "data": {
    "total_shops": 42,
    "active_shops": 38,
    "total_prints_today": 1248,
    "total_revenue_today": 154200,
    "online_rate": 0.94,
    "avg_print_time_minutes": 1.8,
    "top_shops": [
      {"slug": "quickprint", "prints_30d": 245},
      {"slug": "copycenter", "prints_30d": 198}
    ]
  }
}
```

---

## 🏪 Shop Owner API (`/dashboard/api/*`)

### 1. Get Shop Configuration
**Endpoint:** `GET /dashboard/api/shop`
**Auth:** Clerk (SHOP_OWNER)
**Headers:** `X-User-Id: <clerk_user_id>`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "QuickPrint Shop",
    "slug": "quickprint",
    "bw_price": 2.0,
    "color_price": 10.0,
    "razorpay_key_id": "rzp_test_xxx",
    "razorpay_secret": null,
    "is_online": true,
    "tunnel_token": "tunnel_xyz789",
    "agent_zip_url": "https://api.domain.com/download/agent/quickprint.zip"
  }
}
```

### 2. Update Shop Pricing
**Endpoint:** `PUT /dashboard/api/shop/settings`
**Auth:** Clerk (SHOP_OWNER)
**Body:**
```json
{
  "bw_price": 2.5,
  "color_price": 12.0,
  "razorpay_key_id": "rzp_live_xxx",
  "razorpay_secret": "secret_xxx"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "bw_price": 2.5,
    "color_price": 12.0,
    "razorpay_key_id": "rzp_live_xxx"
  }
}
```

### 3. Get Pending Cash Orders
**Endpoint:** `GET /dashboard/api/orders/pending-cash`
**Auth:** Clerk (SHOP_OWNER)
**Headers:** `X-User-Id: <clerk_user_id>`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1245,
      "customer_name": "Priya Sharma",
      "page_count": 8,
      "copies": 2,
      "color_mode": "bw",
      "total_amount": 40,
      "pickup_pin": "A7K2",
      "created_at": "2024-01-20T10:30:00Z"
    }
  ]
}
```

### 4. Approve Cash Order
**Endpoint:** `POST /dashboard/api/orders/:id/approve`
**Auth:** Clerk (SHOP_OWNER)
**Headers:** `X-User-Id: <clerk_user_id>`

**Response:**
```json
{
  "success": true,
  "data": {
    "order_id": 1245,
    "status": "approved",
    "message": "Order sent to print agent"
  }
}
```

### 5. Get Active Print Queue
**Endpoint:** `GET /dashboard/api/orders/queue`
**Auth:** Clerk (SHOP_OWNER)
**Headers:** `X-User-Id: <clerk_user_id>`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1245,
      "file_name": "document.pdf",
      "page_count": 8,
      "copies": 2,
      "color_mode": "bw",
      "total_amount": 40,
      "pickup_pin": "A7K2",
      "print_status": "completed",
      "completed_at": "2024-01-20T10:32:00Z"
    }
  ]
}
```

---

## 👥 Customer API (`/:shopSlug/api/*`)

### 1. Get Shop Public Info
**Endpoint:** `GET /:shopSlug/api/info`
**Auth:** None (public route)

**Response:**
```json
{
  "success": true,
  "data": {
    "name": "QuickPrint Shop",
    "bw_price": 2.0,
    "color_price": 10.0,
    "razorpay_enabled": true,
    "is_online": true
  }
}
```

### 2. Submit Print Order
**Endpoint:** `POST /:shopSlug/api/orders`
**Auth:** None
**Headers:**
- `Content-Type: multipart/form-data`
- `X-Customer-Phone`: Optional phone for tracking
- `X-Customer-Name`: Optional name

**Form Data:**
```typescript
{
  file: File,        // PDF/JPG/PNG/DOCX (max 50MB)
  page_count: number,
  copies: number,
  color_mode: 'bw' | 'color',
  payment_method: 'RAZORPAY' | 'CASH',
  customer_name?: string,
  customer_phone?: string
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "order_id": "ord_1245",
    "estimated_total": 40,
    "payment_url": "https://api.domain.com/razorpay/checkout/ord_1245",
    "pickup_pin": "A7K2",
    "status": "pending_payment"
  }
}
```

### 3. Upload File (Pre-signed URL)
**Endpoint:** `POST /:shopSlug/api/upload-url`
**Auth:** None
**Body:**
```json
{
  "filename": "document.pdf",
  "content_type": "application/pdf"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "upload_url": "https://upload.cloudflare.com/signed-url",
    "file_key": "uploads/shop_1/document_abc123.pdf",
    "expires_at": "2024-01-20T10:35:00Z"
  }
}
```

### 4. Get Order Status
**Endpoint:** `GET /:shopSlug/api/orders/:orderId`
**Auth:** None (but requires pickup PIN for sensitive data)
**Query Params:** `pickup_pin` (for customer to verify)

**Response:**
```json
{
  "success": true,
  "data": {
    "order_id": "ord_1245",
    "status": "completed",
    "pickup_pin": "A7K2",
    "print_status": "completed",
    "payment_status": "paid",
    "completed_at": "2024-01-20T10:32:00Z"
  }
}
```

---

## 🖥️ Windows Agent API (`/agent/api/*`)

### Webhook Endpoints
These endpoints are called by the Windows agent via Cloudflare Tunnel.

### 1. Agent Heartbeat
**Endpoint:** `POST /agent/api/heartbeat`
**Auth:** Tunnel token in header
**Headers:** `X-Tunnel-Token: <shop_tunnel_token>`

**Body:**
```json
{
  "shop_id": 1,
  "timestamp": "2024-01-20T10:30:00Z",
  "status": "online",
  "printer_status": "ready"
}
```

**Response:**
```json
{
  "success": true,
  "status": "ack"
}
```

### 2. Report Print Status
**Endpoint:** `POST /agent/api/orders/:orderId/status`
**Auth:** Tunnel token in header
**Headers:** `X-Tunnel-Token: <shop_tunnel_token>`

**Body:**
```json
{
  "order_id": 1245,
  "status": "printing_started",
  "timestamp": "2024-01-20T10:31:00Z"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "order_id": 1245,
    "status": "printing_started"
  }
}
```

### 3. Get Pending Orders
**Endpoint:** `GET /agent/api/orders/pending`
**Auth:** Tunnel token in header
**Headers:** `X-Tunnel-Token: <shop_tunnel_token>`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1245,
      "file_download_url": "https://signed-url-5min-expiry.com/file.pdf",
      "page_count": 8,
      "copies": 2,
      "color_mode": "bw",
      "total_amount": 40,
      "pickup_pin": "A7K2",
      "customer_name": "Priya Sharma"
    }
  ]
}
```

### 4. Delete Local File
**Endpoint:** `POST /agent/api/orders/:orderId/complete`
**Auth:** Tunnel token in header
**Headers:** `X-Tunnel-Token: <shop_tunnel_token>`

**Body:**
```json
{
  "order_id": 1245,
  "timestamp": "2024-01-20T10:32:00Z"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "order_id": 1245,
    "status": "completed"
  }
}
```

---

## ✉️ OTP / Email Verification API (Resend)

All endpoints are public. No authentication required.

### 1. Request OTP Email
**Endpoint:** `POST /:shopSlug/api/auth/request-otp`

**Headers:**
- `Content-Type: application/json`

**Body:**
```json
{
  "email": "customer@example.com",
  "purpose": "order_verification" | "account_signup" | "password_reset"
}
```

**Response:**
```json
{
  "success": true,
  "message": "OTP sent to your email. Check spam folder if not received."
}
```

**Rate Limit:** 5 requests per hour per email

### 2. Verify OTP
**Endpoint:** `POST /:shopSlug/api/auth/verify-otp`

**Headers:**
- `Content-Type: application/json`

**Body:**
```json
{
  "email": "customer@example.com",
  "otp": "123456",
  "purpose": "order_verification"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "verified": true,
    "token": "otp_token_temporary_for_session"
  }
}
```

**Error Response (Invalid OTP):**
```json
{
  "success": false,
  "error": {
    "code": "INVALID_OTP",
    "message": "Invalid or expired OTP"
  }
}
```

### 3. Resend OTP
**Endpoint:** `POST /:shopSlug/api/auth/resend-otp`

**Headers:**
- `Content-Type: application/json`

**Body:**
```json
{
  "email": "customer@example.com",
  "purpose": "order_verification"
}
```

**Response:**
```json
{
  "success": true,
  "message": "New OTP sent. Please check your email."
}
```

### OTP Flow:
```
Customer requests print order → System sends OTP email → 
Customer enters OTP → System verifies and marks order as verified →
Print job proceeds to queue → Agent picks up job
```

---

## 💳 Razorpay Webhook

### Payment Notification
**Endpoint:** `POST /webhooks/razorpay`

**Headers:**
- `X-Razorpay-Signature`: HMAC signature
- `Content-Type: application/json`

**Body:**
```json
{
  "event": "payment.captured",
  "payload": {
    "payment": {
      "id": "pay_xxx",
      "order_id": "ord_1245",
      "amount": 4000,
      "status": "captured"
    }
  }
}
```

**Response:**
```json
{
  "success": true,
  "verified": true
}
```

---

## 🔄 WebSocket API

### Order Status Stream
**Endpoint:** `wss://ws.domain.com/orders/:shopId`

**Subscribe Message:**
```json
{
  "type": "subscribe",
  "shop_id": 1
}
```

**Update Message:**
```json
{
  "type": "order_update",
  "order_id": 1245,
  "status": "approved",
  "print_status": "approved"
}
```

### Customer Status Stream:
**Endpoint:** `wss://ws.domain.com/customer/:orderId`

**Subscribe Message:**
```json
{
  "type": "subscribe",
  "order_id": "ord_1245",
  "pickup_pin": "A7K2"
}
```

---

## 📁 File Download (Signed URLs)

### Temporary File Access
Files are served via short-lived signed URLs (5-minute expiry).

**URL Pattern:**
```
GET https://cdn.cloudflare.com/temp/{fileUuid}?signature={hmac}&expiry={timestamp}
```

### Security Features:
- URLs expire after 5 minutes
- Single-use (valid for one download)
- Authenticated via HMAC signature

---

## 🎯 Error Responses

All errors follow this format:
```json
{
  "success": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Page count must be a positive integer",
    "details": {
      "field": "page_count",
      "value": -5
    }
  }
}
```

### Common Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| `UNAUTHORIZED` | 401 | Invalid or missing auth token |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `INVALID_INPUT` | 400 | Validation error |
| `INVALID_OTP` | 400 | Invalid or expired OTP |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |

---

## 🧪 Testing Endpoints

### Sandbox Endpoints (for testing)
Some endpoints have sandbox mode for testing without real payments or printing.

**Enable Test Mode:**
```
X-Test-Mode: true
```

---

## 📚 Rate Limits

| Endpoint Category | Limit | Window |
|-------------------|-------|--------|
| Upload | 10 | minute |
| Orders | 60 | minute |
| Status Check | 120 | minute |
| Admin | 30 | minute |
| OTP Request | 5 | hour |
| OTP Verification | 10 | minute |
| Resend OTP | 3 | hour |

Rate limit headers are included in responses:
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59
X-RateLimit-Reset: 1640000000
```

---

## 📞 Support

For API issues:
- **Email:** api-support@print.saas
- **Status Page:** status.print.saas
- **Docs:** docs.print.saas/api