# PocketLock Development Kit — Complete Index

## 📦 What You Have

A **production-ready development kit** to build the PocketLock expense tracker app in 4 weeks with 1–2 developers.

**All files are in `/outputs/` folder below.**

---

## 📋 Files Overview

### 1. **QUICK_START.md** ⭐ START HERE
**What it is:** 5-minute setup guide to get your Flutter project running  
**Read this:** First, before anything else  
**Time to read:** 5 minutes  
**Contains:**
- Project creation commands
- Dependency installation
- Quick folder structure
- Testing setup
- Development track options (Frontend first vs Backend first)

---

### 2. **PocketLock_PRD_v1.3.md** 
**What it is:** Complete product specification for the entire app  
**Read this:** To understand requirements, design decisions, payment flow  
**Time to read:** 20 minutes (skim) / 45 minutes (thorough)  
**Contains:**
- 4 monetization model (7-day trial + Rp 149k one-time)
- All 30+ screens with user stories
- Design system (colors, typography, spacing)
- Encryption architecture
- Payment flow with Midtrans integration
- Database schema (Supabase)
- Non-functional requirements
- Success metrics

---

### 3. **flutter_project_setup.md**
**What it is:** Complete folder structure + pubspec.yaml dependencies  
**Read this:** When setting up the Flutter project  
**Time to read:** 10 minutes  
**Contains:**
- Full folder hierarchy (50+ files/folders to create)
- Complete pubspec.yaml with all dependencies
- Tech stack explanation
- Core services overview
- Feature folder structure
- 4-phase build roadmap

---

### 4. **theme.dart** (Flutter Code)
**What it is:** Complete design system as executable Dart code  
**Copy this:** To `lib/config/theme.dart` in your Flutter project  
**Time to read:** 5 minutes  
**Contains:**
- Dark mode color palette (teal accent, amber alerts)
- Light mode colors
- Typography definitions (Plus Jakarta Sans + JetBrains Mono)
- Spacing tokens (4px base grid)
- Border radius tokens
- Shadow definitions
- Complete Material 3 ThemeData (dark + light)
- Helper functions for theme access

**Usage:**
```dart
import 'lib/config/theme.dart';

// Use in Flutter:
ElevatedButton(
  child: Text('Save', style: AppTypography.titleLarge),
  onPressed: () {},
)

// Access colors:
Container(
  color: AppColors.accentTeal,
  padding: EdgeInsets.all(AppSpacing.lg),
)
```

---

### 5. **components.dart** (Flutter Code)
**What it is:** Pre-built, reusable UI component library  
**Copy this:** To `lib/core/widgets/components.dart` in your Flutter project  
**Time to read:** 15 minutes (to understand structure)  
**Contains:**
- **Buttons:** PrimaryButton, SecondaryButton, GhostButton, DangerButton
- **Inputs:** TextInputField, PasswordInputField, NumberInputField
- **Cards:** BaseCard, SummaryCard
- **Chips:** CategoryChip (with emoji support)
- **Lists:** ExpenseRow (fully styled)
- **Progress:** BudgetProgressBar (with status badge)
- **Badges:** StatusBadge
- **Banners:** InfoBanner (trial, offline, etc.)
- **Loaders:** ShimmerLoader
- **Bottom Sheet:** BaseBottomSheet (with drag handle)

**Usage:**
```dart
import 'lib/core/widgets/components.dart';

PrimaryButton(
  label: 'Save Expense',
  onPressed: () => saveExpense(),
)

ExpenseRow(
  categoryEmoji: '🍽️',
  categoryName: 'Food & Dining',
  merchant: 'Warung Padang',
  amount: 'Rp 85.000',
  date: 'May 6, 2026',
)

CategoryChip(
  emoji: '🛒',
  label: 'Groceries',
  isSelected: true,
  onTap: () => selectCategory('groceries'),
)
```

---

### 6. **development_roadmap.md**
**What it is:** Week-by-week sprint plan with all 30+ screens  
**Read this:** To plan your development timeline  
**Time to read:** 20 minutes (to overview) / 1 hour (detailed study)  
**Contains:**
- **Phase 1 (Week 1):** Foundation + Core services
- **Phase 2 (Week 1–2):** Auth + Onboarding (9 screens)
  - Welcome, Create Account, Recovery Phrase, Biometric, Invite Partner, etc.
