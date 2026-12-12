# Multi-Tenant Print SaaS - Monitoring & Observability Guide

## Overview

This document describes the monitoring infrastructure, alerting strategies, and observability tools used to maintain the health and performance of the Multi-Tenant Print SaaS platform.

---

## 📊 Monitoring Stack

### Tools & Services

| Component | Tool | Purpose |
|-----------|------|---------|
| Application Logs | Cloudflare Logs | Worker logs, request tracing |
| Metrics | Cloudflare D1 | Database metrics, usage statistics |
| Uptime | Cloudflare Health Checks | Endpoint monitoring |
| Alerts | PagerDuty | Incident notification |
| Dashboards | Grafana | Custom metrics visualization |
| Error Tracking | Sentry | Error aggregation |
| Performance | New Relic | APM and tracing |
| Business Metrics | Custom Dashboard | Revenue, prints, shop status |

---

## 📈 Key Metrics

### Platform Health Metrics

#### Worker Performance
```
Metric: request_duration_ms
- p50: 45ms
- p95: 120ms
- p99: 280ms

Metric: requests_per_second
- Average: 250 RPS
- Peak: 500 RPS

Metric: error_rate
- Target: < 0.1%
- Current: 0.05%
```

#### Database Metrics (D1)
```
Metric: query_duration_ms
- p50: 12ms
- p95: 45ms
- p99: 120ms

Metric: connection_pool_usage
- Target: < 80%
- Current: 45%

Metric: db_size_mb
- Total: 524 MB
- Growth: 12% MoM
```

### Business Metrics

#### Daily Metrics
```
Metric: active_shops
- Current: 42
- Target: > 40

Metric: total_prints_today
- Current: 1,248
- Target: > 1,000

Metric: online_agents
- Rate: 94%
- Target: > 90%

Metric: revenue_today
- Current: ₹1,54,200
```

#### Customer Metrics
```
Metric: customer_retention_30d
- Current: 87%

Metric: avg_session_duration
- Current: 3.2 minutes

Metric: conversion_rate
- Upload to Order: 92%
- Order to Pickup: 98%
```

---

## 🚨 Alerting Rules

### Critical Alerts (P0 - Page Immediately)

| Alert | Threshold | Description |
|-------|-----------|-------------|
| API Unavailable | > 1 request | Platform is down |
| D1 Latency | > 500ms | Database is slow |
| Agent Offline | > 2 hours | Shop offline |
| Payment Success Rate | < 95% | Payment issues |

### High Priority Alerts (P1 - Within 15 min)

| Alert | Threshold | Description |
|-------|-----------|-------------|
| Error Rate | > 1% | High error rate |
| Agent Offline | > 30 min | Shop needs attention |
| Revenue Drop | > 25% | Anomaly detected |
| Tunnel Failures | > 10 | Connection issues |

### Medium Priority Alerts (P2 - Within 1 hour)

| Alert | Threshold | Description |
|-------|-----------|-------------|
| High CPU | > 80% | Resource pressure |
| Memory Usage | > 85% | Memory pressure |
| Slow Queries | > 100ms avg | Query optimization |
| Support Tickets | > 20 open | Customer issues |

### Low Priority Alerts (P3 - Next Business Day)

| Alert | Threshold | Description |
|-------|-----------|-------------|
| New Shop Onboarding | < 50% | Conversion issue |
| Feature Adoption | > 10% | Monitor new features |
| Seasonal Patterns | Anomaly | Usage trends |

---

## 📊 Dashboards

### 1. Executive Dashboard

**URL:** `dashboard.print.saas/executive`

**Metrics:**
- Total Active Shops
- Daily Revenue
- Print Volume Trend
- Uptime % (last 30 days)
- Customer Satisfaction (NPS)

### 2. Operations Dashboard

**URL:** `dashboard.print.saas/operations`

**Metrics:**
- API Response Times
- Error Rates by Endpoint
- Database Query Performance
- Cache Hit Ratio
- Worker Cold Starts

