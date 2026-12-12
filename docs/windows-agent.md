# Multi-Tenant Print SaaS - Windows Local Agent Documentation

## Overview

The Windows Print Agent is a lightweight background service that runs on a shop owner's Windows PC. It connects securely to the cloud via Cloudflare Tunnel and handles print job processing.

---

## 📦 Installation

### Prerequisites
- Windows 10 or later (64-bit)
- .NET Framework 4.7.2+ or Python 3.8+
- SumatraPDF (optional, for better PDF handling)
- Administrator privileges (once for installation)

### Step-by-Step Installation

#### 1. Download Agent Package
From the Shop Owner Dashboard:
- Click "Download Setup ZIP"
- Extract `print-agent.zip` to `C:\PrintShopAgent\`

#### 2. Install Agent
Double-click `install-autostart.bat` as Administrator:
```batch
:: install-autostart.bat
@echo off
echo Installing Print Agent...
echo Creating task scheduler entry...
schtasks /create /tn "PrintAgent" /tr "C:\PrintShopAgent\print-agent.exe" /sc onstart /ru SYSTEM /rl HIGHEST
echo Installation complete.
pause
```

#### 3. Configure Agent
Edit `config.json` (auto-generated with shop data):
```json
{
  "shop_id": 1,
  "api_secret": "secret_abc123",
  "tunnel_token": "tunnel_xyz789",
  "poll_interval_ms": 5000,
  "auto_delete_files": true,
  "print_timeout_ms": 30000
}
```

#### 4. Launch Agent
- Agent will auto-start on Windows boot
- Or run manually: `C:\PrintShopAgent\print-agent.exe`

---

## ⚙️ Configuration

### config.json Schema
```typescript
interface AgentConfig {
  shop_id: number;              // Unique shop identifier
  api_secret: string;           // Secret for API authentication
  tunnel_token: string;         // Cloudflare Tunnel authentication token
  
  // Optional settings
  poll_interval_ms?: number;    // 5000 (5 seconds default)
  auto_delete_files?: boolean;  // true (default)
  print_timeout_ms?: number;    // 30000 (30 seconds default)
  log_level?: 'debug' | 'info' | 'warn' | 'error';
  
  // Paths
  temp_dir?: string;            // C:\PrintShopAgent\temp\
  logs_dir?: string;            // C:\PrintShopAgent\logs\
  sumatrapdf_path?: string;     // C:\Program Files\SumatraPDF\sumatrapdf.exe
}
```

### Environment Variables
```bash
# Override config values
PRINT_AGENT_SHOP_ID=1
PRINT_AGENT_API_SECRET=secret_xxx
PRINT_AGENT_POLL_INTERVAL=5000
```

---

## 🔄 Communication Flow

### WebSocket Connection
The agent establishes a persistent WebSocket connection to Cloudflare Workers:

```
Windows PC
    │
    ▼
cloudflared tunnel
    │
    ▼
cloudflared proxy
    │
    ▼
Cloudflare Edge
    │
    ▼
Cloudflare Workers
    │     WebSocket: wss://ws.domain.com/agent/:shopId
    │
    ▼
Order Processing Flow
```

### Connection Flow
```mermaid
sequenceDiagram
    participant A as Agent
    participant C as Cloudflare
    participant S as Worker API
    
    A->>C: Establish Tunnel (cloudflared)
    C->>S: Authenticate with tunnel_token
    S->>C: Return WebSocket URL
    C->>A: Forward connection
    A->>S: Send heartbeat (every 30s)
```

---

## 📁 File Processing Workflow

### 1. Receive Print Job
```
1. Worker receives approved order
2. Generates signed download URL (5-min expiry)
3. Sends via WebSocket: { type: "print_job", orderId: 123, url: "..." }
4. Agent receives message
```

### 2. Download File
```python
# Python example
import requests

def download_file(signed_url, temp_path):
    response = requests.get(signed_url, stream=True)
    with open(temp_path, 'wb') as f:
        for chunk in response.iter_content(chunk_size=8192):
            f.write(chunk)
    return temp_path
