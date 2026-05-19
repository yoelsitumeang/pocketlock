# Development Roadmap — PocketLock Mobile App
## Screen-by-Screen Implementation Guide (4-Week Timeline)

---

## Overview

**Total Screens:** 30+  
**Sprint Duration:** 4 weeks (2 developers working in parallel)  
**Frontend Tech:** Flutter + Riverpod + Drift  
**Backend Integration:** Supabase (Auth, Database, Realtime, Storage)

---

## Phase 1: Foundation & Setup (Week 1 — 3–4 days)

### Goals
- Set up Flutter project structure
- Configure design tokens and theme
- Create reusable component library
- Set up Riverpod providers for state management
- Initialize Supabase client

### Tasks

**1.1 Project Initialization**
```bash
flutter create pocketlock
# Add all dependencies from pubspec.yaml
flutter pub get
```
- [ ] Create folder structure as per `flutter_project_setup.md`
- [ ] Copy `theme.dart` to `lib/config/theme.dart`
- [ ] Copy `components.dart` to `lib/core/widgets/components.dart`
- [ ] Create `lib/main.dart` with app initialization
- [ ] Configure Flutter for iOS/Android icons and app name

**1.2 Configuration Files**
- [ ] Create `lib/config/routes.dart` with GoRouter setup
- [ ] Create `lib/config/app_config.dart` with API endpoints
- [ ] Create `lib/core/constants/app_constants.dart`
- [ ] Create `lib/core/constants/category_constants.dart`
- [ ] Create `.env.example` and `.env` files (Supabase credentials)

**1.3 Core Services Setup**
- [ ] `lib/core/encryption/encryption_service.dart` — AES-256-GCM
- [ ] `lib/core/encryption/key_derivation_service.dart` — Argon2id
- [ ] `lib/core/encryption/secure_storage_service.dart` — Flutter Secure Storage wrapper
- [ ] `lib/core/encryption/biometric_service.dart` — Face ID / Fingerprint
- [ ] `lib/core/networking/dio_client.dart` — HTTP client with interceptors
- [ ] `lib/core/utils/validators.dart` — Email, password, recovery phrase validators
- [ ] `lib/core/utils/formatters.dart` — Currency, date formatters
- [ ] `lib/core/utils/logger.dart` — Logging utility

**1.4 Riverpod Providers Setup**
- [ ] `lib/features/auth/presentation/providers/auth_provider.dart` — Auth state
- [ ] `lib/features/app/providers/app_state_provider.dart` — Global app state
- [ ] `lib/features/app/providers/connectivity_provider.dart` — Online/offline status
- [ ] `lib/features/app/providers/theme_provider.dart` — Light/dark mode toggle

**Deliverable:** Skeleton app runs on iOS/Android with theme system working.

---

## Phase 2: Authentication & Onboarding (Week 1–2 — Days 3–5)

**Developer 1 focuses on Auth**

### Screens to Build (9 screens)

#### 2.1 Welcome Screen
**File:** `lib/features/auth/presentation/pages/welcome_page.dart`

**Components:**
- App logo (centered)
- Tagline: "Track together. Trust no one else."
- Abstract encrypted-data visual pattern (SVG or Canvas)
- Two buttons: "Create Account" (primary) + "I Have an Account" (ghost)
- Security badge at bottom: "🔒 End-to-end encrypted"

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `welcome_page.dart`
- [ ] Use `PrimaryButton` and `GhostButton` from components
- [ ] Add navigation to create account / login
- [ ] Add background animation (optional: fade-in)
- [ ] Test on both light and dark modes

---

#### 2.2 Create Account Page
**File:** `lib/features/auth/presentation/pages/create_account_page.dart`

**Components:**
- Header: "Create Your Account"
- Email input field (with validation)
- Password input field (with show/hide toggle)
- Password strength indicator (linear progress bar)
- Helper text: "Your password never leaves this device..."
- "Create Account" button (primary)
- "I Already Have an Account" link

**Logic:**
- Email validation (email format)
- Password validation (min 8 chars, complexity)
- Real-time password strength calculation
- Call `AuthRepository.createAccount(email, password)` → derives key locally
- Show loading state during account creation

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Create `create_account_page.dart`
- [ ] Use `TextInputField` and `PasswordInputField` components
- [ ] Implement password strength indicator (color-coded)
- [ ] Add validation messages
- [ ] Call Supabase Auth to create user
- [ ] On success → navigate to recovery phrase page
- [ ] On error → show error banner

