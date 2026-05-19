# Product Requirements Document
## [App Name TBD] — Private Shared Expense Tracker
**Version:** 1.2
**Platform:** iOS & Android (Flutter)
**Status:** Draft — Pending Name

---

## 1. Problem Statement

Couples sharing finances have no private, trustworthy expense tracking app. Existing tools store plaintext data on servers, exposing spending habits to the app provider, data brokers, and potential breaches. A couple needs synchronized expense tracking where no third party — including the app developer — can read their financial data.

---

## 2. Vision

A two-person expense tracker where all financial data is encrypted on-device before leaving the phone. The server is a dumb, secure relay. Only the couple's devices can read what they've spent. Smart insights are computed locally without any third-party AI calls.

---

## 3. Core Design Principles

1. **Zero-knowledge server** — backend stores and syncs encrypted blobs only
2. **Metadata minimization** — server knows user IDs, household ID, record IDs, timestamps; nothing else
3. **Local-first** — fully functional offline; sync is opportunistic
4. **Two-user household** — MVP is exactly two users
5. **On-device intelligence first** — insights computed entirely locally; no LLM calls for MVP
6. **One-time payment** — full feature access, no subscription

---

## 4. Monetization

| Model | Detail |
|---|---|
| **Trial period** | 7 days free, full feature access (all insights, unlimited expenses) |
| **After trial** | One-time purchase to unlock full version permanently |
| **One-time price** | Rp 149.000 (validate with Indonesian market) |
| **Payment processor** | Midtrans (Indonesia-native, supports: bank transfer, e-wallet, credit card, BNPL) |
| **No recurring billing** | One-time payment, no subscription |
| **Free tier after trial** | If user doesn't purchase, app reverts to read-only mode (view expenses, no add/edit) |

**Rationale:** 
- 7-day trial removes friction for first-time users; they experience full value before paying
- One-time pricing positions app as trustworthy privacy tool, not data-mining business
- Midtrans is Indonesia-native, familiar to local users
- Read-only mode post-trial preserves data but encourages purchase without anger

**Trial Flow:**
```
Day 0 (Signup)
  ↓ Full access enabled
Days 1–7
  ↓ User experiences all features
Day 8 (Trial expires)
  ↓ App shows paywall: "Trial ended. Unlock for Rp 149.000"
  ↓ User can either:
    • Pay → unlock permanently
    • Skip → enter read-only mode (view only, no add/edit)
```

**Read-Only Mode (Post-Trial, Unpaid):**
- View dashboard and all expenses
- View trends and insights
- Search and filter
- **Cannot:** add expense, edit expense, delete expense, change budgets
- Encourages purchase: user sees their data but can't act on it

---

## 5. User Stories

### Onboarding & Trial
- Create account with email + password; password never leaves device in plaintext
- Receive 12-word BIP-39 recovery phrase; must confirm 3 random words before proceeding
- Invite partner via one-time pairing code (6-digit + QR); ephemeral ECDH key exchange
- Enable biometric unlock (Face ID / fingerprint) after account creation; DEK stored in secure enclave, biometric gates access
- **Trial:** Immediately granted full feature access for 7 days
- **Trial counter:** Dashboard shows "Trial expires in X days" banner during trial period

### Expense Management (Trial & Paid Users)
- Add expense: amount (IDR), date, category, notes, optional receipt photo
- On-device OCR via ML Kit pre-fills amount and merchant from receipt photo
- Category auto-suggested from merchant name (rule-based on-device matching)
- Edit or delete any household expense
- See who added each expense (self vs. partner)
- Soft-delete with sync-safe tombstone

### Dashboard (Trial & Paid Users)
- Monthly total spending (current month default)
- Spending by category (bar or donut chart)
- Monthly trend — last 6 months
- Switch between months
- All computed from local decrypted cache

### Budgeting (Trial & Paid Users)
- Set monthly limit per category
- Set overall monthly household budget
- In-app alert at 80% and 100% of any limit (computed on sync / app open)
- Budget data encrypted same as expense records

