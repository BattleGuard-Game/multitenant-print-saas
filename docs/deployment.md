# Multi-Tenant Print SaaS - Deployment Guide

## Overview

This document provides comprehensive deployment instructions for the Multi-Tenant Print SaaS platform, including local development setup, staging deployment, and production deployment.

---

## 🛠️ Prerequisites

### Local Development
- Node.js 18.x or later
- npm 9.x or later
- Git 2.30+
- Wrangler CLI
- Python 3.8+ (for agent scripts)

### Production Requirements

#### Cloudflare Account
- [Sign up](https://dash.cloudflare.com/) for Cloudflare account
- Create a new application
- Get API token with:
  - Zone:Read
  - Zone:Write
  - Account:Read

#### Domain Setup
- Register domain (e.g., `print.saas`)
- Point DNS to Cloudflare nameservers
- Configure:
  - A record for apex domain
  - CNAME for `www`
  - Wildcard `*.domain.com` for shop subdomains

#### Database Setup
- Cloudflare D1 database
- Run migrations on first deploy

---

## 🚀 Local Development Setup

### 1. Clone Repository
```bash
git clone https://github.com/your-org/print-saas.git
cd print-saas
```

### 2. Install Dependencies
```bash
npm install
cd apps/frontend
npm install
cd ../../apps/backend
npm install
```

### 3. Environment Configuration
Create `.env.local` in root:
```bash
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx

# Cloudflare
CLOUDFLARE_API_TOKEN=cf_token_xxx
CF_ACCOUNT_ID=account_id
CF_ZONE_ID=zone_id
DATABASE_ID=d1_db_id

# Razorpay
RAZORPAY_WEBHOOK_SECRET=webhook_secret_xxx

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
APP_SECRET=super_secret_key

# Database connection string
DATABASE_URL=file:./dev.db
```

### 4. Run Database Migrations
```bash
# Install Wrangler if not installed
npm install -g wrangler

# Login to Cloudflare
wrangler login

# Run migrations
cd apps/backend
wrangler d1 execute <database_name> --local < migrations/001_initial.sql
```

### 5. Start Development Servers
```bash
# Terminal 1: Frontend
npm run dev:frontend
# http://localhost:3000

# Terminal 2: Backend
npm run dev:backend
# http://localhost:8787

# Terminal 3: Agent (test mode)
npm run dev:agent
```

---

## 📁 Project Structure

```
print-saas/
├── apps/
│   ├── frontend/          # Next.js application
│   │   ├── app/           # App Router pages
│   │   ├── components/    # React components
│   │   ├── lib/           # Frontend utilities
│   │   └── public/        # Static assets
│   │
│   ├── backend/           # Cloudflare Workers
│   │   ├── src/           # Worker source code
│   │   ├── migrations/    # SQL migrations
│   │   ├── wrangler.toml  # Worker config
│   │   └── functions/     # API routes
│   │
│   └── agent/             # Windows Agent
│       ├── src/           # Agent source
│       ├── build/         # Compiled binaries
│       ├── scripts/       # Install scripts
│       └── config.json    # Default config
│
├── packages/              # Shared code
│   ├── ui/               # Shared React components
│   ├── auth/             # Clerk utilities
│   └── utils/            # Shared utilities
│
├── docs/                  # Documentation
│
├── .env.example           # Example environment
├── package.json
└── README.md
```

---

## 🚀 Staging Deployment

### 1. Create Staging Environment
```bash
# Create a new Wrangler environment
cd apps/backend
wrangler secret put STAGING_CLERK_SECRET_KEY
wrangler secret put STAGING_RAZORPAY_KEY_ID
```

### 2. Deploy Worker to Staging
```bash
# Deploy to staging
wrangler deploy --env staging

# Verify deployment
wrangler tail --env staging
```

### 3. Deploy Frontend to Staging
```bash
cd apps/frontend
VERCEL_PROJECT_ID=your-staging-project-id
NEXT_PUBLIC_ENV=staging
npm run build
vercel --prod --confirm
```

### 4. Database Migrations (Staging)
```bash
# Run migrations on staging database
wrangler d1 execute <staging_db_name> --remote < migrations/001_initial.sql
```

### 5. Configure Staging Variables
Create `wrangler.toml`:
```toml
name = "print-saas-backend-staging"
type = "javascript"
account_id = "your_account_id"
workers_dev = true
routing = { custom_urls = ["staging-api.print.saas"] }

[vars]
ENVIRONMENT = "staging"
CLERK_PUBLISHABLE_KEY = "pk_test_xxx"

[secrets]
CLERK_SECRET_KEY = "staging_secret"
RAZORPAY_KEY_ID = "staging_key"
```

---

## 🏭 Production Deployment

### 1. Cloudflare Workers Deployment
```bash
cd apps/backend

# Preview deployment
wrangler dev --remote

# Deploy to production
wrangler deploy --prod

# Verify
curl https://api.print.saas/shops
```

**wrangler.toml for production:**
```toml
name = "print-saas-backend"
type = "javascript"
account_id = "your_account_id"
workers_dev = false
route = "api.print.saas/*"
zone_id = "your_zone_id"

[vars]
ENVIRONMENT = "production"
CLERK_PUBLISHABLE_KEY = "pk_live_xxx"
DATABASE_ID = "d1_production_db_id"
RAZORPAY_WEBHOOK_SECRET = "production_webhook_secret"

[secrets]
CLERK_SECRET_KEY
RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
APP_SECRET
```

### 2. Frontend Deployment
Using Vercel CLI:
```bash
cd apps/frontend

# Set production environment variables
npx vercel env add NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY <production_value>
npx vercel env add CLERK_SECRET_KEY <production_value>
npx vercel env add NEXT_PUBLIC_APP_URL <production_url>

# Deploy
npx vercel --prod --confirm
```

### 3. Database Setup (Production)
```bash
# Create production D1 database
wrangler d1 create print-saas-db

# Run all migrations
wrangler d1 execute <db_name> --remote < migrations/001_initial.sql
wrangler d1 execute <db_name> --remote < migrations/002_add_indexes.sql
wrangler d1 execute <db_name> --remote < migrations/003_crm_enhancements.sql
```

### 4. Domain Configuration
In Cloudflare Dashboard:

**DNS Records:**
| Type | Name | Content | TTL |
|------|------|---------|-----|
| CNAME | www | cname.vercel-dns.com | Auto |
| CNAME | api | your-worker.subdomain.workers.dev | Auto |
| A | @ | Your Vercel IP | Auto |
| CNAME | *. | your-worker.subdomain.workers.dev | Auto |

**SSL/TLS Settings:**
- SSL: Full (strict)
- Always Use HTTPS: On
- Auto Minify: On (JS, CSS, HTML)
- Brotli: On

### 5. Tunnel Setup (for Shop Agents)
```bash
# Install cloudflared
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o /usr/local/bin/cloudflared
chmod +x /usr/local/bin/cloudflared

# Authenticate tunnel
cloudflared tunnel login

# Create tunnel for shops
cloudflared tunnel create print-agent-tunnel

# Route tunnel to worker
cloudflared tunnel route dns print-agent-tunnel agent.print.saas
```

---

## 🔧 Environment Variables

### Required (Production)
| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `CLERK_SECRET_KEY` | Clerk secret key (secure) |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token |
| `DATABASE_ID` | D1 database identifier |
| `RAZORPAY_WEBHOOK_SECRET` | Razorpay webhook validation |
| `APP_SECRET` | Application signing secret |

### Optional
| Variable | Default | Description |
|----------|---------|-------------|
| `POLL_INTERVAL_MS` | 5000 | Agent poll frequency |
| `AUTO_DELETE_FILES` | true | Auto-delete local files |
| `LOG_LEVEL` | info | Agent logging level |
| `PRINT_TIMEOUT_MS` | 30000 | Print job timeout |

---

## 📊 Monitoring & Observability

### 1. Cloudflare Workers KV for Metrics
```sql
-- Track daily metrics
INSERT INTO metrics (date, total_shops, total_prints, total_revenue)
VALUES (DATE('now'), 42, 1248, 154200);
```

### 2. Logs
```bash
# Worker logs
wrangler tail

# Agent logs on Windows
type C:\PrintShopAgent\logs\agent.log

# Frontend logs (Vercel)
vercel logs your-domain.com
```

### 3. Error Tracking
Integrate with Sentry:
```bash
npm install @sentry/nextjs @sentry/tracing
```

```javascript
// apps/frontend/sentry.config.js
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: "YOUR_SENTRY_DSN",
  tracesSampleRate: 0.1,
});
```

### 4. Health Checks
```bash
# Worker health
curl https://api.print.saas/_internal/health

# Database health
wrangler d1 execute <db_name> --remote "SELECT 1 as health"

# Agent health (per shop)
curl https://api.print.saas/agent/api/health -H "X-Tunnel-Token: $TOKEN"
```

---

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow
`.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
      - run: npm run test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install Wrangler
        run: npm install -g wrangler
      
      - name: Authenticate with Cloudflare
        run: wrangler login --token ${{ secrets.CF_API_TOKEN }}
      
      - name: Deploy Worker
        run: |
          cd apps/backend
          wrangler deploy --prod
      
      - name: Deploy Frontend
        env:
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
        run: |
          cd apps/frontend
          npx vercel --prod --token $VERCEL_TOKEN --confirm
```

---

## 🔐 Security Checklist

### Before Production Launch

#### SSL/TLS
- [ ] SSL certificate installed (Cloudflare Origin CA)
- [ ] HTTPS enforced
- [ ] HSTS header set

#### Authentication
- [ ] Clerk domain verified
- [ ] OAuth providers configured
- [ ] Role-based access control tested

#### Data Protection
- [ ] Database backups enabled
- [ ] PII data encrypted at rest
- [ ] GDPR compliance verified

#### Firewall Rules
```bash
# Block non-Cloudflare traffic
cloudflare access policy create --zone $ZONE_ID \
  --name "Restrict to Cloudflare" \
  --preferences '{
    "id": "cloudflare_only",
    "status": "active",
    "decision_points": ["http.request.ip.src"],
    "decision_point_data": {
      "cloudflare_only": true
    }
  }'
```

#### Rate Limiting
```toml
# wrangler.toml
[[kv_namespaces]]
binding = "RATE_LIMITS"
id = "rate_limits_namespace_id"
```

---

## 📈 Scaling Strategy

### Traffic Patterns
- **Peak:** 9AM-11AM, 2PM-4PM (student rush hours)
- **Average:** 50 RPM
- **Peak:** 500 RPM

### Cloudflare Configuration
- **Workers:** Use Unlimited plan
- **D1:** Automatic scaling
- **Pages:** CDN cached
- **Tunnel:** Multiple instances per region

### Database Connection Pool
```typescript
// apps/backend/src/lib/db.ts
import { createConnection } from '@cloudflare/d1'

export const db = createConnection({
  pool: {
    min: 5,
    max: 20,
    acquireTimeoutMillis: 30000
  }
})
```

### Caching Strategy
```typescript
// Cache shop info for 5 minutes
const shopInfo = await cache.get(`shop:${shopId}`, async () => {
  return await db.query('SELECT * FROM shops WHERE id = ?', [shopId])
}, { expirationTtl: 300 })
```

---

## 🚨 Troubleshooting Guide

### Deployment Fails

**Error: `wrangler deploy failed`**
1. Check `wrangler.toml` configuration
2. Verify `account_id` and `name`
3. Check credentials: `wrangler whoami`

**Error: `Database migration failed`**
1. Verify database ID
2. Check SQL syntax
3. Run migrations manually

### Worker Returns 500 Errors

```bash
# Check worker logs
wrangler tail --env production

# Test specific endpoint
curl -X POST https://api.print.saas/dashboard/api/orders \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN"
```

### Database Issues

```bash
# Check database status
wrangler d1 inspect <db_name>

# List tables
wrangler d1 execute <db_name> --remote "SELECT name FROM sqlite_master WHERE type='table';"

# Backup database
wrangler d1 export <db_name> > backup.sql
```

### Agent Connection Issues

From Windows Agent:
```cmd
# Check tunnel status
cloudflared tunnel list

# Check network
ping api.print.saas

# View agent logs
type C:\PrintShopAgent\logs\agent.log | findstr ERROR
```

---

## 📊 Post-Deployment Verification

### Check 1: Worker Endpoint
```bash
curl https://api.print.saas/_internal/health
# Expected: {"status":"ok"}
```

### Check 2: Frontend Loads
```bash
curl -I https://print.saas
# Expected: HTTP 200
```

### Check 3: Subdomain Routing
```bash
# Should show customer app
curl https://test-shop.print.saas/api/info
# Expected: {"success":true,...}
```

### Check 4: Database Connection
```bash
wrangler d1 execute <db_name> --remote "SELECT COUNT(*) FROM shops;"
# Should return count, not error
```

### Check 5: Agent WebSocket
```bash
wscat -c wss://agent.print.saas/agent/1
# Should connect and respond to ping
```

---

## 📞 Support Channels

### Deployment Assistance
- **Documentation:** docs.print.saas/deployment
- **Status Page:** status.print.saas
- **SLA:** 99.9% uptime guarantee

### Emergency Contacts
- **Production Outage:** ops@print.saas (24/7)
- **Security Issue:** security@print.saas (PGP: ABC123...)
- **General Support:** support@print.saas

---

## 🎯 Next Steps After Deployment

1. **DNS Verification**
   - Verify all subdomains resolve
   - Test HTTPS certificate

2. **Create Admin User**
   - Sign up as SUPER_ADMIN
   - Create first shop

3. **Test End-to-End Flow**
   - Create test shop
   - Download and test agent
   - Submit test print job

4. **Configure Monitoring**
   - Set up uptime monitoring
   - Configure alerts

5. **Share with Beta Users**
   - Invite first shop owners
   - Gather feedback

---

## 📝 Changelog

### v1.0.0 (Initial Production)
- Multi-tenant architecture
- Cloudflare Workers backend
- Next.js frontend
- Windows Agent v1.0
- Razorpay integration
- D1 database