---

#### 2.3 Recovery Phrase Display Page
**File:** `lib/features/auth/presentation/pages/recovery_phrase_page.dart`

**Components:**
- Header: "Save Your Recovery Phrase"
- Warning banner: "Write these 12 words on paper. We cannot recover this."
- 12-word grid (4 columns × 3 rows)
- Each word: numbered, monospace font, semi-transparent background
- "I've Written It Down" button (primary, disabled until user confirms checkbox)
- Checkbox: "I have securely saved my recovery phrase"

**Logic:**
- Generate BIP-39 12-word phrase on device
- Store locally in secure storage (encrypted)
- Display words clearly
- Require explicit acknowledgment before proceeding

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `recovery_phrase_page.dart`
- [ ] Use `bip39` package to generate phrase
- [ ] Create custom `RecoveryPhraseGrid` widget
- [ ] Implement confirmation checkbox
- [ ] Store phrase in secure storage
- [ ] Navigate to confirmation page on success

---

#### 2.4 Recovery Phrase Confirmation Page
**File:** `lib/features/auth/presentation/pages/recovery_confirm_page.dart`

**Components:**
- Header: "Confirm Your Recovery Phrase"
- Instruction: "Tap the correct word for each position"
- 3 random word positions to confirm (e.g., "Word #3")
- For each position: 4 word options (1 correct + 3 random)
- Word options as tappable chips
- Progress indicator (showing 1/3, 2/3, 3/3)
- "Confirm" button (enabled only when all 3 correct)

**Logic:**
- Select 3 random positions from the 12-word phrase
- For each position, generate 3 wrong words from BIP-39 list
- Validate user selections
- Scramble button order on each attempt
- Show error message if incorrect, allow retry

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Create `recovery_confirm_page.dart`
- [ ] Create `RecoveryWordOptions` widget
- [ ] Implement random word generation
- [ ] Track correct answers
- [ ] Show progress indicator
- [ ] On success → navigate to biometric setup

---

#### 2.5 Biometric Setup Page
**File:** `lib/features/auth/presentation/pages/biometric_setup_page.dart`

**Components:**
- Header: "Secure Your App"
- Large fingerprint/face icon (abstract illustration)
- Text: "Use Face ID / Fingerprint to unlock instead of password"
- "Enable Biometric Unlock" button (primary)
- "Skip for Now" link
- Note at bottom: "You can enable this in Settings later"

**Logic:**
- Check if device supports biometrics using `local_auth`
- If yes: request biometric enrollment
- On success: store DEK in iOS Keychain / Android Keystore with biometric constraint
- If skipped: mark biometric as "not set up" (show banner in settings later)

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `biometric_setup_page.dart`
- [ ] Import `local_auth` package
- [ ] Implement biometric availability check
- [ ] Call `authenticateWithBiometrics()`
- [ ] On success → store DEK with biometric constraint
- [ ] Navigate to invite partner page

---

#### 2.6 Invite Partner Page
**File:** `lib/features/auth/presentation/pages/invite_partner_page.dart`

**Components:**
- Header: "Invite Your Partner"
- QR code display (large, centered, teal-accented)
- OR divider
- 6-digit pairing code (large, monospace, spaced: "4 8 2 7 1 5")
- Countdown timer: "Expires in 9:47"
- Instruction text: "Your partner scans this QR or enters this code"
- "Share Code" button (opens native share sheet)
- "Skip — I'll do this later" link

**Logic:**
- Generate ephemeral ECDH keypair on device
- Generate 6-digit pairing code (random)
- Generate QR code containing: pairing code + ephemeral public key
- Set expiry timer (10 minutes)
- On skip: allow user to invite later from settings
- On share: open system share sheet with pairing code

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Create `invite_partner_page.dart`
- [ ] Use `qr_flutter` package for QR generation
- [ ] Implement timer countdown
- [ ] Generate ECDH keypair (pointycastle)
- [ ] Implement share button (opens share sheet)
- [ ] On skip → navigate to dashboard
- [ ] On partner scan → wait for pairing webhook

---

#### 2.7 Partner Joining Page (Device B)
**File:** `lib/features/auth/presentation/pages/partner_join_page.dart`

**Components:**
- Header: "Join a Household"
- Camera viewfinder for QR scanning (with frame overlay)
- OR divider (below camera)
- 6-digit pairing code input field (large, monospace, auto-advancing digits)
- "Join" button
- Explanation: "You'll share encrypted expense data with your partner"

