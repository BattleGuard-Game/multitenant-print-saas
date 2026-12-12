# Multi-Tenant Print SaaS - UI/UX Blueprint

## Design Philosophy

### Core Principles
- **Zero-Clutter Utility**: Clean, functional interface optimized for bright shop lighting
- **Speed-Optimized**: Minimal clicks for urgent print needs
- **Error-Tolerant**: Clear feedback for all user actions
- **Accessibility**: WCAG 2.1 AA compliant for diverse users

---

## 🎨 Visual Design System

### Color Palette
```
Primary Brand Colors:
- Electric Indigo:     #4F46E5 (Primary action, trust)
- Emerald Green:       #10B981 (Success states: Online, Paid, Ready)
- Amber Yellow:        #F59E0B (Warning states: Pending, Processing)
- Rose Red:            #EF4444 (Error states: Offline, Failed)

Neutral Colors:
- Off-White:           #F8FAFC (Background canvas)
- Pure White:          #FFFFFF (Cards, modals)
- Light Gray:          #F1F5F9 (Secondary backgrounds)
- Border Gray:         #E2E8F0 (Card borders, dividers)
- Text Gray-900:       #111827 (Primary text)
- Text Gray-600:       #4B5563 (Secondary text)
- Text Gray-500:       #6B7280 (Muted text)

Status Colors:
- Online:              #10B981 (Emerald)
- Offline:             #EF4444 (Rose)
- Processing:          #F59E0B (Amber)
- Complete:            #10B981 (Emerald)
```

### Typography Scale
```css
/* Font Stack: Inter (preferred) or Plus Jakarta Sans */
- Display:         48px / 56px  (H1 - Page Titles)
- Heading 1:       32px / 40px  (H2 - Section Headers)
- Heading 2:       24px / 32px  (H3 - Card Headers)
- Body Large:      18px / 28px  (Important labels, prices)
- Body Base:       16px / 24px  (Default text)
- Body Small:      14px / 20px  (Captions, hints)
- Pickup PIN:      28px / 36px  (JetBrains Mono, bold)

Font Weights:
- Regular: 400 (Body text)
- Medium: 500 (Labels, interactive elements)
- SemiBold: 600 (Headings, important info)
- Bold: 700 (Action buttons, PIN display)
```

### Spacing System
```css
/* 4px Base Unit */
- xs:  4px    (Icon spacing)
- sm:  8px    (Intra-element spacing)
- md:  12px   (Card inner padding)
- lg:  16px   (Section spacing)
- xl:  24px   (Between sections)
- 2xl: 32px   (Major divisions)
- 3xl: 48px   (Page padding)
```

### Component Library
```html
<!-- Buttons -->
.btn-primary { 
  background: #4F46E5; 
  color: #FFFFFF;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 600;
}
.btn-success { background: #10B981; }
.btn-warning { background: #F59E0B; color: #111827; }
.btn-danger  { background: #EF4444; }

<!-- Status Indicators -->
.status-dot {
  width: 12px; height: 12px;
  border-radius: 9999px;
  display: inline-block;
}
.status-dot.online { background: #10B981; }
.status-dot.offline { background: #EF4444; animation: pulse 2s infinite; }
```

---

## 📱 Customer Mobile App (3-Step Single-Page Stepper)

### Screen 1: Upload & Customize

**Layout Structure:**
```
┌─────────────────────────────────────┐
│  Header:  Shop Name    [●] Online  │
│  (Green indicator = ready)          │
├─────────────────────────────────────┤
│                                     │
│  ┌───────────────────────────────┐  │
│  │  TAP TO SELECT FILE         │  │
│  │  [📄 PDF, 📸 Image, 📄 DOC] │  │
│  │  or drag & drop             │  │
│  └───────────────────────────────┘  │
│                                     │
├─────────────────────────────────────┤
│  Print Options:                     │
│                                     │
│  ○ Black & White  ₹2/page           │
│  ● Color  ₹10/page                    │
│       ↑ toggle card                  │
│                                     │
│  Copies:  [-]  2  [+]                │
│                                     │
│  Pages: 1-50                          │
│  [---] page range selector          │
└─────────────────────────────────────┘
```

**Interaction Patterns:**
- **Color Toggle**: Card flip animation showing color vs B&W
- **Copy Stepper**: Large +/- buttons, accessible tap target (44x44px)
- **Price Display**: Sticky bottom showing dynamic total calculation

### Screen 2: Checkout