### Search & Filter (Trial & Paid Users)
- Full-text search on decrypted local data
- Filter by: date range, category, amount range, added by (self / partner)

### Smart Insights & Intelligence (Trial & Paid Users)
- Category auto-suggestion based on merchant name or notes (rule-based matching; e.g., "Indomaret" → Groceries)
- Monthly spending trend comparison (month-over-month % change on dashboard)
- Anomaly detection on individual expenses (flagged if > 2σ from category average)
- Budget health indicator (on-track / at-risk / exceeded per category)
- All insights computed from local decrypted data; zero server involvement

### Sync (Trial & Paid Users)
- Realtime sync via Supabase Realtime when online
- Full pull on app launch (records with `updated_at > last_sync_at`)
- Last-write-wins conflict resolution by server timestamp
- Conflicted records flagged for user review
- Fully functional offline; changes queued and synced on reconnect

### Key Recovery & Device Management (Trial & Paid Users)
- **Primary recovery:** 12-word BIP-39 phrase → regenerates master key on new device
- **Partner recovery:** if phrase lost, partner can re-authorize new device via QR approval on their phone
- **Multi-device:** add a second device (e.g., tablet) by scanning QR from existing authorized device
- **Biometric:** Face ID / fingerprint unlocks app; PIN fallback if biometric fails
- **Explicit warning at onboarding:** if all devices lost AND phrase lost, data is permanently unrecoverable

### Payment & Upgrade (Post-Trial)
- **Trial expiry (Day 8):** Paywall shown: "Your 7-day trial has ended. Unlock full version for Rp 149.000"
- **Payment flow:** User taps "Unlock" → Midtrans Snap UI opens → user selects payment method → completes transaction
- **Payment methods supported:** Bank transfer, e-wallet (GCash, GoPay, OVO, Dana), credit card, BNPL
- **Success flow:** Payment confirmed via webhook → app unlocks premium features → both devices sync updated status
- **Failed/cancelled payment:** User can retry anytime; dismisses paywall to view read-only mode

### Read-Only Mode (Post-Trial, Unpaid Users)
- **Allowed:** View all expenses, dashboard, trends, search, filter, insights
- **Blocked:** Add expense, edit expense, delete expense, create/edit budgets
- **UI indication:** Dimmed "Add Expense" button with tooltip: "Upgrade to add expenses"
- **Easy upgrade path:** Tap dimmed button → Paywall shown → Midtrans checkout
- **Sync:** Continues to sync read-only data (expenses added by partner still visible)

---

## 6. Expense Categories (MVP)

| # | Category | Icon |
|---|---|---|
| 1 | Food & Dining | 🍽️ |
| 2 | Groceries | 🛒 |
| 3 | Child | 👶 |
| 4 | Transport | 🚗 |
| 5 | Insurance | 🛡️ |
| 6 | Utilities | 💡 |
| 7 | Entertainment | 🎬 |
| 8 | Shopping | 🛍️ |
| 9 | Travel | ✈️ |
| 10 | Medical | 🏥 |
| 11 | Education | 📚 |
| 12 | Investment | 📈 |
| 13 | Other | 📦 |

Category renaming supported. Add/remove in V2.

---

## 7. Encryption Architecture

### 7.1 Key Hierarchy

```
User Password
     ↓ Argon2id (memory: 64MB, iterations: 3, parallelism: 1)
Master Key (256-bit)
     ↓ HKDF
  ┌─────────────────────┬──────────────────┐
  DEK (AES-256-GCM)    KEK (wraps DEK)    Auth Token Key
  encrypts records      stored on server   HMAC for auth
```

Password change only re-wraps DEK with new KEK — no re-encryption of all records.

### 7.2 Household Key Sharing (Partner Pairing)