```

### 3. Print File
```python
# Using sumatrapdf silently
import subprocess

def print_file(file_path):
    sumatrapdf_path = r"C:\Program Files\SumatraPDF\SumatraPDF.exe"
    cmd = [
        sumatrapdf_path,
        "-print-to-default",
        "-silent",
        file_path
    ]
    subprocess.run(cmd, check=True)
```

### 4. Report Status
```python
def report_status(order_id, status):
    payload = {
        "order_id": order_id,
        "status": status
    }
    headers = {"X-Tunnel-Token": tunnel_token}
    response = requests.post(
        f"https://api.domain.com/agent/api/orders/{order_id}/status",
        json=payload,
        headers=headers
    )
    return response.json()
```

### 5. Cleanup
```python
import os
import time

def cleanup_file(file_path, delay_ms=2000):
    time.sleep(delay_ms / 1000)  # Wait for print job
    if os.path.exists(file_path):
        os.remove(file_path)
```

---

## 🖨️ Print Methods

### Method 1: SumatraPDF (Recommended)
For better PDF handling and silent printing:

**Installation:**
1. Download SumatraPDF from https://www.sumatrapdfreader.org/
2. Install to default location: `C:\Program Files\SumatraPDF\`

**Usage:**
```batch
SumatraPDF.exe -print-to-default -silent "C:\temp\print.pdf"
```

### Method 2: Windows Print Spooler
For non-PDF files or system-level printing:

```powershell
# PowerShell example
Add-Type -AssemblyName System.Drawing.Printing
$printer = New-Object System.Drawing.Printing.PrintDocument
$printer.PrinterSettings.PrinterName = "Your Default Printer"
$printer.Print()
```

### Method 3: Microsoft Print to PDF (for testing)
```batch
print /D:\\spool\PRN "C:\temp\print.txt"
```

---

## 📊 Status Monitoring

### Console Output
The agent provides real-time console feedback:
```
[2024-01-20 10:30:00] INFO: Agent starting for shop #1
[2024-01-20 10:30:00] INFO: Connected via tunnel
[2024-01-20 10:30:05] INFO: Checking for pending orders...
[2024-01-20 10:30:05] INFO: Found 2 pending orders
[2024-01-20 10:30:10] INFO: Downloaded order #1245 to C:\PrintShopAgent\temp\
[2024-01-20 10:30:12] INFO: Printing order #1245...
[2024-01-20 10:30:30] INFO: Print job complete. Cleaning up file.
[2024-01-20 10:30:32] INFO: Reported status: COMPLETED
```

### Log Files
Logs are stored in `C:\PrintShopAgent\logs\`

**Log Rotation:**
- Max 5 log files
- 10MB per file
- Daily rotation with date suffix

**Log Format:**
```
[YYYY-MM-DD HH:MM:SS] LEVEL: Message
```

---

## 🛠️ Troubleshooting

### Agent Not Connecting

**Check 1: Tunnel Status**
```cmd
cloudflared tunnel list
```
Expected output: `quickprint-shop ONLINE`

**Check 2: Agent Logs**
```cmd
type C:\PrintShopAgent\logs\agent.log | findstr ERROR
```

**Check 3: Network**
```cmd
ping api.domain.com
telnet api.domain.com 443
```

### Print Failures

**Common Issues:**
1. **SumatraPDF not found**
   - Install SumatraPDF or update `sumatrapdf_path` in config

2. **Printer offline**
   - Check Windows printer settings
   - Ensure default printer is selected

3. **File format unsupported**
   - Agent supports: PDF, JPG, PNG, DOCX
   - Convert unsupported formats before printing

**Debug Mode:**
Set in `config.json`:
```json
{
  "log_level": "debug"
}
```

### Agent Crashes

**View Windows Event Logs:**
```
Event Viewer → Windows Logs → Application
Look for "PrintAgent" entries
```

**Reinstall Agent:**
```cmd
schtasks /delete /tn "PrintAgent" /f
schtasks /create /tn "PrintAgent" /tr "C:\PrintShopAgent\print-agent.exe" /sc onstart /ru SYSTEM /rl HIGHEST
```

---

## 🧪 Testing Commands

### Test Upload Directory
```cmd
mkdir C:\PrintShopAgent\temp
echo Test > C:\PrintShopAgent\temp\test.txt
```

### Test Print Command
```cmd
"C:\Program Files\SumatraPDF\SumatraPDF.exe" -print-to-default -silent "C:\PrintShopAgent\temp\test.txt"
```

### Test WebSocket (using wscat)
```cmd
npm install -g wscat
wscat -c wss://ws.domain.com/agent/1
# Send: {"type": "ping"}
```

### Test API (using curl)
```cmd
curl -X POST https://api.domain.com/agent/api/heartbeat ^
  -H "Content-Type: application/json" ^
  -H "X-Tunnel-Token: tunnel_token_here" ^
  -d "{\"shop_id\": 1, \"status\": \"test\"}"