**Logic:**
- Use `camera` package for QR scanning
- Parse QR code → extract pairing code + partner's ephemeral public key
- Alternatively: accept manual 6-digit code entry
- Validate code against backend
- Perform ECDH key exchange to derive shared secret
- Request wrapped household key from backend
- Unwrap key using shared secret
- Store household key in secure storage
- Create household_members record

**Estimated Time:** 4 hours

**Checklist:**
- [ ] Create `partner_join_page.dart`
- [ ] Set up camera with QR scanning
- [ ] Implement manual code input (auto-advancing)
- [ ] Create QR parser
- [ ] Implement ECDH key exchange
- [ ] Call backend to get wrapped key
- [ ] Unwrap and store household key
- [ ] Navigate to dashboard on success

---

#### 2.8 Biometric Unlock Page
**File:** `lib/features/auth/presentation/pages/biometric_unlock_page.dart`

**Components:**
- Minimalist screen
- App logo centered at top
- Large pulsing fingerprint/face icon
- Text: "Unlock with Face ID" / "Unlock with Fingerprint"
- "Use Password Instead" link below
- Subtle background (gradient or pattern)

**Logic:**
- On page load: automatically trigger biometric prompt
- On success: load DEK from secure storage, decrypt expenses
- On failure: show "Use Password Instead" option
- PIN fallback if biometric fails 3 times

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `biometric_unlock_page.dart`
- [ ] Auto-trigger `authenticateWithBiometrics()` on load
- [ ] Handle success/failure
- [ ] Navigate to dashboard on success
- [ ] Navigate to password login on skip

---

#### 2.9 Password Login Page
**File:** `lib/features/auth/presentation/pages/password_login_page.dart`

**Components:**
- Header: "Welcome Back"
- Email input (pre-filled if available)
- Password input
- "Unlock" button (primary)
- "Forgot Password?" link → recovery phrase entry
- "Use a Different Account" link

**Logic:**
- Accept email + password
- Validate inputs
- Call Supabase Auth sign-in
- Derive DEK locally using password + Argon2id
- Decrypt household expenses from local Drift database
- Navigate to dashboard

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `password_login_page.dart`
- [ ] Use `TextInputField` and `PasswordInputField` components
- [ ] Implement email pre-fill
- [ ] Call Supabase Auth
- [ ] Derive DEK locally
- [ ] On success → dashboard
- [ ] On failure → show error

---

#### 2.10 Account Recovery Page
**File:** `lib/features/auth/presentation/pages/account_recovery_page.dart`

**Components:**
- Header: "Recover Your Account"
- Explanation: "Enter your 12-word recovery phrase"
- 12 word input fields (4 × 3 grid)
- Each field: auto-suggests BIP-39 words as user types
- "Recover Account" button

**Logic:**
- User enters 12 recovery phrase words
- Validate each word against BIP-39 list
- If valid: regenerate DEK from phrase
- Request new session from Supabase
- Navigate to dashboard

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `account_recovery_page.dart`
- [ ] Create `RecoveryWordInput` widget with autocomplete
- [ ] Validate words against BIP-39
- [ ] Regenerate DEK from phrase
- [ ] Get new Supabase session
- [ ] On success → dashboard

---

**Phase 2 Deliverable:** Complete auth flow works (signup → recovery phrase → biometric → partner invite → login).

---

## Phase 3: Main App — Dashboard & Expenses (Week 2–3 — Days 6–10)

**Developer 2 focuses on Dashboard & Expenses**

### Screens to Build (8 screens)

#### 3.1 Dashboard — Populated State
**File:** `lib/features/dashboard/presentation/pages/dashboard_page.dart`

**Components:**
- Top app bar: Greeting "Hi Yoel 👋" + Month "May 2026" + sync indicator
- Trial/Paywall banner (if applicable)
- Hero card: Total spending ("Rp 5.247.000") + trend
- Budget health cards: Horizontal scrollable budget chips
- Category breakdown chart (donut or horizontal bar)
- Monthly trend chart (last 6 months)
- Anomalies section (if any)

**Logic:**
- Fetch expenses from Drift (local database)
- Compute total spending for current month
- Compute spending by category
- Compute trend (month-over-month % change)
- Compute anomalies (expenses > 2σ from category average)
- Listen to Supabase Realtime for partner updates
- Automatically decrypt and display partner's expenses