1. Device A generates pairing code + ephemeral ECDH keypair
2. Device B scans QR or enters code → ECDH shared secret derived on both sides
3. Device A wraps household DEK with shared secret → uploads wrapped key to Supabase
4. Device B downloads, unwraps, stores DEK in secure enclave
5. Pairing code expires after 10 minutes or first use
6. Same flow used for adding additional devices

### 7.3 Encrypted Record Structure (Supabase)

```
expenses table:
  id              uuid          — plaintext (sync)
  household_id    uuid          — plaintext (RLS)
  created_by      uuid          — plaintext (attribution)
  created_at      timestamptz   — plaintext (audit)
  updated_at      timestamptz   — plaintext (conflict resolution)
  payload         text          — AES-256-GCM ciphertext
  iv              text          — 12-byte nonce, per record
  receipt_url     text          — nullable, points to encrypted blob in Storage
  is_deleted      bool          — tombstone for sync
```

Decrypted payload JSON: `{ amount_idr, category_id, notes, merchant, date, receipt_path }`

### 7.4 Receipt Images

Encrypted on-device with AES-256-GCM before upload to Supabase Storage. Server stores opaque binary. Receipt path lives inside encrypted payload.

### 7.5 Biometric Unlock

- On first login, DEK stored in iOS Keychain (with biometric constraint) / Android Keystore (with `BIOMETRIC_STRONG`)
- App open → biometric prompt → DEK released from secure enclave to memory
- PIN fallback stored with same hardware binding
- DEK never written to disk in plaintext

---

## 8. Tech Stack

| Layer | Technology |
|---|---|
| Mobile framework | Flutter 3.x |
| State management | Riverpod 2.x |
| Local database | Drift (SQLite) |
| Encryption | `pointycastle` + `cryptography` (Dart) |
| Key derivation | Argon2id |
| Secure key storage | `flutter_secure_storage` |
| Biometric | `local_auth` |
| Backend | Supabase (Postgres + Realtime + Auth + Storage) |
| OCR | Google ML Kit (`google_mlkit_text_recognition`) |
| Recovery phrase | BIP-39 (Dart) |
| Payments | Google Play Billing + Apple StoreKit (one-time purchase) |
| On-device insights | Custom Dart logic (merchant tagging, anomaly detection) |

**No LLM libraries in MVP.** All intelligence is rule-based and statistical.

---

## 9. Payment Architecture & Flow

### 9.1 Trial & Subscription Status

Every household has a subscription status tracked in Supabase:

```
subscription_status: 'trial' | 'active' | 'expired'
trial_started_at: timestamp
trial_expires_at: timestamp (trial_started_at + 7 days)
unlocked_at: timestamp (when payment completed)
```

On app launch, the app checks:
```dart
if (now < trial_expires_at) {
  // Trial active, unlock all features
} else if (subscription_status == 'active') {
  // Paid, unlock all features
} else {
  // Trial expired, unpaid → read-only mode
}
```

### 9.2 Payment Flow (User Perspective)

```
Day 0–7: Full access, trial banner shown
Day 8 (midnight): Trial expires
     ↓
Paywall shown: "Trial ended. Unlock Rp 149.000"
     ↓
User taps "Unlock"
     ↓
Midtrans Snap UI opens (bank transfer, e-wallet, credit card, BNPL)
     ↓
User completes payment
     ↓
Webhook confirms
     ↓
subscription_status updated to 'active'
     ↓
Both devices sync → full access restored
```

### 9.3 Technical Flow

**Step 1: Client initiates payment**

```dart
// Flutter
// User taps "Unlock" button on paywall
final response = await supabase.functions.invoke(
  'create-payment-transaction',
  body: {
    'household_id': householdId,
    'user_email': userEmail,
  },
);

final token = response.data['token'];

// Open Midtrans Snap UI
await midtrans.startPaymentUiFlow(
  context: context,
  token: token,
);
```

**Step 2: Backend creates Midtrans transaction**