**Layout Structure:**
```
┌─────────────────────────────────────┐
│  Order Summary                      │
│                                     │
│  Subtotal:   ₹80 (40pg × B/W)      │
│  Copies:     × 2                   │
│  Tax (GST):  ₹0                     │
│  ────────────────────              │
│  Total:        ₹160                │
│                                     │
├─────────────────────────────────────┤
│  Payment Method:                    │
│  [●] Razorpay (if enabled)         │
│  [ ]  Cash at Counter               │
│                                     │
│  [razorpay-button]  OR              │
│  [white-outline-button]               │
│                                     │
│  ↗  "Proceed to Print" (CTA)       │
└─────────────────────────────────────┘
```

**Payment Logic:**
- If Razorpay enabled: Button appears, customer pays online
- If Razorpay NOT enabled: Only "Cash at Counter" option visible
- If Cash selected: Order enters queue for approval

### Screen 3: Live Status Tracker

**Layout Structure:**
```
┌─────────────────────────────────────┐
│  Printing in Progress               │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  STEP 1   STEP 2   STEP 3   │   │
│  │  ✓        ●        ○        │   │
│  │  Approved Printing  Ready  │   │
│  └─────────────────────────────┘   │
│                                     │
│  Your Print Job:                    │
│  Pages: 40 × 2 copies             │
│                                     │
│  Pickup PIN:  [A7K2]  [Copy]      │
│  (Show at counter)                  │
│                                     │
│  Estimated Time: ~2 min             │
│                                     │
│  [Refresh Status]  [Need Help?]    │
└─────────────────────────────────────┘
```

**Realtime Updates:**
- WebSocket connection for instant status
- Fallback to polling (every 5 seconds)
- Animation on status change
- PIN visible for security (prevent sharing QR alone)

---

## 👨‍💼 Shop Owner Dashboard

### Main Dashboard View

**Layout Structure:**
```
┌─────────────────────────────────────┐
│  Header:  QuickPrint Shop         │
│  PC Status: [ONLINE ●]             │
│                              ⚙️   │
├─────────────────────────────────────┤
│                                     │
│  ┌───────────────────────────────┐  │
│  │  Agent Status                │  │
│  │  Windows PC: Connected         │  │
│  │  Tunnel: Active              │  │
│  │                               │  │
│  │  [Download Setup ZIP]         │  │
│  │  [Download Shop QR]           │  │
│  └───────────────────────────────┘  │
│                                     │
├─────────────────────────────────────┤
│  🔴 Cash Orders Awaiting          │
├─────────────────────────────────────┤
│  1. Priya Sharma - 8 pages × 2    │
│     B/W | ₹40 | 2 min ago         │
│     [✓ Approve & Print]           │
│                                   │
│  2. Rohit Kumar - 15 pages        │
│     Color × 1 | ₹150 | 5 min ago  │
│     [✓ Approve & Print]           │
├─────────────────────────────────────┤
│  Active Print Queue                │
│  [Job #1245 - Printing... ●]      │
│  [Job #1244 - Recent - OK]        │
└─────────────────────────────────────┘
```

### Key Dashboard Components

#### Component 1: Agent Status Card
```tsx
<Card className="border-2 border-emerald-200">
  <div className="flex items-center justify-between">
    <div>
      <h3 className="font-medium">Windows PC Agent</h3>
      <p className="text-sm text-gray-600">Tunnel connected</p>
    </div>
    <Badge className="bg-emerald-100 text-emerald-800">
      <Dot className="w-2 h-2 mr-1" />
      Online
    </Badge>
  </div>
  <div className="mt-4 flex gap-2">
    <Button size="sm" variant="outline">
      Download Setup ZIP
    </Button>
    <Button size="sm" variant="outline">
      Download QR Code
    </Button>
  </div>
</Card>
```

#### Component 2: Cash Authorization Queue
```tsx
<div className="space-y-3">
  {cashOrders.map(order => (
    <Card key={order.id} className="border-l-4 border-amber-400">
      <div className="flex items-center justify-between">
        <div>
          <p className="font-medium">{order.customer_name}</p>
          <p className="text-sm text-gray-600">
            {order.page_count} pages × {order.copies} copies
          </p>
        </div>
        <div className="text-right">
          <p className="font-medium">₹{order.total_amount}</p>
          <p className="text-xs text-gray-500">
            {formatTimeAgo(order.created_at)}
          </p>
        </div>
      </div>
      <Button 
        className="mt-3 w-full bg-emerald-600 hover:bg-emerald-700"
        onClick={() => approveOrder(order.id)}
      >
        ✓ Approve & Print
      </Button>
    </Card>
  ))}
</div>
```