**Estimated Time:** 6 hours

**Checklist:**
- [ ] Create `dashboard_page.dart`
- [ ] Use `HeroCard`, `BudgetProgressBar`, charts from components
- [ ] Implement category breakdown chart (use `fl_chart` or `syncfusion_flutter_charts`)
- [ ] Implement monthly trend chart
- [ ] Create `HeroCard` widget
- [ ] Create `BudgetHealthCards` widget
- [ ] Create `AnomaliesSection` widget
- [ ] Call Riverpod provider to fetch dashboard data
- [ ] Add pull-to-refresh for manual sync

---

#### 3.2 Dashboard — Empty State
**File:** `lib/features/dashboard/presentation/pages/dashboard_empty_page.dart`

**Components:**
- Illustration (couple icon or piggy bank)
- Text: "No expenses yet. Add your first expense!"
- "Add Expense" button (prominent)
- Same top bar as populated state

**Estimated Time:** 1 hour

**Checklist:**
- [ ] Create `dashboard_empty_page.dart`
- [ ] Use empty state illustration
- [ ] Add "Add Expense" button (navigates to add expense flow)

---

#### 3.3 Expenses List
**File:** `lib/features/expenses/presentation/pages/expenses_list_page.dart`

**Components:**
- Top: Search bar + filter chips
- Grouped by date (Today, Yesterday, May 5, etc.)
- Each expense: `ExpenseRow` component
- Swipe actions: Edit (teal), Delete (red)
- Bottom: Monthly total
- Pull-to-refresh

**Logic:**
- Fetch all expenses from Drift
- Group by date (date_trunc to day)
- Listen for changes from partner (Realtime)
- Show loading state while decrypting
- Implement swipe-to-delete/edit

**Estimated Time:** 4 hours

**Checklist:**
- [ ] Create `expenses_list_page.dart`
- [ ] Use `ExpenseRow` component
- [ ] Implement date grouping
- [ ] Implement swipe actions
- [ ] Add pull-to-refresh
- [ ] Call Riverpod provider for expenses list
- [ ] Implement infinite scroll (if 100+ expenses)

---

#### 3.4 Expenses — Search & Filter Expanded
**File:** `lib/features/expenses/presentation/pages/expenses_search_filter_page.dart`

**Components:**
- Search input (focused, keyboard visible)
- Date range picker (From — To)
- Category multi-select (emoji chips)
- Amount range (Min — Max inputs)
- Added by filter: All / Me / Partner
- "Apply Filters" button
- "Clear All" link

**Logic:**
- Real-time filtering as user types/selects
- Persist filter state in Riverpod provider
- Apply filters to expenses list

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Create `expenses_search_filter_page.dart`
- [ ] Implement search input with real-time filtering
- [ ] Implement date range picker
- [ ] Implement category multi-select
- [ ] Implement amount range filters
- [ ] Add "Apply Filters" logic

---

#### 3.5 Expense Detail Page
**File:** `lib/features/expenses/presentation/pages/expense_detail_page.dart`

**Components:**
- Back button
- Category emoji + name (header)
- Large amount display (monospace)
- Date + time
- Merchant/Notes text
- Added by: Partner name + avatar
- Receipt image (tappable thumbnail, opens full-screen viewer)
- Anomaly badge (if flagged)
- Edit button (bottom) — disabled if read-only
- Delete button (red, bottom) — disabled if read-only

**Logic:**
- Display full expense details
- Show receipt image in full-screen modal on tap
- Edit → navigates to add expense form (pre-filled)
- Delete → confirmation dialog → soft-delete in Drift + Supabase

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Create `expense_detail_page.dart`
- [ ] Display all expense fields
- [ ] Implement receipt image viewer (full-screen modal)
- [ ] Implement edit flow
- [ ] Implement delete with confirmation
- [ ] Show anomaly badge if applicable
- [ ] Disable edit/delete in read-only mode

---

#### 3.6 Add Expense — Manual Entry
**File:** `lib/features/expenses/presentation/pages/add_expense_page.dart`

**Components:**
- Bottom sheet header: "Add Expense" + drag handle + close button
- Amount input (large, hero, IDR prefix)
- Category selector (emoji chips, auto-suggested)
- Date picker (defaults to Today)
- Merchant/Notes input
- Receipt (optional, "📷 Scan" button)
- "Save Expense" button (bottom)

