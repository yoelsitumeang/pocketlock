# 🚀 PocketLock: From Design to Launch with Claude Code

## You Now Have Everything

You're at a unique inflection point: you have:

1. ✅ **Complete product specification** (PRD v1.3)
2. ✅ **Full design system** (theme.dart + components.dart)
3. ✅ **Week-by-week implementation roadmap** (30+ screens)
4. ✅ **Your custom design** (Couple Expense Tracker.html)
5. ✅ **Laptop capability assessment** (you can ship)
6. ✅ **Claude Code integration guide** (ready to build)

**What this means:** You can go from zero to a shipped app in 4–5 weeks using Claude Code.

---

## The Master Plan

### Phase 0: Setup (Day 1 — 1 hour)
**Your laptop (8GB RAM, upgrading to 16GB recommended)**

```
1. Install Claude Code CLI
2. Set ANTHROPIC_API_KEY
3. Create pocketlock directory
4. Run first Claude Code command (initialize project)
   → Entire project structure created automatically
   → All dependencies added
   → Git initialized
5. Test: flutter run
   → App launches on Android emulator
   ✅ DONE: Ready for Phase 1
```

### Phase 1: Foundation (Day 2–3 — 1 day)
**With Claude Code doing the work**

```
1. Copy design tokens and components
   → theme.dart, components.dart added
2. Create encryption services
   → AES-256-GCM, Argon2id, biometric
3. Set up navigation (GoRouter)
4. Create main.dart and app initialization
5. Run test build
   ✅ DONE: Project infrastructure ready
   TIME: Equivalent to 4 hours manual work
        Claude Code: 30 minutes prompts + 30 min execution
```

### Phase 2: Auth & Onboarding (Days 4–8 — 3 days)
**Build 9 auth screens**

```
SCREENS:
1. welcome_page.dart
2. create_account_page.dart
3. recovery_phrase_page.dart
4. recovery_confirm_page.dart
5. biometric_setup_page.dart
6. invite_partner_page.dart
7. partner_join_page.dart
8. biometric_unlock_page.dart
9. password_login_page.dart

WORKFLOW WITH CLAUDE CODE:
"claude-code: Build all auth screens (Phase 2).
Screens: [list above]
Design: Match Couple Expense Tracker.html
Components: Use components.dart
Colors/Typography: Use theme.dart"

→ Claude Code creates all 9 screens
→ You review, test on emulator
→ Iterate on styling if needed

TIME: Equivalent to 25 hours manual
      Claude Code: 1 hour prompts + 2 hours testing/iteration
✅ DONE: Complete auth flow working
```

### Phase 3: Dashboard & Expenses (Days 9–13 — 3 days)
**Build 8 core screens**

```
SCREENS:
1. dashboard_page.dart (with charts)
2. expenses_list_page.dart
3. add_expense_page.dart
4. add_expense_ocr_page.dart (receipt scanning)
5. expense_detail_page.dart
6. expenses_search_filter.dart
7. expense_empty_page.dart
8. dashboard_empty_page.dart

WORKFLOW:
"claude-code: Build all dashboard and expense screens.
[Detailed requirements]
Use: fl_chart for visualizations
Components: CategoryChip, ExpenseRow, BudgetProgressBar"

TIME: Equivalent to 20 hours manual
      Claude Code: 1.5 hours prompts + 3 hours testing
✅ DONE: Core expense tracking working
```

### Phase 4: Settings & Payment (Days 14–17 — 2 days)
**Build 8 advanced screens**

```
SCREENS:
1. settings_page.dart
2. budget_limits_page.dart
3. categories_page.dart
4. recovery_phrase_display_page.dart
5. device_management_page.dart
6. paywall_page.dart
7. payment_success_page.dart
8. payment_pending_page.dart

WORKFLOW:
"claude-code: Build all settings and payment screens.
[Requirements]
Integration: Midtrans payment (scaffold)
Features: Budget management, device pairing"

TIME: Equivalent to 15 hours manual
      Claude Code: 1 hour prompts + 2 hours testing
✅ DONE: Settings and paywall working
```

### Phase 5: Sync, Testing & Polish (Days 18–20 — 2 days)
**Finalize the app**

