# Multi-Tenant Print SaaS - Super Admin CRM Guide

## Overview

The Super Admin CRM module provides comprehensive tools for managing all shops, tracking onboarding progress, handling support tickets, and analyzing platform usage metrics.

---

## 🎯 Dashboard Overview

### KPI Cards (Homepage)

When you log in as Super Admin, you'll see these key metrics:

| Card | Metric | Description |
|------|--------|-------------|
| **Active Shops** | 42 | Shops with `status: active` |
| **Shops Today** | +3 | New shops registered today |
| **Total Prints** | 1,248 | Total print jobs today |
| **Online Rate** | 94% | Percentage of shops with online agents |
| **Support Tickets** | 12 open | Unresolved tickets |
| **Revenue Today** | ₹1,54,200 | Total daily revenue |

---

## 🏪 Shop Management

### Shop Directory Table

| Column | Description | Actions |
|--------|-------------|---------|
| **Shop Name** | Display name | Click to view details |
| **Subdomain** | `shopname.print.saas` | Copy URL |
| **Owner** | Clerk user ID | View profile |
| **Status** | pending/active/suspended | Toggle switch |
| **Tunnel** | Online/Offline | Refresh status |
| **Created** | Join date | View history |
| **Actions** | View, Suspend, Notes | Dropdown menu |

### Viewing Shop Details

Click any shop row to open the shop profile modal:

```
Shop: QuickPrint Centre
ID: 1
Owner: user_abc123 (john@quickprint.com)
Subdomain: quickprint.print.saas

💰 Pricing
  B/W: ₹2/page
  Color: ₹10/page

💳 Payments
  Razorpay: Enabled (rzp_test_xxx)
  Cash at Counter: ✓ Available

📈 Analytics
  Total Prints: 1,248
  Revenue (30d): ₹1,54,200
  Avg Daily: 42 prints

🔗 Tunnel Status
  Last Seen: 2024-01-20 14:30:00 IST
  Status: ONLINE ✓
  Jobs Pending: 0

📋 Actions
  [View Dashboard]
  [Suspend Shop]
  [Add CRM Note]
  [Download Agent]
```

---

## 🐛 Support Ticket Management

### Ticket Lifecycle

```mermaid
graph LR
    A[Open] --> B[In Progress]
    B --> C[Resolved]
    C --> D[Closed]
    A --> D
```

### Creating a Ticket

1. **From Shop Profile:** Click "Add CRM Note"
2. **Fill Form:**
   - Subject: Brief description
   - Priority: Low/Medium/High/Urgent
   - Category: Technical/Billing/Onboarding/Other
   - Description: Detailed explanation
   - Attach Files: Screenshot, error logs

### Ticket Board View

Access via `/admin/tickets`:

```
┌─────────────────────────────────────────────────────────┐
│  All Tickets (42)  |  Open (12)  |  In Progress (8)  │
├─────────────────────────────────────────────────────────┤
│  🔴 Urgent    HIGH    MEDIUM    LOW                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Ticket #TK-0042                                   ⏱️  |
│  Shop: CopyPro                                           |
│  Issue: Agent offline for 2 hours                      |
│  Customer: Rajesh Kumar                                |
│  Priority: URGENT                                      |
│  [View Details] [Assign to Me]                         |
│                                                         │
│  Ticket #TK-0041                                         |
│  Shop: PrintEase                                         |
│  Issue: Razorpay payment not reflecting                |
│  Customer: Priya Patel                                 |
│  Priority: HIGH                                        |
│  [View Details] [Assign to Me]                         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Ticket Details Modal

```
Ticket: TK-0042
Status: URGENT | Open
Created: Jan 20, 2024, 10:15 AM

Shop: CopyPro
Owner: Anjali Mehra (anjali@copypro.in)
Subdomain: copypro.print.saas

📋 Issue
Agent has been offline since 8:30 AM. Customer orders are piling up.
Need to investigate tunnel connection.

📎 Attachments
- screenshot_20240120.png (2MB)
- agent_logs_20240120.txt (50KB)

💬 Conversation
Anjali Mehra (Shop Owner):
  Hi, my agent seems to have stopped responding. Can you help?

Support Team:
  Checking tunnel status...

📊 Related Data
- Last agent heartbeat: Jan 20, 8:30 AM
- Orders pending: 15
- Estimated revenue loss: ₹4,250
```

---

## 📊 Analytics & Reporting

### Usage Analytics

**Prints Processed:**
- Today: 1,248
- This Week: 8,734
- This Month: 36,542
- Growth: +12% MoM

**Active Shops:**
- Online: 40 (94%)
- Offline: 2 (6%)
- Suspended: 0

**Revenue:**
- Today: ₹1,54,200
- This Week: ₹11,05,000
- This Month: ₹45,80,000

### Revenue Distribution Chart
```
B/W Prints: 65% (₹1,00,230)
Color Prints: 35% (₹53,970)
```

### Shop Top Tables

| Rank | Shop | Prints (30d) | Revenue | Status |
|------|------|--------------|---------|--------|
| 1 | QuickPrint | 245 | ₹38,450 | Online |
| 2 | CopyCentre | 198 | ₹31,200 | Online |
| 3 | PrintEase | 187 | ₹29,150 | Offline |
| 4 | DocuCopy | 156 | ₹24,500 | Online |
| 5 | ProPrint | 142 | ₹22,300 | Online |

### Agent Offline Alerts

Automated monitoring shows:
- **Immediate Alerts:** Agent offline > 30 minutes
- **Warning Threshold:** Agent offline > 15 minutes
- **Critical:** Agent offline > 2 hours

**Offline Shops List:**
```
⚠️  CopyEase (offline 1h 45m)
    Last ping: Jan 20, 13:15 IST
    [Send Alert] [Force Offline] [Contact Owner]