```javascript
// Supabase Edge Function: create-payment-transaction
import midtransClient from 'midtrans-client';

const snap = new midtransClient.Snap({
  isProduction: false, // switch to true for production
  serverKey: Deno.env.get('MIDTRANS_SERVER_KEY'),
  clientKey: Deno.env.get('MIDTRANS_CLIENT_KEY'),
});

const transaction = await snap.createTransaction({
  transaction_details: {
    order_id: `order-${householdId}-${Date.now()}`,
    gross_amount: 149000,
  },
  customer_details: {
    email: userEmail,
    first_name: 'User',
  },
  item_details: [
    {
      id: 'unlock-full-version',
      price: 149000,
      quantity: 1,
      name: 'Full Version Unlock (One-Time)',
    },
  ],
  callbacks: {
    finish: 'app://payment/success',
    error: 'app://payment/error',
    pending: 'app://payment/pending',
  },
});

return {
  token: transaction.token,
  redirect_url: transaction.redirect_url,
};
```

**Step 3: User completes payment on Midtrans Snap**

Midtrans handles:
- Payment method selection (bank, e-wallet, credit card, BNPL)
- Card/account authentication
- OTP/2FA if required
- Transaction confirmation

**Step 4: Midtrans sends webhook to backend**

```javascript
// Supabase Edge Function: handle-midtrans-webhook
async function verifyMidtransSignature(body, serverKey) {
  const crypto = await import('https://deno.land/std/hash/mod.ts');
  const hash = await crypto.sha512(
    body.transaction_id + 
    body.status_code + 
    body.gross_amount + 
    serverKey
  );
  return hash === body.signature;
}

// Webhook handler
const isValid = await verifyMidtransSignature(req.body, process.env.MIDTRANS_SERVER_KEY);
if (!isValid) {
  return res.status(401).json({ error: 'Invalid signature' });
}

// Check for duplicate (idempotency)
const existing = await supabase
  .from('payment_transactions')
  .select('id')
  .eq('midtrans_transaction_id', req.body.transaction_id)
  .single();

if (existing) {
  // Already processed
  return res.status(200).json({ ok: true });
}

// New transaction
if (req.body.transaction_status === 'settlement') {
  // Payment successful
  
  // 1. Record transaction
  await supabase.from('payment_transactions').insert({
    household_id: req.body.order_id.split('-')[1], // extract from order_id
    midtrans_transaction_id: req.body.transaction_id,
    midtrans_order_id: req.body.order_id,
    amount_idr: req.body.gross_amount,
    transaction_status: 'settlement',
    payment_method: req.body.payment_type,
    settled_at: new Date(),
  });

  // 2. Update household subscription
  await supabase
    .from('households')
    .update({
      subscription_status: 'active',
      unlocked_at: new Date(),
      payment_transaction_id: req.body.transaction_id,
    })
    .eq('id', req.body.order_id.split('-')[1]);

  // 3. (Optional) Send email confirmation to user
  // await sendEmail(userEmail, 'Payment Confirmed', ...);
}

return res.status(200).json({ ok: true });
```

**Step 5: Client syncs household status**

```dart
// Flutter
// On app resume or sync, fetch latest household status
final household = await supabase
  .from('households')
  .select('subscription_status')
  .single();

if (household['subscription_status'] == 'active') {
  // Unlock full features
  state = state.copyWith(isPremium: true);
  // Close paywall
  Navigator.pop(context);
  // Show success message
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('✓ Full version unlocked! Enjoy unlimited expenses.')),
  );
}
```

### 9.4 Read-Only Mode (Post-Trial, Unpaid)

Once trial expires and user hasn't paid:

**Allowed actions:**
- View expenses (all, searchable)
- View dashboard and trends
- View budgets
- View insights
- Search and filter
- Sync (receive updates from partner)

**Blocked actions:**
- Add expense → button dimmed, tapping shows paywall
- Edit expense → locked, tap shows paywall
- Delete expense → locked
- Edit budget → locked

**UI:**