```
TASKS:
1. Implement Supabase Realtime sync
2. Add offline mode + queue syncing
3. Implement conflict resolution
4. Write unit tests (40% coverage)
5. Write widget tests for components
6. Performance optimization
7. Polish UI animations
8. Prepare for App Store submission

WORKFLOW:
"claude-code: Implement Supabase sync following PocketLock_PRD_v1.3 (Section 9).
[Specifications]"

"claude-code: Write unit tests for encryption_service.dart.
[Test cases]"

"claude-code: Optimize dashboard performance.
[Current issues]"

TIME: Equivalent to 15 hours manual
      Claude Code: 2 hours prompts + 4 hours testing/iteration
✅ DONE: Ready for beta testing
```

---

## What Claude Code Actually Does

### For Each Screen You Request:

1. **Creates the file** in correct location
2. **Imports** all necessary dependencies
3. **Implements** the full widget
4. **Applies styling** from theme.dart
5. **Adds state management** (Riverpod)
6. **Implements navigation** (GoRouter)
7. **Adds form validation** (if needed)
8. **Handles loading/error states**
9. **Shows you the code** (for review)

### Example Output:

You write:
```
claude-code: Create welcome_page.dart for auth flow.
```

Claude Code creates:
```dart
// lib/features/auth/presentation/pages/welcome_page.dart

import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../../config/theme.dart';
import '../../../../core/widgets/components.dart';

class WelcomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // Logo
            Text(
              '🔒 PocketLock',
              style: Theme.of(context).textTheme.displayLarge,
            ),
            
            // Tagline
            SizedBox(height: AppSpacing.xl),
            Text(
              'Track together. Trust no one else.',
              style: Theme.of(context).textTheme.bodyLarge,
              textAlign: TextAlign.center,
            ),
            
            // Buttons
            SizedBox(height: AppSpacing.xxl),
            PrimaryButton(
              label: 'Create Account',
              onPressed: () => context.push('/create-account'),
            ),
            SizedBox(height: AppSpacing.lg),
            GhostButton(
              label: 'I Have an Account',
              onPressed: () => context.push('/login'),
            ),
            
            // Security badge
            SizedBox(height: AppSpacing.xxl),
            Text(
              '🔒 End-to-end encrypted',
              style: Theme.of(context).textTheme.caption,
            ),
          ],
        ),
      ),
    );
  }
}
```

**You get:** Complete, production-ready widget  
**You do:** Review it, test it on emulator, iterate if needed  
**Time saved:** 30 minutes per screen

---

## Sample Claude Code Session (Real Workflow)

Here's exactly how you'd work:

### Session 1: Initialize Project (30 min)

**Your Terminal:**
```bash
mkdir pocketlock
cd pocketlock

claude-code: Initialize PocketLock Flutter project.

PROJECT: Private shared expense tracker
SPECS: Follow PocketLock_PRD_v1.3.md and flutter_project_setup.md
INCLUDE:
- pubspec.yaml with all dependencies
- Folder structure (lib/, features/, etc.)
- .gitignore for Flutter
- Initial git commit
```

**Claude Code:**
- Creates 50+ folders
- Generates pubspec.yaml
- Sets up git
- Initializes project
- Reports: "✅ Project initialized. Run 'flutter pub get' next."

**Your next step:**
```bash
flutter pub get
flutter run
# App launches on Android emulator with placeholder screen
```

### Session 2: Add Design System (15 min)

**Your Terminal:**
```bash
claude-code: Add PocketLock design system.

DESIGN TOKENS:
[paste full theme.dart content]

COMPONENTS:
[paste full components.dart content]

FILES:
- lib/config/theme.dart
- lib/core/widgets/components.dart
```

**Claude Code:**
- Creates both files
- Verifies syntax
- Reports: "✅ Design system added. All colors, typography, and components ready to use."

### Session 3: Build Phase 1 (45 min)

**Your Terminal:**
```bash
claude-code: Complete Phase 1 foundation for PocketLock.

REQUIREMENTS:
1. lib/main.dart - App entry point with Riverpod + GoRouter
2. lib/config/routes.dart - All routes defined
3. lib/core/encryption/encryption_service.dart - AES-256-GCM
4. lib/core/encryption/key_derivation_service.dart - Argon2id
5. lib/core/utils/validators.dart - Input validation
6. lib/core/utils/formatters.dart - Currency, date formatting

FOLLOW: flutter_project_setup.md Phase 1 section
```