⚠️  PhotoPrint (offline 2h 10m)
    Last ping: Jan 20, 13:00 IST
    [Send Alert] [Force Offline] [Contact Owner]
```

---

## 📢 Announcements & Broadcasts

### Global Announcements

Create announcements visible to all shop owners:

```
Title: Server Maintenance Scheduled
Message: 
  We'll perform maintenance on Jan 25, 2AM-4AM IST.
  Print services will be briefly unavailable.
  Thank you for your patience.

Audience: All Shops
Priority: Normal
Scheduled: Jan 25, 2024, 2:00 AM IST

[Send Now] [Schedule] [Cancel]
```

### Targeted Announcements

Send to specific groups:
- **All Shops:** Platform-wide notices
- **Online Shops:** Feature updates
- **Offline Shops:** Troubleshooter guidance
- **Specific Shops:** Mention by name

### Announcement History

Last 10 announcements:
```
Jan 20, 2024 - Server Maintenance (Completed)
Jan 18, 2024 - New Feature: Bulk Print Orders
Jan 15, 2024 - Payment Gateway Update
Jan 12, 2024 - Agent v1.2 Released
```

---

## 🔧 Shop Operations

### Suspend/Activate Shops

**Suspending a Shop:**
1. Click shop row
2. Click "Suspend Shop" button
3. Confirm reason:
   - Payment overdue
   - Policy violation
   - Technical issues
4. Shop becomes inaccessible
5. Subdomain returns 404

**Activating a Shop:**
1. In suspended shops view
2. Click "Activate" for specific shop
3. Or use bulk selection
4. Shop goes live immediately

### Bulk Operations

Select multiple shops using checkboxes:
```
Selected: 5 shops

[Activate] [Suspend] [Send Message] [Export CSV]

Export includes:
- Shop ID
- Owner email
- Subdomain
- Status
- Last seen
```

### Download Shop Agent

For troubleshooting, download agent packages:
- **Latest Version:** print-agent-1.2.0.zip
- **Legacy Version:** print-agent-1.0.0.zip
- **Platform:** Windows x64

---

## 📋 Onboarding Workflow

### New Shop Pipeline

```mermaid
graph LR
    A[Signed Up] --> B[Email Verify]
    B --> C[Email Verified]
    C --> D[Configure Pricing]
    D --> E[Configure Payments]
    E --> F[Download Agent]
    F --> G[Install Agent]
    G --> H[First Print]
    H --> I[Active Shop]
```

### Onboarding Status Tracker

| Status | Count | Action Needed |
|--------|-------|---------------|
| Email Pending | 3 | Send verification |
| Configured | 2 | Follow up |
| Agent Downloaded | 5 | Confirm installation |
| Agent Installed | 3 | Guide setup |
| First Print | 2 | Congratulate |
| Active | 35 | Monitor |

### Onboarding Checklist Email

Automated email sequence:
1. **Welcome Email:** Day 1
2. **Setup Guide:** Day 2
3. **Agent Help:** Day 4
4. **Success Story:** Day 7

---

## 🚨 Risk Management

### Payment Issues Dashboard

**Razorpay Integration Problems:**
- Key expired: 8 shops
- Webhook not configured: 5 shops
- Payment failing: 3 shops

**Cash Order Queue:**
- Waiting > 1 hour: 12 orders
- Waiting > 4 hours: 3 orders
- Customer complaints: 2

### Security Center

**Recent Security Events:**
```
Jan 20, 14:30 - Multiple failed login attempts (user_abc123)
Jan 19, 09:15 - Unusual API usage (shop_copycentre)
Jan 18, 16:45 - New subdomain registration (suspicious pattern)
```

**Actions:**
- [Review Logs]
- [Force Password Reset]
- [Suspend Account]
- [Contact User]

---

## 📊 Export & Reporting

### Export Options

**Shop List CSV:**
Columns: ID, Name, Owner Email, Subdomain, Created, Status, Prints, Revenue

**Order Analytics:**
- Date range picker
- Per-shop breakdown
- Export to CSV/PDF

**Financial Reports:**
- Daily earnings
- Commission earnings
- Refund history

### Scheduled Reports

Set up automatic report delivery:
- **Daily:** Prints summary (6AM)
- **Weekly:** Revenue report (Monday 9AM)
- **Monthly:** Business insights (1st of month)

---

## 🆘 Support Resources

### Internal Knowledge Base

Common issues and solutions:
- **Agent won't connect:** Check firewall, tunnel token
- **Wrong pricing:** Update shop configuration
- **Order stuck:** Verify agent status, check logs
- **Payment not reflected:** Check webhook, manual update

### Escalation Matrix

| Issue | Response Time | Handler |
|-------|--------------|---------|
| Platform down | 15 minutes | Senior Engineer |
| Payment not working | 1 hour | Payments Team |
| Agent issues | 2 hours | Technical Support |
| Onboarding help | 4 hours | Customer Success |

### Contact Methods

- **Internal Slack:** #support-team channel
- **Email:** crm@print.saas
- **Phone:** +91-XXXXX-XXXXX (9AM-6PM IST)
- **Emergency:** +91-XXXXX-XXXX (24/7 pager)