### 3. Business Dashboard

**URL:** `dashboard.print.saas/business`

**Metrics:**
- Revenue by Shop
- Print Volume by Type
- Customer Acquisition Cost
- Lifetime Value
- Churn Rate

### 4. Technical Dashboard

**URL:** `dashboard.print.saas/technical`

**Metrics:**
- Cloudflare Tunnel Health
- WebSocket Connections
- File Transfer Speeds
- Memory Buffer Usage
- Log Volume

---

## 📊 Custom Metrics

### Shop Health Score

Each shop gets a health score (0-100) based on:

```javascript
const calculateHealthScore = (shop) => {
  const uptimeScore = shop.is_online ? 40 : 0
  const printVolumeScore = Math.min(shop.prints_today / 50 * 30, 30)
  const paymentSuccessScore = shop.payment_success_rate / 100 * 20
  const supportTicketsScore = Math.max(0, 10 - shop.open_tickets * 2)
  
  return uptimeScore + printVolumeScore + paymentSuccessScore + supportTicketsScore
}
```

### Print Performance Index

Tracks how efficiently shops use the platform:

```
PPI = (successful_prints / total_orders) * avg_print_speed * (1 - fail_rate)

Score: 0-100
- Excellent: > 90
- Good: 70-90
- Needs Attention: 50-70
- Poor: < 50
```

---

## 📊 Log Monitoring

### Structured Logging Format

```json
{
  "timestamp": "2024-01-20T10:30:00Z",
  "level": "info",
  "service": "backend-worker",
  "trace_id": "abc123",
  "shop_id": 1,
  "event": "order_created",
  "data": {
    "order_id": 1245,
    "customer": "Priya Sharma",
    "pages": 8,
    "copies": 2,
    "color": false,
    "amount": 40
  }
}
```

### Log Categories

1. **Auth Logs**
   - Login attempts
   - Session events
   - Role changes

2. **Order Logs**
   - Order creation
   - Payment status
   - Print status updates

3. **Agent Logs**
   - Connection established
   - Job received
   - Print started
   - Job completed
   - Errors

4. **System Logs**
   - Worker cold starts
   - Memory usage
   - Database queries

### Debugging with Wrangler Tail

```bash
# View all logs
wrangler tail

# Filter by shop
wrangler tail --tag shop-1

# Filter by log level
wrangler tail --level error

# Filter by specific event
wrangler tail | grep "order_approved"
```

---

## 🔄 Real-time Monitoring

### WebSocket Connection Tracking

Track active WebSocket connections per shop:

```sql
-- Track connections in memory (Durable Object)
UPDATE shop_connections 
SET websocket_count = 5,
    last_activity = NOW()
WHERE shop_id = 1;
```

### Agent Heartbeat Monitoring

```javascript
// Expected: heartbeat every 30 seconds
const HEARTBEAT_TIMEOUT = 30000

if (now - lastHeartbeat > HEARTBEAT_TIMEOUT * 3) {
  alertAgentOffline(shopId)
}
```

### Order Status Live Updates

Track order processing pipeline:

```
Order #1245 Status Flow:
CREATED → PAYMENT_PENDING → PAID → APPROVED → PRINTING → COMPLETED
                            ⏱️  2 min     ⏱️  1 min   ⏱️  30s
```

---

## 📈 Performance Optimization

### Worker Optimization

#### Cold Start Reduction
```javascript
// Pre-warm connections
export const onRequest = async (ctx) => {
  // Initialize database connection
  const db = ctx.env.DB
  // Pre-cache common queries
  await prewarmDatabase(db)
}
```

#### Caching Strategy
```javascript
// Cache shop info for 5 minutes
const shopInfo = await cache.get(`shop:${shopId}`, async () => {
  return await db.query('SELECT * FROM shops WHERE id = ?', [shopId])
}, { expirationTtl: 300 })
```

