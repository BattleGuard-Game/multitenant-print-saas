# Multi-Tenant Print SaaS

A multi-tenant SaaS web application for instant print & photocopy shops with a local Windows print-agent architecture.

## Quick Links

- 📖 [Documentation](./docs/)
  - [Plan & Architecture](./docs/plan.md)
  - [UI/UX Design](./docs/ui-ux.md)
  - [API Reference](./docs/api.md)
  - [Deployment Guide](./docs/deployment.md)
  - [Windows Agent Guide](./docs/windows-agent.md)
  - [Monitoring Guide](./docs/monitoring.md)
  - [CRM Operations](./docs/crm.md)

- 🔧 [Environment Setup](#environment-variables)

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 14 / React / Tailwind CSS |
| Backend | Cloudflare Workers (Hono.js) |
| Database | Cloudflare D1 (SQLite @ Edge) |
| Auth | Clerk |
| Payments | Razorpay |
| Email | Resend (OTP verification) |
| Agent | Windows .NET/Node.js application |
| File Transfer | Cloudflare Tunnel |

## Prerequisites

1. Node.js 18.x or later
2. Cloudflare account with API token
3. Clerk account
4. Razorpay account (for payment integration)
5. Windows PC for agent testing

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/your-org/print-saas.git
cd print-saas
```

### 2. Install dependencies
```bash
npm install
cd apps/frontend && npm install
cd ../backend && npm install
cd ../agent && npm install
```

### 3. Configure environment variables
```bash
cp .env.example .env
# Edit .env with your credentials
```

### 4. Run local development
```bash
# Terminal 1: Frontend
npm run dev:frontend

# Terminal 2: Backend
npm run dev:backend

# Terminal 3: Agent (test mode)
npm run dev:agent
```

## MCP Server Configuration

This project uses several MCP servers that are pre-configured:

| MCP Server | Purpose | Config Location |
|------------|---------|-----------------|
| Clerk | Authentication & user management | `.config/opencode/opencode.json` |
| Context7 | Live documentation lookup | `.config/opencode/opencode.json` |
| Cloudflare | Workers, D1, KV, R2 management | `.config/opencode/opencode.json` |
| Resend | Email & OTP verification | `.config/opencode/opencode.json` |
| GitHub | Repository management | `.config/opencode/opencode.json` |
| Playwright | Testing & automation | `.config/opencode/opencode.json` |

### Required Environment Variables for MCP

- `CLERK_API_KEY` - Clerk API key for MCP
- `CF_API_TOKEN` - Cloudflare API token
- `RESEND_API_KEY` - Resend API key for OTP emails

## Deployment

See the [Deployment Guide](./docs/deployment.md) for detailed instructions on:
- Local development setup
- Staging deployment
- Production deployment
- Environment configuration

## Architecture

The system consists of:

```
Customer ↔ Frontend (Next.js) ↔ API Gateway (Cloudflare Workers)
                     │
                     ├── Database (Cloudflare D1)
                     ├── WebSocket (Order Status)
                     └── File Storage (Zero-persistence)
                     │
                     ↓
              Cloudflare Tunnel
                     │
                     ↓
              Windows Agent (Local PC)
```

## Key Features

1. **Multi-tenant Architecture**: Each shop gets a unique subdomain
2. **Zero File Storage**: Files stream directly via Cloudflare Tunnel
3. **Dynamic Payments**: Per-shop Razorpay integration
4. **Cash at Counter**: Optional cash payments with one-click approval
5. **Real-time Tracking**: Live status updates via WebSocket
6. **Agent Health Monitoring**: Automatic offline detection and alerts
7. **OTP Email Verification**: Secure order verification via Resend

## Environment Variables

Create a `.env` file based on `.env.example`:

```bash
# MCP Authentication
CLERK_API_KEY=sk_test_xxx
CF_API_TOKEN=cfut_xxx
RESEND_API_KEY=re_xxx

# App Configuration
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
APP_SECRET=your_secret_key
```

## Documentation Structure

```
docs/
├── index.md          # Documentation index
├── plan.md           # Project blueprint & roadmap
├── ui-ux.md          # UI/UX design system
├── api.md            # API reference
├── deployment.md     # Deployment guide
├── windows-agent.md  # Windows agent documentation
├── monitoring.md     # Monitoring & observability
├── crm.md            # Super Admin CRM guide
└── security.md       # Security guidelines (to be added)
```

## Troubleshooting

### Common Issues

1. **MCP Server not responding**: Check environment variables are set
2. **Agent offline**: Verify tunnel connection and firewall settings
3. **Payments not working**: Ensure Razorpay webhook is configured
4. **Database migration errors**: Check wrangler configuration

### Getting Help

- **Documentation**: `./docs/`
- **Issues**: Create a GitHub issue
- **Support**: support@print.saas

## License

MIT License

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## Status

🚧 Project in development - See [plan.md](./docs/plan.md) for roadmap