- **Phase 3 (Week 2–3):** Dashboard + Expenses (8 screens)
  - Dashboard (populated + empty), Expenses list, Add expense, Search/filter, etc.
- **Phase 4 (Week 3–4):** Settings + Payment (8 screens)
  - Settings, Budget limits, Categories, Paywall, Midtrans integration, etc.
- **Phase 5 (Week 4):** Sync, Testing, Polish
- **Checklist:** Priority files to create in order
- **Time estimates:** Per screen (1–6 hours each)
- **Developer allocation:** How to split work between 1–2 developers

**Structure:**
Each screen has:
- File location
- Components to use
- Logic/functionality
- Estimated time
- Checklist of tasks

---

### 7. **design_prompt.md** (Reference)
**What it is:** Original design system prompt used to generate designs  
**Read this:** If you want to regenerate or modify designs in Claude  
**Time to read:** 30 minutes  
**Contains:**
- Complete design system specification
- Brand personality guidelines
- Color palette (dark mode + light mode)
- Typography rules
- Motion & animation guidelines
- Component design details
- All 30 screens with component breakdowns
- Navigation flow diagram
- Deliverable requirements

---

## 🚀 How to Use These Files

### Scenario 1: Starting from Scratch (Recommended)

1. **Read:** `QUICK_START.md` (5 min)
2. **Create:** Flutter project using commands in QUICK_START
3. **Copy:** `theme.dart` → `lib/config/theme.dart`
4. **Copy:** `components.dart` → `lib/core/widgets/components.dart`
5. **Read:** `development_roadmap.md` Phase 1 (10 min)
6. **Start:** Phase 1 setup tasks (3–4 hours)
7. **Read:** `PocketLock_PRD_v1.3.md` (20 min) to understand features
8. **Start:** Phase 2 — Build auth screens (follow roadmap)

**Total prep time:** 45 minutes  
**Total coding time:** 4 weeks with 1–2 developers

---

### Scenario 2: Already Have Flutter Project Set Up

1. **Copy:** `theme.dart` → `lib/config/`
2. **Copy:** `components.dart` → `lib/core/widgets/`
3. **Copy:** All dependencies from `flutter_project_setup.md` pubspec.yaml
4. **Follow:** `development_roadmap.md` from your current week
5. **Refer:** `PocketLock_PRD_v1.3.md` for feature requirements

---

### Scenario 3: Need to Modify Design System

1. **Read:** `design_prompt.md` (understand structure)
2. **Edit:** Colors/fonts in `theme.dart`
3. **Regenerate:** UI components if needed using Claude Design
4. **Update:** `components.dart` with new styling

---

## 📊 File Relationships

```
QUICK_START.md (entry point)
    ↓
    ├─→ flutter_project_setup.md (project structure)
    │       ↓
    │   Create pubspec.yaml with all dependencies
    │       ↓
    │   Copy theme.dart + components.dart
    │
    ├─→ PocketLock_PRD_v1.3.md (product spec)
    │       ↓
    │   Understand all features, designs, payment flow
    │
    ├─→ development_roadmap.md (implementation plan)
    │       ↓
    │   Week 1: Auth
    │   Week 2: Dashboard + Expenses
    │   Week 3: Settings + Payment
    │   Week 4: Sync + Testing + Polish
    │
    └─→ Components + Theme (Dart code)
            ↓
        Use in every screen you build
```

---

## ✅ Pre-Development Checklist

Before you start coding, make sure:

**Setup:**
- [ ] Flutter 3.10+ installed
- [ ] Xcode 14+ (iOS)
- [ ] Android SDK 31+ (Android)
- [ ] Terminal/IDE ready

**External Services (Create accounts first):**
- [ ] Supabase project created (`supabase.com`)
- [ ] Midtrans sandbox account (`dashboard.midtrans.com`)
- [ ] Firebase project (for ML Kit + Analytics)
- [ ] Google Fonts account (for Plus Jakarta Sans / JetBrains Mono)

**Design Assets:**
- [ ] App icons (512x512 PNG)
- [ ] Splash screen design
- [ ] Fonts downloaded (Plus Jakarta Sans, JetBrains Mono)

**Team:**
- [ ] 1–2 developers assigned
- [ ] 4 weeks committed
- [ ] Regular sync (daily standup recommended)

---

## 📱 Development Tracks (Pick One)