**Claude Code:**
- Creates 6 files with full implementations
- All syntax correct, imports included
- Ready to test

**Your next step:**
```bash
flutter run
# App launches, placeholder screen shows
```

### Session 4: Build Welcome & Auth (1 hour)

**Your Terminal:**
```bash
claude-code: Build first two auth screens.

SCREENS:
1. lib/features/auth/presentation/pages/welcome_page.dart
2. lib/features/auth/presentation/pages/create_account_page.dart

REQUIREMENTS:
- welcome_page: Logo, tagline, 2 buttons, security badge
- create_account: Email input, password input, strength indicator, button

DESIGN: Match my Couple Expense Tracker.html design
COMPONENTS: Use PrimaryButton, TextInputField, PasswordInputField from components.dart
COLORS: Use AppColors from theme.dart
NAVIGATION: GoRouter integration

FOLLOW: development_roadmap.md Phase 2 section
```

**Claude Code:**
- Creates both screens
- Fully styled, responsive
- Navigation linked

**Your workflow:**
```bash
flutter run  # Hot reload shows new screens
# Test welcome screen → create account screen
# Check styling matches your design
```

### Session 5: Complete Auth (1.5 hours)

**Your Terminal:**
```bash
claude-code: Build remaining 7 auth screens from development_roadmap.md Phase 2.

SCREENS:
3. recovery_phrase_page.dart
4. recovery_confirm_page.dart
5. biometric_setup_page.dart
6. invite_partner_page.dart
7. partner_join_page.dart
8. biometric_unlock_page.dart
9. password_login_page.dart

BUILD ORDER: Implement in this sequence (dependencies)
COMPONENTS: Use from components.dart
DESIGN: Follow Couple Expense Tracker.html
STATE: Use Riverpod for state management

COMPLETE THESE THEN PING ME FOR DASHBOARD SCREENS
```

**Claude Code:**
- Creates all 7 screens in sequence
- Screens properly navigate to each other
- Each follows the pattern from sessions 1–4

**Total Phase 2 time:**
- Manual: 25 hours of coding
- Claude Code: 1.5 hours of prompting + 2–3 hours testing = **4.5 hours total**
- **Savings: 20+ hours**

---

## File Organization During Development

### After Phase 1 (Foundation):
```
pocketlock/
├── lib/
│   ├── main.dart
│   ├── config/
│   │   ├── theme.dart ✅
│   │   ├── routes.dart ✅
│   │   └── app_config.dart ✅
│   ├── core/
│   │   ├── encryption/ ✅
│   │   ├── widgets/
│   │   │   └── components.dart ✅
│   │   └── utils/ ✅
│   └── features/ (empty, ready for Phase 2)
└── pubspec.yaml ✅
```

### After Phase 2 (Auth):
```
pocketlock/
├── lib/
│   └── features/
│       └── auth/
│           ├── presentation/
│           │   ├── pages/
│           │   │   ├── welcome_page.dart ✅
│           │   │   ├── create_account_page.dart ✅
│           │   │   ├── recovery_phrase_page.dart ✅
│           │   │   ... (7 more pages) ✅
│           │   ├── widgets/
│           │   │   ├── recovery_phrase_grid.dart ✅
│           │   │   └── biometric_prompt.dart ✅
│           │   └── providers/
│           │       └── auth_provider.dart ✅
│           └── data/
│               └── repositories/
│                   └── auth_repository.dart ✅
```

### After Phase 3 (Dashboard):
```
pocketlock/
├── lib/
│   └── features/
│       ├── auth/ ✅
│       ├── dashboard/
│       │   ├── presentation/
│       │   │   ├── pages/
│       │   │   │   ├── dashboard_page.dart ✅
│       │   │   │   └── dashboard_empty_page.dart ✅
│       │   │   ├── widgets/ ✅
│       │   │   └── providers/ ✅
│       │   └── data/ ✅
│       └── expenses/
│           ├── presentation/
│           │   ├── pages/
│           │   │   ├── expenses_list_page.dart ✅
│           │   │   ├── add_expense_page.dart ✅
│           │   │   ... (8 more pages) ✅
│           │   ├── widgets/ ✅
│           │   └── providers/ ✅
│           └── data/ ✅
```

---

## Testing Your Build

After each phase, validate:

### Phase 1: Project Runs
```bash
flutter run
# Should see placeholder screen, no errors
```

### Phase 2: Auth Flow Works
```bash
flutter run
# Test: Welcome → Create Account → Recovery Phrase → Success
# Test: Login → Biometric Unlock
# Test: All navigation works
```

### Phase 3: Dashboard Works
```bash
flutter run
# Test: Dashboard displays (with mock data)
# Test: Expenses list shows data
# Test: Add expense form works
```

### Phase 4: Payment Works
```bash
flutter run
# Test: Settings page loads
# Test: Paywall displays
# Test: Midtrans integration (scaffold)
```

### Phase 5: Sync Works
```bash
flutter run
# Test: Realtime sync (with mock data)
# Test: Offline mode queues changes
# Test: Conflict resolution works
```

---

## Your Complete Checklist

### Week 1
- [ ] Install Claude Code
- [ ] Run Phase 1 initialization
- [ ] Verify project runs on emulator
- [ ] Run Phase 2 (auth screens)
- [ ] Test all 9 auth screens

### Week 2
- [ ] Run Phase 3 (dashboard + expenses)
- [ ] Build charts (fl_chart integration)
- [ ] Implement add expense form
- [ ] Test OCR (Google ML Kit)

### Week 3
- [ ] Run Phase 4 (settings + payment)
- [ ] Build Midtrans integration
- [ ] Implement read-only mode
- [ ] Test on real iOS device (if upgrading RAM)

### Week 4
- [ ] Run Phase 5 (sync + testing)
- [ ] Implement Supabase sync
- [ ] Write tests
- [ ] Polish UI
- [ ] Prepare for beta

### Post-Launch
- [ ] Beta testing (TestFlight + Google Play beta)
- [ ] Gather feedback
- [ ] Iterate based on feedback
- [ ] Submit to App Stores

---

## Memory Transfer Complete

Everything Yoel needs to know is now in one place:

### Business & Product
- ✅ PRD with full feature spec
- ✅ Monetization (7-day trial + Rp 149k)
- ✅ Market positioning (privacy-first)

### Technical
- ✅ Encryption architecture (E2E)
- ✅ Stack (Flutter + Supabase + Midtrans)
- ✅ Database schema
- ✅ Payment integration flow

### Design
- ✅ Design system (theme.dart)
- ✅ Component library (components.dart)
- ✅ Custom design (Couple Expense Tracker)
- ✅ Color palette, typography, spacing

### Development
- ✅ Project structure
- ✅ Screen-by-screen roadmap
- ✅ Implementation order
- ✅ Time estimates per screen

### Execution
- ✅ Claude Code workflow
- ✅ Build order (Phase 1–5)
- ✅ Testing procedures
- ✅ Laptop capability assessment

---

## Right Now: Do This

```bash
# 1. Install Claude Code
curl https://modelcontextprotocol.io/claude-code/install.sh | bash

# 2. Set API key
export ANTHROPIC_API_KEY="your-api-key"

# 3. Create project directory
mkdir pocketlock
cd pocketlock

# 4. Run first Claude Code command
claude-code: Initialize PocketLock Flutter project following flutter_project_setup.md

# 5. Test
flutter pub get
flutter run

# SUCCESS: App launches on Android emulator
```

From there, follow the phase-by-phase workflow above.

---

## Timeline Summary

| Phase | Screens | Hours (Manual) | Hours (Claude Code) | Savings |
|---|---|---|---|---|
| 0: Setup | — | 4 | 1 | 3 |
| 1: Foundation | — | 4 | 1 | 3 |
| 2: Auth | 9 | 25 | 4.5 | 20.5 |
| 3: Dashboard | 8 | 20 | 4 | 16 |
| 4: Settings | 8 | 15 | 3 | 12 |
| 5: Sync/Polish | — | 15 | 4 | 11 |
| **TOTAL** | **30+** | **83h** | **17.5h** | **65.5h** |

**Bottom line:** What would take 3–4 weeks manually takes **1–2 weeks with Claude Code**.

---

## You're Ready

You have:
- ✅ Complete product spec
- ✅ Design system + custom design
- ✅ Component library
- ✅ Development roadmap
- ✅ Claude Code integration
- ✅ Laptop validated
- ✅ All documentation

**Launch begins today.** 🚀