```

---

## 🔧 Advanced Configuration

### Custom Print Commands
In `config.json`:
```json
{
  "print_command": "C:\\CustomPrinter\\print.exe --silent --file {{file_path}}",
  "pre_print_script": "C:\\PrintShopAgent\\scripts\\before-print.bat",
  "post_print_script": "C:\\PrintShopAgent\\scripts\\after-print.bat"
}
```

### Multiple Copies
The agent handles copy printing automatically:
```python
def print_copies(file_path, copies):
    for i in range(copies):
        print_file(file_path)
        time.sleep(1)  # Small delay between copies
```

### Fallback Print Method
```python
try:
    print_with_sumatrapdf(file_path)
except PrintError:
    print_with_windows_spooler(file_path)  # Fallback
```

### Proxy Settings
For shops behind corporate proxy:
```json
{
  "proxy": {
    "host": "proxy.company.com",
    "port": 8080,
    "username": "user",
    "password": "pass"
  }
}
```

---

## 📱 Agent Management API

### Remote Restart Agent
From Shop Owner Dashboard:
```
POST /dashboard/api/agent/restart
{
  "shop_id": 1
}
```

Agent receives and executes:
```cmd
taskkill /f /im print-agent.exe
start C:\PrintShopAgent\print-agent.exe
```

---

## 🔐 Security Model

### Authentication
- Agent authenticates using `tunnel_token` (unique per shop)
- All API calls require `X-Tunnel-Token` header
- WebSocket connections are encrypted via TLS 1.3

### Data Handling
- **No persistent storage**: Files deleted after 30 seconds
- **Encrypted in transit**: All file downloads via HTTPS
- **Signed URLs**: 5-minute expiry prevents URL sharing
- **Memory buffers**: File content never written to disk permanently

### Windows Security
- Runs under `SYSTEM` account (required for printing)
- No inbound firewall ports required
- Outbound connections only to `*.domain.com:443`

---

## 📈 Performance Metrics

### Agent Health Check
```http
GET /agent/api/health
Headers: X-Tunnel-Token: <token>
```

Response:
```json
{
  "status": "healthy",
  "uptime_seconds": 86400,
  "last_heartbeat": "2024-01-20T10:00:00Z",
  "orders_processed_today": 45,
  "average_print_time_ms": 15000
}
```

---

## 🔄 Updates

### Automatic Update Check
Agent checks for updates on startup:
```
GET https://updates.domain.com/agent/latest
Accept: application/json
```

Update manifest:
```json
{
  "version": "1.2.0",
  "download_url": "https://cdn.domain.com/agent/print-agent-1.2.0.zip",
  "changelog": ["Bug fixes", "Performance improvements"],
  "required": false
}
```

### Manual Update
```cmd
cd C:\PrintShopAgent
curl -O https://cdn.domain.com/agent/print-agent-latest.zip
unzip print-agent-latest.zip
del print-agent.exe
ren print-agent-new.exe print-agent.exe
```

---

## 📞 Support

For agent issues:
- **Live Chat**: Available in Shop Owner Dashboard
- **Email**: support@yourdomain.com
- **Phone**: +91-XXXXX-XXXXX (Business hours: 9AM-6PM IST)
- **Agent Logs**: Include `agent.log` when contacting support