```
Dashboard (Read-Only Mode)
┌─────────────────────────────────┐
│  ⚠️ Trial Ended                  │
│  Unlock full version for         │
│  Rp 149.000 one-time payment     │
│                                 │
│  [Unlock Now] [Remind Later]    │
├─────────────────────────────────┤
│  Monthly Spending: Rp 5.2M       │
│  [locked for editing]            │
├─────────────────────────────────┤
│  Food: Rp 1.8M (locked)         │
│  Transport: Rp 900k (locked)     │
│  ...                             │
├─────────────────────────────────┤
│  [+ Add Expense] ← dimmed        │
│  "Upgrade to add expenses"       │
└─────────────────────────────────┘
```

### 9.5 Database Schema for Payments

```sql
-- Households table (updated)
CREATE TABLE households (
  id uuid PRIMARY KEY,
  created_at timestamptz DEFAULT NOW(),
  name text,
  
  -- Subscription management
  subscription_status text NOT NULL DEFAULT 'trial',
    -- 'trial' | 'active' | 'expired'
  
  trial_started_at timestamptz DEFAULT NOW(),
  trial_expires_at timestamptz DEFAULT (NOW() + INTERVAL '7 days'),
  
  -- Payment info
  unlocked_at timestamptz,
    -- When user purchased (NULL if unpaid)
  
  payment_transaction_id text UNIQUE,
    -- Reference to Midtrans transaction ID
  
  cancelled_at timestamptz
    -- For future cancellation (soft delete)
);

-- Audit trail for all transactions
CREATE TABLE payment_transactions (
  id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  household_id uuid NOT NULL REFERENCES households(id) ON DELETE CASCADE,
  
  -- Midtrans reference
  midtrans_transaction_id text UNIQUE NOT NULL,
  midtrans_order_id text NOT NULL,
  
  -- Amount and status
  amount_idr integer NOT NULL,
  currency text DEFAULT 'IDR',
  transaction_status text NOT NULL,
    -- 'pending' | 'settlement' | 'deny' | 'cancel' | 'expire'
  
  payment_method text,
    -- 'transfer_bank' | 'credit_card' | 'gopay' | 'ovo' | 'dana' | etc.
  
  -- Timestamps
  created_at timestamptz DEFAULT NOW(),
  settled_at timestamptz,
  webhook_received_at timestamptz,
  
  CONSTRAINT valid_transaction_status 
    CHECK (transaction_status IN ('pending', 'settlement', 'deny', 'cancel', 'expire'))
);

-- Indexes for performance
CREATE INDEX idx_households_subscription_status 
  ON households(subscription_status);
CREATE INDEX idx_households_trial_expires_at 
  ON households(trial_expires_at);
CREATE INDEX idx_payment_transactions_household_id 
  ON payment_transactions(household_id);
CREATE INDEX idx_payment_transactions_status 
  ON payment_transactions(transaction_status);
```

### 9.6 Row Level Security (Payments)

```sql
-- Users can read payment status of their household
CREATE POLICY "read_household_payment_status"
  ON households FOR SELECT
  USING (
    id IN (
      SELECT household_id FROM household_members 
      WHERE user_id = auth.uid()
    )
  );

-- Only backend (service_role) can update subscription status
CREATE POLICY "update_subscription_via_service"
  ON households FOR UPDATE
  USING (auth.role() = 'service_role')
  WITH CHECK (auth.role() = 'service_role');

-- Users can view payment history of their household
CREATE POLICY "read_payment_transactions"
  ON payment_transactions FOR SELECT
  USING (
    household_id IN (
      SELECT household_id FROM household_members 
      WHERE user_id = auth.uid()
    )
  );
```

### 9.7 Security Considerations

**1. Webhook Signature Verification**

Always verify Midtrans webhooks to prevent fraud:

```dart
// Verification is done in backend Edge Function before updating DB
// See: handle-midtrans-webhook function above
```

**2. Idempotency**

Webhook might be delivered multiple times. Check `midtrans_transaction_id` uniqueness:

```sql
CREATE UNIQUE INDEX idx_unique_midtrans_id 
  ON payment_transactions(midtrans_transaction_id);
```