### Track A: Frontend First (UI-Driven)
**Start date:** Day 1  
**Focus:** Build all UI screens first, integrate backend later  
**Best for:** Parallel development with 2 devs  
**Timeline:** 4 weeks  
**Weeks:**
- W1: Auth UI (9 screens)
- W2: Dashboard UI (8 screens)
- W3: Settings + Payment UI (8 screens)
- W4: Connect to backend + Testing

**Follow:** `development_roadmap.md` exactly

---

### Track B: Backend First (Data-Driven)
**Start date:** Day 1  
**Focus:** Build encryption + backend APIs first, then UI  
**Best for:** Secure architecture priority  
**Timeline:** 5 weeks  
**Weeks:**
- W1: Encryption service + Supabase setup
- W2: Auth API + database schema
- W3: Payment integration (Midtrans)
- W4–5: UI screens

**Create first:**
1. `lib/core/encryption/encryption_service.dart`
2. `lib/features/auth/data/repositories/auth_repository.dart`
3. Supabase functions (Cloud Functions)

---

### Track C: Balanced (Recommended)
**Start date:** Day 1  
**Dev 1:** Auth services + Pages (W1) + Settings (W3)  
**Dev 2:** Dashboard + Components (W2) + Payment (W3)  
**Both:** Sync + Testing + Polish (W4)  
**Timeline:** 4 weeks

---

## 🎯 Weekly Milestones

**Week 1:**
- [ ] Project setup complete
- [ ] theme.dart working
- [ ] components.dart imported
- [ ] Auth flow implemented (9 screens)
- [ ] Local encryption working

**Week 2:**
- [ ] Dashboard displays correctly
- [ ] Expenses list working
- [ ] Add expense flow working
- [ ] Supabase integration started

**Week 3:**
- [ ] Settings pages complete
- [ ] Payment integration (Midtrans) working
- [ ] Read-only mode implemented
- [ ] Sync started

**Week 4:**
- [ ] All screens complete
- [ ] Realtime sync working
- [ ] Offline mode working
- [ ] All tests passing
- [ ] Ready for beta testing

---

## 📞 Troubleshooting

**Issue:** "theme.dart won't import"  
**Solution:** Make sure you copied it to exactly `lib/config/theme.dart`

**Issue:** "components.dart has errors"  
**Solution:** 
- Check all dependencies in pubspec.yaml are installed
- Run `flutter pub get`
- Rebuild: `flutter clean && flutter pub get`

**Issue:** "I don't know which screen to build next"  
**Solution:** Open `development_roadmap.md`, find your week, follow the order

**Issue:** "Design doesn't match the Figma"  
**Solution:** 
- Check theme.dart colors match (AppColors)
- Check spacing matches (AppSpacing)
- Use components.dart instead of building custom widgets

---

## 💡 Pro Tips

1. **Use the components library religiously.** Don't build custom buttons — use `PrimaryButton`.
2. **All colors go through theme.dart.** Never hardcode hex colors.
3. **Test on real devices.** Emulator behavior differs from real phones.
4. **Commit often.** Break development into small commits.
5. **Follow the roadmap sequentially.** Jumping around causes dependency issues.
6. **Encrypt first, upload second.** Never send plaintext to backend.
7. **Document as you go.** Future you will thank present you.

---

## 🏁 When You're Done

After 4 weeks:

- [ ] All 30+ screens built
- [ ] Authentication working (email, biometric, recovery)
- [ ] Expenses CRUD working
- [ ] Dashboard with charts
- [ ] Payment integration working
- [ ] Sync between devices working
- [ ] Offline mode working
- [ ] Tests passing (unit + widget + integration)
- [ ] App icons set
- [ ] Splash screen done

**Next step:** Beta testing on TestFlight (iOS) + Google Play beta (Android)

---

## 📚 Reference Links

**Flutter Docs:** https://flutter.dev/docs  
**Riverpod:** https://riverpod.dev  
**Supabase:** https://supabase.com/docs  
**Material 3:** https://m3.material.io  
**GoRouter:** https://pub.dev/packages/go_router  

---

## 🎉 You're Ready!

Everything you need is in these 6 files. You have:
- ✅ Design system (theme.dart)
- ✅ Component library (components.dart)
- ✅ Project structure (flutter_project_setup.md)
- ✅ Implementation plan (development_roadmap.md)
- ✅ Product spec (PocketLock_PRD_v1.3.md)
- ✅ Quick start (QUICK_START.md)

**Start with QUICK_START.md. You've got this! 🚀**