**Logic:**
- Amount input validation (must be > 0)
- Category auto-suggestion based on merchant name (rule-based)
- Auto-category update as user types merchant
- On save: encrypt expense payload, upload to Supabase, sync to partner
- Show success toast with checkmark animation

**Estimated Time:** 5 hours

**Checklist:**
- [ ] Create `add_expense_page.dart`
- [ ] Use `NumberInputField`, `CategoryChip` components
- [ ] Implement category auto-suggestion logic
- [ ] Implement date picker
- [ ] Implement encryption + upload to Supabase
- [ ] Show loading state while saving
- [ ] Show success animation on completion
- [ ] Navigate back to expenses list

---

#### 3.7 Add Expense — OCR Receipt Scan
**File:** `lib/features/expenses/presentation/pages/add_expense_ocr_page.dart`

**Components:**
- Full-screen camera viewfinder
- Overlay frame: "Align receipt"
- Capture button (large, bottom center)
- Flash toggle (top right)
- Close button (top left)
- After capture: processing overlay + results

**Logic:**
- Open camera using `camera` package
- Capture receipt image
- Use Google ML Kit to extract text + amounts
- Detect merchant name + amount
- Return to manual entry form with pre-filled data
- User can accept or override

**Estimated Time:** 4 hours

**Checklist:**
- [ ] Create `add_expense_ocr_page.dart`
- [ ] Set up camera with overlay
- [ ] Integrate Google ML Kit text recognition
- [ ] Parse OCR results (extract amount, merchant)
- [ ] Show processing indicator
- [ ] Return to manual entry with pre-filled fields
- [ ] Allow user to override

---

#### 3.8 Add Expense — Success State
**File:** Part of `add_expense_page.dart`

**Components:**
- Brief overlay: Teal checkmark expanding + fading
- Toast at bottom: "Expense added ✓"

**Logic:**
- Trigger haptic feedback on save
- Show checkmark animation (300ms)
- Show toast (2 seconds)
- Auto-close bottom sheet
- Refresh expenses list with new item

**Estimated Time:** 1 hour (included in 3.6)

**Checklist:**
- [ ] Animate checkmark on success
- [ ] Show toast notification
- [ ] Auto-close bottom sheet
- [ ] Refresh expenses list

---

**Phase 3 Deliverable:** Full dashboard and expense management working (view, add, search, filter).

---

## Phase 4: Settings, Payment & Polish (Week 3–4 — Days 11–14)

**Both developers work on payment & polish**

### Screens to Build (8 screens)

#### 4.1 Settings Main Page
**File:** `lib/features/settings/presentation/pages/settings_page.dart`

**Components:**
- Profile section: Avatar + email + household + trial/premium badge
- Account section: Budget Limits, Categories
- Security section: Biometric toggle, Recovery Phrase, Manage Devices
- About section: Privacy Policy, Terms, Version
- Danger Zone: Delete Account (red)
- Upgrade card (if unpaid): "Unlock Full Version — Rp 149.000"

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `settings_page.dart`
- [ ] Implement all menu items
- [ ] Create `SettingsSection` component for grouping
- [ ] Navigation to sub-pages

---

#### 4.2 Budget Limits Page
**File:** `lib/features/budgeting/presentation/pages/budget_limits_page.dart`

**Components:**
- Overall household budget input
- Per-category budget inputs (list)
- Each: emoji + category name + input field + toggle
- "Save Budgets" button

**Logic:**
- Fetch current budgets from Drift
- Display category list
- User edits amounts
- On save: encrypt budget payload, upload to Supabase
- Show success toast

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `budget_limits_page.dart`
- [ ] Display all categories with inputs
- [ ] Implement save logic
- [ ] Sync to Supabase

---

#### 4.3 Categories Page
**File:** `lib/features/settings/presentation/pages/category_rename_page.dart`

**Components:**
- List of 13 categories
- Each: emoji + name + edit (pencil) icon
- Tap to inline rename
- Note: "Add/remove categories coming soon"

**Logic:**
- Show category list
- Tap to edit inline
- Validate name (not empty)
- Save to Drift + Supabase

**Estimated Time:** 1 hour

---

#### 4.4 Recovery Phrase Display Page (Re-display)
**File:** `lib/features/settings/presentation/pages/recovery_phrase_display_page.dart`

**Components:**
- Header: "Your Recovery Phrase"
- Warning: "Make sure no one is watching"
- "Show Recovery Phrase" button (requires biometric/PIN)
- After auth: 12-word grid
- Auto-hide after 60 seconds