**3. Trial Expiry Logic**

Run daily job (Supabase cron) to mark expired trials:

```javascript
// Scheduled function: mark-expired-trials
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(
  Deno.env.get('SUPABASE_URL'),
  Deno.env.get('SUPABASE_SERVICE_ROLE_KEY'),
);

await supabase
  .from('households')
  .update({ subscription_status: 'expired' })
  .eq('subscription_status', 'trial')
  .lt('trial_expires_at', new Date().toISOString());

console.log('Expired trials marked');
```

Or check client-side (simpler for MVP):
```dart
// On app open, check if trial expired
if (now > trialExpiresAt && subscriptionStatus == 'trial') {
  subscriptionStatus = 'expired';
  // Show paywall
}
```

---

## 9. Smart Insights Implementation (MVP)

### 9.1 Category Auto-Tagging

Rule-based merchant → category mapping. Examples:

```dart
const merchantRules = {
  'groceries': ['indomaret', 'alfamart', 'carrefour', 'giant', 'hypermart'],
  'transport': ['spbu', 'pertamina', 'gojek', 'grab', 'kereta'],
  'food': ['mcdonalds', 'kfc', 'pizza hut', 'warung', 'resto'],
  'utilities': ['pln', 'pam', 'telkom', 'indosat', 'xl'],
  'shopping': ['uniqlo', 'h&m', 'mall'],
};
```

When user enters merchant name or we extract it via OCR, app performs case-insensitive substring match and suggests category. User can override.

**Storage:** Merchant rules bundled in app (~5KB JSON); no network call.

### 9.2 Anomaly Detection

For each category, compute rolling average and standard deviation from local expense history.

```
Food expenses this month: [80k, 75k, 120k, 90k, 75k]
Average: 88k
Std Dev: 16k
New expense: 200k
Detection: 200k > (88k + 2×16k) → Flag as anomaly
Alert: "This food expense is 2.3x your average"
```

**Computation:** On-device Dart, runs when viewing expense or dashboard; < 10ms for typical household.

### 9.3 Monthly Trend

Compare current month spending by category to previous month:

```
Food (this month): 1.2M
Food (last month): 800k
Change: +50% ↑
```

Displayed on dashboard as simple percentage or chart. All computed locally from decrypted Drift cache.

### 9.4 Budget Health

For each category with a set budget, compute:

```
Budget: 2M / month
Spent so far: 1.8M (current month)
Health: 90% — "At risk"
Alert: Shown on dashboard + in-app notification
```

Real-time; no server computation.

---

## 10. Screen Map

```
App
├── Onboarding
│   ├── Welcome
│   ├── Create Account
│   ├── Recovery Phrase (display + confirmation)
│   ├── Biometric Setup
│   └── Invite Partner (QR + code)
├── Auth
│   ├── Biometric / PIN Unlock
│   ├── Login (returning user, new device)
│   └── Account Recovery (12-word phrase)
└── Main (Bottom Nav: 4 tabs)
    ├── Dashboard
    │   ├── Monthly summary
    │   ├── Category breakdown with trend indicators
    │   ├── Budget health badges
    │   ├── Anomalies summary
    │   └── 6-month trend chart
    ├── Expenses
    │   ├── Transaction list (with anomaly flags)
    │   ├── Search + Filter
    │   └── Expense Detail (with category suggestion confidence)
    ├── Add Expense (FAB → bottom sheet)
    │   ├── Manual entry (with category suggestion)
    │   └── OCR receipt scan (pre-fills amount + merchant)
    └── Settings
        ├── Budget Limits
        ├── Categories (rename)
        ├── Devices (view + revoke)
        ├── Recovery Phrase (re-display)
        ├── Biometric toggle
        ├── Unlock Full Version (purchase)
        └── Danger Zone (delete account + data)
```

---

## 11. Out of Scope for MVP

