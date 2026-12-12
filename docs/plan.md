# Multi-Tenant Print SaaS - Master Blueprint

## Executive Summary
A multi-tenant SaaS web application for instant print & photocopy shops with a local Windows print-agent architecture. Built on edge-native Cloudflare stack with dynamic Razorpay integration.

---

## 🎯 Vision Statement
Enable local print shops to operate as digital-first businesses by providing instant online ordering, secure file handling, and automated printing workflows—all without the need for permanent server infrastructure.

---

## 🏗️ Architecture Overview

### System Diagram
```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLOUD                                    │
├─────────────────────────────────────────────────────────────────────┤
│  Cloudflare Workers (Edge)  ◄──┐                                  │
│  - API Gateway                 │  WebSocket (Orders)              │
│  - Auth Proxy                  │  - Order Status Updates           │
│  - Order Router                │  - Print Job Queue                │
│                                  │                                  │
│  Cloudflare D1 (SQLite @ Edge)  │                                  │
│  - Shops Table                  │                                  │
│  - Orders Table                 │                                  │
│  - CRM Logs Table               │                                  │
│                                  │                                  │
│  Cloudflare Tunnel (cloudflared)                                 │
│  - Secure outbound connection from Windows PC                │
│  - No inbound firewall rules needed                         │
│  - Token-based authentication                                  │
└───────────────────────────────┬──────────────────────────────────┘
                                │
                                │ TLS-secured API & WebSockets
                                │
┌───────────────────────────────▼──────────────────────────────────┐
│                        LOCAL WINDOW                         │
├─────────────────────────────────────────────────────────────────────┤
│  Windows Print Agent (print-agent.exe)                        │
│  - Receives print jobs via WebSocket                          │
│  - Downloads files via signed URLs (5-min expiry)            │
│  - Prints using SumatraPDF (silent mode) or Windows Spooler  │
│  - Reports status back to Workers                            │
│  - Auto-deletes local files after printing                   │
│  - Runs via Task Scheduler (autostart)                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🧩 Tech Stack

### Frontend
| Layer | Technology | Version |
|-------|------------|---------|
| Framework | Next.js | 14.x |
| UI Library | React | 18.x |
| Styling | Tailwind CSS | 3.x |
| Icons | Heroicons / Lucide | latest |
| State | React Query / Zustand | latest |
| Auth | Clerk | 5.x |

### Backend
| Layer | Technology | Details |
|-------|------------|---------|
| Runtime | Cloudflare Workers | Edge-native |
| Framework | Hono.js OR Itty-Router | Lightweight |
| Database | Cloudflare D1 | SQLite @ Edge |
| Storage | Memory-only buffers | Zero persistence |
| File Transfer | Cloudflare Tunnel | Outbound only |
| Realtime | WebSocket (Hono WS) | Order status |
| Payments | Razorpay | Dynamic per-shop |

### Authentication
| Provider | Usage |
|----------|-------|
| Clerk | Multi-tenant auth with roles |
| Roles | `SUPER_ADMIN`, `SHOP_OWNER` |
| Customers | Session/phone tracking (no login) |

### DevOps
| Tool | Purpose |
|------|---------|
| Cloudflare Pages | Frontend hosting |
| Wrangler | Worker deployment |
| Git | Version control |
| CI/CD | GitHub Actions |

---

## 📊 Database Schema

### Table 1: `shops`
Stores shop configuration and settings.

```sql
CREATE TABLE shops (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  owner_clerk_id TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  bw_price REAL DEFAULT 2.0,
  color_price REAL DEFAULT 10.0,
  razorpay_key_id TEXT,
  razorpay_secret TEXT,
  tunnel_token TEXT,
  is_online BOOLEAN DEFAULT 0,
  status TEXT DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_shops_slug ON shops(slug);
CREATE INDEX idx_shops_status ON shops(status);
CREATE INDEX idx_shops_owner ON shops(owner_clerk_id);
```

### Table 2: `orders`
Tracks every print job lifecycle.

```sql
CREATE TABLE orders (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  shop_id INTEGER REFERENCES shops(id) ON DELETE CASCADE,
  customer_name TEXT,
  customer_phone TEXT,
  pickup_pin TEXT,
  file_name TEXT,
  page_count INTEGER,
  copies INTEGER,
  color_mode TEXT, -- 'bw' or 'color'
  total_amount REAL,
  payment_method TEXT, -- 'RAZORPAY' or 'CASH'
  payment_status TEXT DEFAULT 'PENDING', -- 'PENDING', 'PAID', 'FAILED'
  print_status TEXT DEFAULT 'AWAITING_APPROVAL', -- 'AWAITING_APPROVAL', 'APPROVED', 'PRINTING_STARTED', 'COMPLETED', 'FAILED'
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  completed_at TIMESTAMP,
  local_file_path TEXT -- Only used by Windows agent, cleared after delete
);

-- Indexes
CREATE INDEX idx_orders_shop ON orders(shop_id);
CREATE INDEX idx_orders_status ON orders(print_status);
CREATE INDEX idx_orders_pickup ON orders(pickup_pin);
```

### Table 3: `crm_logs`
CRM and support operations for Super Admin.

```sql
CREATE TABLE crm_logs (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  shop_id INTEGER REFERENCES shops(id) ON DELETE CASCADE,
  admin_note TEXT,
  ticket_status TEXT DEFAULT 'open', -- 'open', 'in_progress', 'resolved', 'closed'
  priority TEXT DEFAULT 'medium', -- 'low', 'medium', 'high', 'urgent'
  last_active_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_crm_shop ON crm_logs(shop_id);
CREATE INDEX idx_crm_status ON crm_logs(ticket_status);
```

---

## 🔄 Core Workflows

### Workflow 1: Shop Owner Onboarding
```
1. Shop Owner signs up via Clerk
2. Selects "Shop Owner" role
3. Fills: Shop Name, Pricing (B/W & Color rates)
4. Optionally enters Razorpay credentials
5. System auto-generates:
   - Unique subdomain (e.g., "quickprint.yourdomain.com")
   - Downloadable Windows Agent ZIP
   - QR Code for customer access
6. Shop Owner downloads and installs agent
```

### Workflow 2: Customer Print Order
```
1. Customer scans QR code or visits subdomain
2. Upload PDF/Image (no login required)
3. Select options: Color/BW, Copies, Page Range
4. System calculates price
5. Choose payment: Razorpay OR Cash at Counter
6. If Cash: Order waits for shop approval
7. System shows: Live status tracker + 4-digit Pickup PIN
```

### Workflow 3: Shop Owner Authorization & Printing
```
1. Agent connects via Tunnel (online status: true)
2. Shop Owner views live order queue
3. For Cash orders: Clicks "Approve & Print"
4. Agent receives order via WebSocket
5. Downloads file from signed URL (5-min expiry)
6. Prints using SumatraPDF (silent mode)
7. Reports status: PRINTING_STARTED → COMPLETED
8. Auto-deletes local file
9. System shows customer: "Ready for Pickup"
```

### Workflow 4: Payment Flow (Razorpay)
```
1. Customer selects Razorpay
2. Dynamic checkout with shop's key_id
3. Payment verified via webhook
4. Order status: PAID
5. If agent online: Auto-print triggered
6. If agent offline: Manual approval when online
```

---

## 🛡️ Security Model

### Zero-Storage Policy
- Files NEVER stored permanently on Cloudflare
- Temporary memory buffers only during transfer
- Signed URLs expire after 5 minutes

### Authentication Layers
| Layer | Method | Scope |
|-------|--------|-------|
| Admin | Clerk Organization | Super Admin only |
| Shop Owner | Clerk Role-Based | Per-shop dashboard |
| Customer | Session/Phone ID | Order tracking only |

### File Security
- HTTPS/TLS 1.3 for all transfers
- Signed URLs with short expiry
- File type validation (PDF, JPG, PNG, DOCX)
- Max file size: 50MB
- Optional AES-256 encryption in transit

### Agent Security
- Token-based Tunnel authentication
- No inbound firewall rules
- Windows Defender compatible
- Runs under limited user context

---

## 📅 Implementation Roadmap

### Phase 1: Foundation (Weeks 1-4)
- Project setup & architecture
- Super Admin dashboard
- Shop owner onboarding
- Customer landing & upload

### Phase 2: Payment Flow (Weeks 5-8)
- Dynamic Razorpay integration
- Cash-at-counter authorization
- Print job lifecycle
- Status tracker UI

### Phase 3: Windows Agent (Weeks 9-12)
- Agent architecture
- Windows development
- Testing & debugging
- Package delivery

### Phase 4: CRM & Polish (Weeks 13-16)
- Analytics dashboard
- Shop management
- Performance tuning
- Documentation

---

## 📈 Monetization Strategy

| Plan | Price | Features |
|------|-------|----------|
| Free | ₹0/month | 100 prints/month, Basic support |
| Pro | ₹499/month | Unlimited prints, Priority support, Analytics |
| Enterprise | Custom | White-label, API access, Dedicated tunnel |

---

## 🚨 Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Tunnel Reliability | Auto-reconnect with exponential backoff |
| File Security | Signed URLs, no disk persistence |
| Print Failures | Debug mode, manual re-print option |
| Payment Fraud | Server-side Razorpay verification |
| Agent Offline | Shop owner notification, retry queue |

---

## 📊 Success Metrics

- **Month 1:** 5 test shops, 50+ print jobs
- **Month 3:** 100 active shops, 99% uptime
- **Month 6:** 500+ shops, ₹5L+ monthly revenue

---

## 📞 Support Channels

- Email: support@yourdomain.com
- WhatsApp: +91-XXXXX-XXXXX
- Knowledge Base: help.yourdomain.com