#### Query Optimization
```sql
-- Use indexes for frequent queries
CREATE INDEX idx_orders_shop_status ON orders(shop_id, print_status);
CREATE INDEX idx_shops_slug ON shops(slug);
CREATE INDEX idx_orders_pickup ON orders(pickup_pin);

-- Avoid SELECT * on large tables
SELECT id, status, pickup_pin FROM orders WHERE shop_id = ?;
```

### Database Monitoring

#### Slow Query Detection
```sql
-- Query to find slow queries
SELECT query, total_time, calls
FROM sqlite_stat_query
WHERE total_time/calls > 100
ORDER BY total_time DESC
LIMIT 10;
```

#### Bloat Detection
```sql
-- Check table size growth
SELECT name, pgsize FROM sqlite_dbpage
WHERE pageno = 1
ORDER BY pgsize DESC;
```

---

## 🔔 Notification Channels

### Slack Alerts

Configure webhook for critical alerts:
```
#alerts-critical channel
@here Critical: API response time > 500ms
@channel High: 15 agents offline
```

### Email Notifications

- **Critical:** `alerts-critical@print.saas` (P0 incidents)
- **Operational:** `ops-alerts@print.saas` (P1-P2 alerts)
- **Digest:** `daily-digest@print.saas` (Morning report)

### SMS Alerts (PagerDuty)

On-call rotations:
- **Primary:** +91-XXXXX-XXXXX
- **Secondary:** +91-XXXXX-XXXXX
- **Escalation:** +91-XXXXX-XXXXX (after 15 min)

---

## 🛠️ Troubleshooting Playbooks

### Playbook: API Slow Response

**Symptoms:**
- Response time > 500ms
- Error rate > 1%

**Steps:**
1. Check Wrangler tail for errors
2. Verify D1 query performance
3. Check Cloudflare dashboard for throttling
4. Review recent deployments
5. Rollback if necessary

**Runbook:**
```bash
# Check worker logs
wrangler tail --level error --since "1 hour ago"

# Check database health
wrangler d1 execute <db> --remote "PRAGMA integrity_check;"

# Check rate limits
curl -I https://api.print.saas/shops | grep -i "cf-"
```

### Playbook: Agent Offline

**Symptoms:**
- Shop shows offline in dashboard
- No agent heartbeats for > 30 min

**Steps:**
1. Check tunnel status via dashboard
2. Verify shop owner's internet connection
3. Check Windows event logs
4. Review agent logs
5. Send troubleshooting instructions

**Runbook:**
```
1. Contact shop owner via phone/email
2. Verify cloudflared is running: 
   > tasklist | findstr cloudflared
3. Check tunnel status:
   > cloudflared tunnel list
4. Check agent logs:
   > type C:\PrintShopAgent\logs\agent.log | findstr ERROR
5. Restart agent if needed:
   > taskkill /f /im print-agent.exe
   > schtasks /run /tn PrintAgent
```

### Playbook: Payment Webhook Failure

**Symptoms:**
- Payments not reflected in orders
- Razorpay errors in logs

**Steps:**
1. Check webhook endpoint is accessible
2. Verify Razorpay webhook settings
3. Review webhook logs
4. Manually update payments if needed

**Runbook:**
```bash
# Check webhook logs
wrangler tail | grep "razorpay"

# Verify endpoint
curl -I https://api.print.saas/webhooks/razorpay

# Check recent payments
curl "https://api.print.saas/_internal/admin/analytics?payment_issues=true"
```

---

## 📊 Anomaly Detection

### Statistical Baselines

Calculate normal operating ranges:

```javascript
const calculateBaselines = (metrics, days = 30) => {
  const mean = sum(arr) / arr.length
  const stdDev = Math.sqrt(sum(arr.map(x => Math.pow(x - mean, 2)) / arr.length)
  
  return {
    mean,
    lowerBound: mean - (2 * stdDev),  // 2 sigma rule
    upperBound: mean + (2 * stdDev)
  }
}
```