**Logic:**
- Request biometric/PIN authentication
- Decrypt recovery phrase from secure storage
- Display 12 words
- Auto-hide after 60 seconds

**Estimated Time:** 2 hours

---

#### 4.5 Manage Devices Page
**File:** `lib/features/settings/presentation/pages/device_management_page.dart`

**Components:**
- List of authorized devices
- Each: device name + last active + revoke button
- "Add New Device" button (generate QR)
- "Invite Partner" button (if not linked)

**Logic:**
- Fetch list of devices from Supabase
- Show last active timestamp
- Allow revoke (soft-delete device from account)
- Generate QR for new device pairing

**Estimated Time:** 2 hours

---

#### 4.6 Trial/Expired Paywall Page
**File:** `lib/features/payment/presentation/pages/paywall_page.dart`

**Components:**
- Lock icon at top
- "Your 7-Day Trial Has Ended"
- Feature list (checkmarks)
- Price: "Rp 149.000" (large, bold)
- "Unlock Full Version" button (primary)
- "Continue in Read-Only Mode" link

**Logic:**
- Check subscription status
- If trial expired: show paywall
- On unlock button: navigate to Midtrans checkout
- On continue: go to dashboard (read-only)

**Estimated Time:** 1 hour

**Checklist:**
- [ ] Create `paywall_page.dart`
- [ ] Display feature list
- [ ] Link to payment integration

---

#### 4.7 Payment Processing (Midtrans Integration)
**File:** `lib/features/payment/presentation/pages/payment_processing_page.dart`

**Logic:**
- Call backend: `POST /api/v1/payments/create-transaction`
- Receive Midtrans token
- Initialize Midtrans SDK
- Open `startPaymentUiFlow()` with token
- Wait for result (success / pending / failure)
- On success: verify with backend, update household subscription status
- Navigate to success page

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Integrate `midtrans_sdk` package
- [ ] Create payment repository
- [ ] Call backend to create transaction
- [ ] Open Midtrans Snap UI
- [ ] Handle payment result
- [ ] Verify payment status with backend
- [ ] Update local subscription status

---

#### 4.8 Payment Success Page
**File:** `lib/features/payment/presentation/pages/payment_success_page.dart`

**Components:**
- Large teal checkmark (animated, confetti)
- "Payment Successful!"
- "Full version unlocked forever"
- "Start Tracking" button

**Logic:**
- Celebrate with animation
- Update subscription status in Riverpod
- Navigate to dashboard

**Estimated Time:** 1 hour

---

#### 4.9 Read-Only Mode Indicators
**File:** Part of multiple screens

**Logic:**
- Check subscription status
- Disable: Add Expense FAB, Edit buttons, Delete buttons, Budget edit fields
- Show lock overlay + tooltip on disabled buttons
- Show persistent banner: "Read-only mode — Upgrade to unlock"
- Allow viewing all data (read-only)

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Add subscription check to dashboard
- [ ] Disable FAB if read-only
- [ ] Disable edit/delete buttons if read-only
- [ ] Show persistent banner
- [ ] Show lock overlays on disabled buttons

---

**Phase 4 Deliverable:** Complete settings, payment integration, and read-only mode working.

---

## Phase 5: Sync, Polish & Testing (Week 4 — Days 15–20)

### Tasks

**5.1 Sync & Real-Time**
- [ ] Implement Supabase Realtime listener
- [ ] Auto-decrypt partner's new expenses
- [ ] Show sync indicator in app bar
- [ ] Implement conflict resolution (last-write-wins)
- [ ] Show conflict badges on affected expenses

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Create `sync_provider.dart`
- [ ] Listen to Supabase Realtime
- [ ] Decrypt partner's encrypted payloads
- [ ] Update Drift database
- [ ] Show sync indicator
- [ ] Implement conflict detection

---

**5.2 Offline Mode**
- [ ] Queue changes while offline
- [ ] Sync when connectivity returns
- [ ] Show offline banner
- [ ] Persist changes locally

**Estimated Time:** 2 hours

**Checklist:**
- [ ] Create `offline_sync_queue.dart`
- [ ] Listen to connectivity changes
- [ ] Queue changes while offline
- [ ] Sync on reconnect
- [ ] Show offline banner

---