#### Component 3: Print Status Badge
```tsx
<StatusBadge 
  status={printStatus}
  variants={{
    awaiting_approval: { color: 'amber', label: 'Waiting Approval' },
    approved: { color: 'blue', label: 'Approved' },
    printing_started: { color: 'blue', label: 'Printing...' },
    completed: { color: 'emerald', label: 'Ready' },
    failed: { color: 'red', label: 'Error' }
  }}
/>
```

---

## 👑 Super Admin CRM Panel

### Dashboard KPI Cards
```
┌─────────────────┬─────────────────┬─────────────────┐
│  Active Shops   │  Prints Today   │  Online Rate    │
│  42             │  1,248          │  94%            │
│  ↑ 12% MoM      │  ↑ 8% MoM       │  Stable         │
├─────────────────┴─────────────────┴─────────────────┤
│  Recent Activity Timeline                         │
│  • Shop "XYZ Prints" went offline (2 min ago)     │
│  • New order batch: 250 prints                     │
│  • SuperAdmin announcement: Maintenance window    │
└────────────────────────────────────────────────────┘
```

### Shop Directory Table
```tsx
<Table>
  <TableHeader>
    <TableRow>
      <TableHead>Shop Name</TableHead>
      <TableHead>Slug</TableHead>
      <TableHead>Status</TableHead>
      <TableHead>Tunnel</TableHead>
      <TableHead>Prints (30d)</TableHead>
      <TableHead>Actions</TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    {shops.map(shop => (
      <TableRow key={shop.id}>
        <td>{shop.name}</td>
        <td><code>{shop.slug}.print.saas</code></td>
        <td>
          <Badge className={shop.status === 'active' 
            ? 'bg-emerald-100 text-emerald-800' 
            : 'bg-gray-100 text-gray-800'}>
            {shop.status}
          </Badge>
        </td>
        <td>
          {shop.is_online ? (
            <Badge className="bg-emerald-100 text-emerald-800">
              <Dot className="w-2 h-2 mr-1" /> Online
            </Badge>
          ) : (
            <Badge className="bg-rose-100 text-rose-800">
              <Dot className="w-2 h-2 mr-1" /> Offline
            </Badge>
          )}
        </td>
        <td>{shop.prints_this_month}</td>
        <td>
          <DropdownMenu>
            <DropdownMenuTrigger>Actions</DropdownMenuTrigger>
            <DropdownMenuContent>
              <DropdownMenuItem>View Dashboard</DropdownMenuItem>
              <DropdownMenuItem>Check Tunnel</DropdownMenuItem>
              <DropdownMenuItem>Suspend Shop</DropdownMenuItem>
              <DropdownMenuItem>Add CRM Note</DropdownMenuItem>
            </DropdownMenuContent>
          </DropdownMenu>
        </td>
      </TableRow>
    ))}
  </TableBody>
</Table>
```

### CRM Ticket System
```tsx
<!-- Modal: Add CRM Note -->
<Dialog>
  <DialogContent className="max-w-md">
    <DialogHeader>
      <DialogTitle>Add Note to {shop.name}</DialogTitle>
    </DialogHeader>
    <div className="space-y-4">
      <Input placeholder="Customer follow-up..." />
      <Select>
        <SelectItem>Low Priority</SelectItem>
        <SelectItem>Medium Priority</SelectItem>
        <SelectItem>High Priority</SelectItem>
        <SelectItem>Urgent</SelectItem>
      </Select>
      <Textarea 
        placeholder="Meeting notes, customer concerns, technical issues..."
        rows={4}
      />
      <div className="flex justify-end gap-2">
        <Button variant="outline">Save Draft</Button>
        <Button>Save Note</Button>
      </div>
    </div>
  </DialogContent>
</Dialog>
```

---

## 📏 Responsive Breakpoints

```css
/* Mobile First */
sm:  640px  /* Tablet portrait */
md:  768px  /* Tablet landscape / Small laptop */
lg:  1024px /* Laptop */
xl:  1280px /* Desktop */
2xl: 1536px /* Large desktop */
```

**Mobile (sm):**
- Single column layout
- Full-width buttons
- Sticky CTA at bottom

**Tablet (md):**
- Two-column where appropriate
- Sidebar collapses to hamburger