| Feature | Timeline | Notes |
|---|---|---|
| **LLM-based AI assistant** | V2 | On-device Gemini Nano + optional user API key |
| **Natural language expense entry** | V2 | "Add 85k lunch today" → parsed by LLM |
| **Custom merchant tagging** | V2 | Allow users to define their own rules |
| **Multiple payment methods config** | V2 | MVP uses Midtrans fixed, V2 allows Stripe/PayPal |
| **Refunds** | V3+ | No refund support MVP; all one-time purchases final |
| **Subscription pause / gift codes** | V3+ | Not in MVP scope |
| Server-side OCR | V3+ | Breaks zero-knowledge |
| CRDT conflict resolution | V2+ | Last-write-wins sufficient for 2 users |
| More than 2 users | V2 |
| Multi-currency | IDR only |
| Custom categories (add/remove) | V2 |
| Recurring expenses | V2 |
| CSV / PDF export | V2 |
| Push notifications for budget | V3+ | Requires trusted compute layer |

**Note on read-only mode blocking:** Add Expense, Edit Expense, Delete Expense, and Create/Edit Budgets are blocked in read-only mode (post-trial, unpaid). Sync continues in read-only mode so unpaid users can see partner's additions.

---

## 12. Non-Functional Requirements

| Requirement | Target |
|---|---|
| Encryption | AES-256-GCM |
| Key derivation | Argon2id, 64MB memory |
| App launch to usable | < 2 seconds (local-first) |
| Sync latency (online) | < 3 seconds |
| Offline | Full read/write (trial/paid users), read-only (unpaid) |
| Receipt image max | 5MB pre-encryption |
| Recovery phrase | 12 words, BIP-39 |
| Pairing code expiry | 10 min or first use |
| Trial period | Exactly 7 days from account creation |
| Payment processing latency | Webhook received within 30s of transaction settlement |
| Paywall response time | < 500ms from trial expiry check |
| Dashboard render (read-only) | < 500ms (even with 1000 expenses) |
| Anomaly detection | < 10ms per expense |
| Memory footprint (idle) | < 60MB |
| PCI compliance | Zero credit card data handled by app (delegated to Midtrans) |

---

## 13. Open Questions

| # | Question | Recommendation |
|---|---|---|
| 1 | App name | TBD — consider something that signals privacy + couple/family |
| 2 | One-time price point | Rp 149.000 suggested; validate against Indonesian competitors |
| 3 | Trial period refund policy | No refunds for paid unlock after trial (clear in T&C) |
| 4 | Merchant rules expansion | Curate manually for MVP; crowdsource in V2 |
| 5 | Anomaly sensitivity | Fixed at 2σ for MVP; configurable in V2 |
| 6 | Trial expiry notification | In-app banner 3 days before expiry? (Consider UX) |
| 7 | Grace period after trial | Show paywall immediately on expiry, or 1-day grace period? (Recommend immediate) |
| 8 | Midtrans sandbox credentials | Obtain from Midtrans during development |
| 9 | Webhook IP whitelisting | Whitelist Midtrans webhook IPs in Supabase Edge Functions |
| 10 | Payment analytics | Track: conversion rate (trial → paid), failed transactions, refund rate |

---

## 14. Success Metrics (Post-Launch)

| Metric | Target |
|---|---|
| **Conversion** | Trial → One-time purchase conversion rate ≥ 10–15% |
| **Retention** | 30-day active users ≥ 40% of signups |
| **Retention** | 90-day active users ≥ 20% of signups |
| **Retention** | Paid users (post-purchase) ≥ 95% retention (low churn expected) |
| **Sync accuracy** | Zero data loss in conflict scenarios |
| **Privacy** | Zero known breaches or zero-knowledge compromises |
| **Performance** | P50 dashboard load < 500ms across device tiers |
| **Payment success** | ≥ 98% of Midtrans transactions settle without error |
| **Payment time-to-settle** | Median 5 minutes from payment to webhook confirmation |
| **Support tickets** | Payment-related issues < 5% of total support volume |

---