**5.3 Error Handling & Edge Cases**
- [ ] Network error screens
- [ ] Encryption/decryption failures
- [ ] Account recovery failures
- [ ] Payment failures
- [ ] Device revocation handling

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Add error screens for common failures
- [ ] Show helpful error messages
- [ ] Provide recovery actions

---

**5.4 Performance Optimization**
- [ ] Optimize Drift queries
- [ ] Lazy-load dashboard charts
- [ ] Implement pagination for expenses list (if 100+)
- [ ] Profile memory usage
- [ ] Reduce app bundle size (tree-shake unused code)

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Profile app performance
- [ ] Optimize slow queries
- [ ] Implement pagination
- [ ] Reduce bundle size

---

**5.5 Testing**
- [ ] Unit tests for services (encryption, validators, formatters)
- [ ] Widget tests for components (buttons, inputs, cards)
- [ ] Integration tests for auth flow
- [ ] Integration tests for expense flow
- [ ] Manual testing on real devices (iOS + Android)

**Estimated Time:** 4 hours

**Checklist:**
- [ ] Write unit tests (40% coverage target)
- [ ] Write widget tests for components
- [ ] Write integration tests for key flows
- [ ] Manual test on iOS (iPhone 14+)
- [ ] Manual test on Android (Pixel 6+)

---

**5.6 Polish & UX**
- [ ] Add animations to page transitions
- [ ] Add haptic feedback to buttons
- [ ] Optimize loading states
- [ ] Add app icons
- [ ] Add splash screen
- [ ] Dark mode consistency check

**Estimated Time:** 3 hours

**Checklist:**
- [ ] Add page transition animations
- [ ] Add haptic feedback
- [ ] Polish loading states
- [ ] Add app icons
- [ ] Add splash screen
- [ ] Check dark/light mode consistency

---

**5.7 App Store Submission Prep**
- [ ] Create app store listings (iOS + Android)
- [ ] Write privacy policy
- [ ] Write terms of service
- [ ] Create screenshots for app stores
- [ ] Build release APK + IPA
- [ ] Test on beta users (TestFlight + Google Play Beta)

**Estimated Time:** 4 hours

**Checklist:**
- [ ] Finalize app store descriptions
- [ ] Create 2–3 screenshots per platform
- [ ] Build release binaries
- [ ] Submit to TestFlight
- [ ] Submit to Google Play beta
- [ ] Wait for feedback

---

**Phase 5 Deliverable:** Fully functional, tested, polished app ready for App Store / Play Store submission.

---

## Development Checklist

### Week 1 ✓
- [x] Project setup
- [x] Auth onboarding (all 9 screens)

### Week 2 ✓
- [x] Dashboard + Expenses (all 8 screens)
- [x] Remaining auth screens (partner join, recovery, etc.)

### Week 3 ✓
- [x] Settings pages (all 5 screens)
- [x] Payment integration (Midtrans)
- [x] Read-only mode

### Week 4 ✓
- [x] Sync + Realtime
- [x] Testing + Optimization
- [x] Polish + App Store prep
- [x] Beta testing

---

## Key Files to Create (Priority Order)

**High Priority (Week 1):**
1. `lib/config/theme.dart`
2. `lib/core/widgets/components.dart`
3. `lib/main.dart`
4. `lib/config/routes.dart`
5. `lib/core/encryption/encryption_service.dart`
6. `lib/features/auth/presentation/pages/welcome_page.dart`
7. `lib/features/auth/presentation/pages/create_account_page.dart`

**Medium Priority (Week 2):**
8. `lib/features/dashboard/presentation/pages/dashboard_page.dart`
9. `lib/features/expenses/presentation/pages/expenses_list_page.dart`
10. `lib/features/expenses/presentation/pages/add_expense_page.dart`

**Lower Priority (Week 3–4):**
11. `lib/features/settings/presentation/pages/settings_page.dart`
12. `lib/features/payment/presentation/pages/paywall_page.dart`
13. All sync + testing infrastructure

---

## Estimated Effort per Developer

**Developer 1 (Auth):** 25 hours  
**Developer 2 (Dashboard & Expenses):** 20 hours  
**Both (Payment, Sync, Polish):** 15 hours each

**Total:** ~75 developer-hours / 4 weeks = ~19 hours/week per developer

---

This roadmap gives you a clear, week-by-week plan to ship the MVP. Each screen has clear acceptance criteria and estimated time.

**Next Step:** Start with Phase 1 project setup. Let me know if you need help implementing any specific screen!