**Desktop (lg+):**
- Multi-column layout
- Persistent sidebar navigation
- Advanced filtering options

---

## ♿ Accessibility Features

### WCAG Compliance Checklist
- ✅ Color contrast ratio ≥ 4.5:1
- ✅ Keyboard navigation support
- ✅ Screen reader labels
- ✅ Focus indicators
- ✅ ARIA live regions for status updates
- ✅ Alt text for all images

### Keyboard Shortcuts
- `Tab`: Navigate interactive elements
- `Enter`: Activate buttons
- `Escape`: Close modals
- `Space`: Toggle checkboxes
- `?` (on dashboard): Show shortcuts

### Motion Preferences
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 🎨 Component Library Reference

### Button Variants
| Variant | Use Case | Styles |
|---------|----------|--------|
| Primary | Main actions | Indigo bg, White text |
| Success | Confirm/Complete | Emerald bg, White text |
| Warning | Caution needed | Amber bg, Dark text |
| Danger | Delete/Error | Rose bg, White text |
| Outline | Secondary actions | Border, transparent bg |
| Ghost | Minimal actions | No bg/border, text only |

### Input Components
- **TextInput**: Standard text entry
- **Select**: Dropdown selection
- **Stepper**: Increment/decrement numbers
- **ColorToggle**: B/W vs Color switch
- **FileDropzone**: Drag & drop upload

### Status Indicators
- **Badge**: Status pill (Online/Offline, Paid/Pending)
- **Progress**: Linear progress bar
- **StatusDot**: Small indicator dot
- **Timeline**: Step-by-step progress

---

## 📱 Mobile UI Kit

### Customer App Screens
1. **Splash/Loading**: Logo + "Connecting to printer..."
2. **Upload Screen**: Central dropzone with instructions
3. **Customization**: Tabs for options (Color, Copies, etc.)
4. **Checkout**: Payment options + total display
5. **Status Tracker**: Animated progress + PIN
6. **Success**: "Your order is ready!" with PIN

### Shop Owner Screens
1. **Login**: Clerk sign-in flow
2. **Dashboard**: Agent status + order queue
3. **Order Detail**: Print job info + status timeline
4. **Settings**: Pricing, payment keys, agent download
5. **History**: Past orders, earnings

### Super Admin Screens
1. **Login**: Admin login with 2FA
2. **Overview**: KPI cards + activity feed
3. **Shop Directory**: Table with search/filter
4. **CRM View**: Notes + tickets per shop
5. **Analytics**: Charts for prints, revenue, uptime

---

## 🧪 Testing Scenarios

### Customer Flow Tests
| Scenario | Expected Outcome |
|----------|------------------|
| Upload PDF, choose Cash | Order in shop queue |
| Upload Image, choose Razorpay | Payment → Auto-print |
| Go offline during print | Status pauses, resumes |
| Wrong pickup PIN entered | "Invalid PIN" error |

### Shop Owner Tests
| Scenario | Expected Outcome |
|----------|------------------|
| Click "Approve & Print" | Job goes to agent |
| Agent offline | Order stays pending |
| Download ZIP | File downloads correctly |
| Check tunnel status | Shows connected/offline |

### Agent Tests
| Scenario | Expected Outcome |
|----------|------------------|
| Job received | File downloads |
| Print completes | Status updates to completed |
| Print fails | Retry once, then fail |
| File auto-delete | Temp files removed |

---

## 🎯 Usage Analytics

### Events to Track
- `upload_start`, `upload_complete`, `upload_error`
- `print_customize`, `print_change_options`
- `checkout_razorpay`, `checkout_cash`
- `order_approved`, `print_started`, `print_completed`
- `agent_online`, `agent_offline`, `agent_error`

### Conversion Funnels
1. **Upload to Checkout**: Drop-off points
2. **Checkout to Payment**: Razorpay vs Cash ratio
3. **Payment to Print**: Payment issues
4. **Print to Pickup**: Average wait time

---

## 📖 Style Guide Summary

```
Colors: Indigo (primary), Emerald (success), Amber (warning), Rose (error)
Typography: Inter font, 4px spacing scale
Components: Card-based, button-primary, status badges
Animation: Subtle hover, progress timeline, success checkmarks
Accessibility: WCAG 2.1 AA, keyboard nav, screen reader friendly
```

---

## 🎨 Visual Mockup Links
*To be added after design phase*

- Customer App: Figma link
- Shop Dashboard: Figma link
- Admin Panel: Figma link
- Mobile prototypes: Figma link