### Anomaly Types

| Type | Detection | Action |
|------|-----------|--------|
| Spike | > 2σ above mean | Alert + investigate |
| Drop | < 2σ below mean | Alert + resolve |
| Trend | Linear regression slope | Forecast and alert |
| Seasonality | Compare to same day last week | Adjust baseline |

---

## 📈 Capacity Planning

### Resource Forecasting

**D1 Database Growth:**
```
Current: 524 MB
Monthly Growth: ~50 MB
Projected (6 months): 824 MB
Buffer: 1 GB recommended
```

**Worker Capacity:**
```
Current Usage: 250 RPS
Peak Usage: 500 RPS
Current Allocation: 100k requests/day
Headroom: 4x before quota
```

**Memory Usage:**
```
Avg: 128 MB per worker instance
Peak: 256 MB
Recommended: 512 MB reserved
```

### Scaling Triggers

| Metric | Warning | Critical | Action |
|--------|---------|------------|--------|
| RPS | > 400 | > 450 | Add routes |
| Latency | > 100ms avg | > 200ms | Scale up |
| Error Rate | > 0.5% | > 1% | Investigate |
| DB Size | > 800 MB | > 900 MB | Add capacity |

---

## 📊 Maintenance Windows

### Scheduled Maintenance

**Monthly Maintenance:**
- Day: 2nd Saturday of month
- Time: 2:00 AM - 4:00 AM IST
- Duration: 2 hours
- Impact: Brief service disruption

**Quarterly Maintenance:**
- Day: First Saturday of quarter
- Time: 1:00 AM - 5:00 AM IST
- Duration: 4 hours
- Impact: Full maintenance window

### Emergency Maintenance

Trigger conditions:
- Security vulnerability discovered
- Data corruption detected
- Critical bug affecting users

Process:
1. Page on-call engineer
2. Assess impact
3. Schedule maintenance
4. Notify customers
5. Implement fix
6. Post-mortem analysis

---

## 📞 Incident Response

### Incident Severity Levels

| Level | Response Time | Communication |
|-------|--------------|---------------|
| P0 - Critical | 15 minutes | Status page + all customers |
| P1 - High | 1 hour | Status page + affected shops |
| P2 - Medium | 4 hours | Status page |
| P3 - Low | 24 hours | Internal only |

### Post-Incident Review

After resolving an incident:

1. **Timeline:** Document events chronologically
2. **Root Cause:** Identify the underlying issue
3. **Impact:** Measure downtime and affected users
4. **Fix:** Document the solution implemented
5. **Prevention:** List actions to prevent recurrence
6. **Action Items:** Assign owners and deadlines

---

## 📊 Monitoring Checklist

### Daily Checks
- [ ] Review critical alerts from last 24h
- [ ] Check agent online status
- [ ] Review error rates
- [ ] Verify database health
- [ ] Check payment success rates

### Weekly Checks
- [ ] Review performance trends
- [ ] Check capacity utilization
- [ ] Review support ticket backlog
- [ ] Update incident response playbooks
- [ ] Review monitoring configuration

### Monthly Checks
- [ ] Audit alert thresholds
- [ ] Review dashboard effectiveness
- [ ] Test notification channels
- [ ] Update baselines
- [ ] Capacity planning review

---

## 📞 Monitoring Contacts

### On-Call Schedule

**Primary:**
- DevOps Lead: devops@print.saas
- Phone: +91-XXXXX-XXXXX

**Secondary:**
- Senior Engineer: engineer@print.saas
- Phone: +91-XXXXX-XXXXX

**Escalation:**
- CTO: cto@print.saas
- Phone: +91-XXXXX-XXXXX

### Status Page
- URL: status.print.saas
- Updates: Every 30 minutes during incidents
- History: 90 days of uptime/downtime

### Support Channels
- **Slack:** #monitoring-alerts
- **Email:** monitoring@print.saas
- **PagerDuty:** print-saas-oncall@pagerduty.com