# Quick Start Guide — PocketLock Development

## What You Have

1. ✅ **PRD (v1.3)** — Complete product specification with 7-day trial + one-time payment
2. ✅ **Design System** — Full theme.dart with colors, typography, spacing
3. ✅ **Component Library** — Reusable Flutter widgets (buttons, inputs, cards, etc.)
4. ✅ **Project Structure** — Complete folder hierarchy and pubspec.yaml
5. ✅ **Development Roadmap** — Week-by-week sprint plan with 30+ screens

## Files in Your Outputs Folder

```
outputs/
├── PocketLock_PRD_v1.3.md          ← Product spec (read this first)
├── flutter_project_setup.md         ← Folder structure & dependencies
├── theme.dart                       ← Design tokens (copy to lib/config/)
├── components.dart                  ← Reusable widgets (copy to lib/core/widgets/)
├── development_roadmap.md           ← Screen-by-screen implementation plan
└── design_prompt.md                 ← Original design system document
```

---

## Getting Started (5 Minutes)

### Step 1: Create Flutter Project

```bash
# Create new Flutter project
flutter create pocketlock --org=com.pocketlock

# Navigate to project
cd pocketlock

# Remove example code
rm -rf lib/*
```

### Step 2: Add Dependencies

Copy the entire `pubspec.yaml` from `flutter_project_setup.md` into your new `pubspec.yaml`:

```bash
flutter pub get
```

### Step 3: Copy Core Files

```bash
# Create config directory
mkdir -p lib/config
mkdir -p lib/core/widgets
mkdir -p lib/features

# Copy theme.dart to lib/config/theme.dart
cp outputs/theme.dart lib/config/

# Copy components.dart to lib/core/widgets/components.dart
cp outputs/components.dart lib/core/widgets/
```

### Step 4: Create main.dart

Create `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import 'config/theme.dart';

void main() {
  runApp(
    ProviderScope(
      child: MyApp(),
    ),
  );
}

class MyApp extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return MaterialApp.router(
      title: 'PocketLock',
      theme: AppTheme.darkTheme,
      darkTheme: AppTheme.darkTheme,
      themeMode: ThemeMode.dark,
      routerConfig: GoRouter(
        routes: [
          GoRoute(
            path: '/',
            builder: (context, state) => WelcomePage(),
          ),
        ],
      ),
    );
  }
}

// Placeholder - will replace with welcome_page.dart
class WelcomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              '🔒 PocketLock',
              style: Theme.of(context).textTheme.displayLarge,
            ),
            SizedBox(height: 20),
            Text(
              'Coming soon...',
              style: Theme.of(context).textTheme.bodyLarge,
            ),
          ],
        ),
      ),
    );
  }
}
```

### Step 5: Test Setup

```bash
# Run the app
flutter run
```

You should see a placeholder screen with "🔒 PocketLock" and "Coming soon..."

---

## What to Do Next (Pick Your Track)

### Track A: Frontend First (Design → Code)
**Best if:** You have designs ready from Claude Design  
**Timeline:** 4 weeks with 2 developers

1. Follow `development_roadmap.md` Phase 1 (project setup)
2. Start with auth screens (welcome, create account, etc.)
3. Build dashboard next
4. Integrate payment last

**Files to start with:**
- `lib/features/auth/presentation/pages/welcome_page.dart`
- `lib/features/auth/presentation/pages/create_account_page.dart`
- `lib/core/encryption/encryption_service.dart`

---

### Track B: Backend First (Services & APIs)
**Best if:** You want secure backend infrastructure first  
**Timeline:** 2 weeks for backend, 2 weeks for frontend

1. Set up Supabase project
2. Create database schema (households, expenses, payment_transactions, etc.)
3. Implement encryption service locally
4. Build backend Edge Functions (payment, webhooks)
5. Then build UI

**Files to start with:**
- `lib/core/encryption/encryption_service.dart` (local)
- `lib/core/networking/dio_client.dart` (Supabase HTTP)
- `lib/features/auth/data/repositories/auth_repository.dart`

---

### Track C: Balanced (Parallel Development)
**Best if:** You have 2 developers  
**Timeline:** 4 weeks (overlapping)

- **Developer 1:** Auth + Core Services (Week 1) + Settings (Week 3)
- **Developer 2:** Dashboard + Expenses (Week 2) + Payment (Week 3)
- **Both:** Sync, Testing, Polish (Week 4)

---

## Critical Setup Checklist

Before you code, confirm:

- [ ] Flutter 3.10+ installed (`flutter --version`)
- [ ] Xcode 14+ (for iOS)
- [ ] Android SDK 31+ (for Android)
- [ ] Supabase project created (for backend)
- [ ] Google ML Kit credentials (for OCR)
- [ ] Midtrans sandbox account (for payments)
- [ ] Plus Jakarta Sans & JetBrains Mono fonts downloaded

---

## Folder Structure to Create

At minimum, create these folders before coding:

```bash
mkdir -p lib/config
mkdir -p lib/core/encryption
mkdir -p lib/core/networking
mkdir -p lib/core/widgets
mkdir -p lib/core/utils
mkdir -p lib/features/auth/presentation/{pages,widgets,providers}
mkdir -p lib/features/auth/data/{repositories,models}
mkdir -p lib/features/dashboard/presentation/{pages,widgets,providers}
mkdir -p lib/features/expenses/presentation/{pages,widgets,providers}
mkdir -p lib/features/expenses/data/{repositories,models}
mkdir -p lib/features/budgeting/presentation/{pages,widgets}
mkdir -p lib/features/settings/presentation/pages
mkdir -p lib/features/payment/presentation/{pages,providers}
mkdir -p assets/images
mkdir -p assets/fonts/plus_jakarta_sans
mkdir -p assets/fonts/jetbrains_mono
```

---

## Key Files (In Order of Importance)

### Week 1
1. ✅ `lib/main.dart` — Entry point
2. ✅ `lib/config/theme.dart` — Design tokens (already provided)
3. ✅ `lib/core/widgets/components.dart` — Reusable widgets (already provided)
4. 📝 `lib/config/routes.dart` — Navigation with GoRouter
5. 📝 `lib/core/encryption/encryption_service.dart` — AES-256-GCM
6. 📝 `lib/features/auth/presentation/pages/welcome_page.dart`
7. 📝 `lib/features/auth/presentation/pages/create_account_page.dart`

### Week 2
8. 📝 `lib/features/dashboard/presentation/pages/dashboard_page.dart`
9. 📝 `lib/features/expenses/presentation/pages/expenses_list_page.dart`
10. 📝 `lib/features/expenses/presentation/pages/add_expense_page.dart`

### Week 3
11. 📝 `lib/features/settings/presentation/pages/settings_page.dart`
12. 📝 `lib/features/payment/presentation/pages/paywall_page.dart`

### Week 4
13. 📝 `lib/features/sync/domain/sync_service.dart` — Realtime sync

✅ = Already provided  
📝 = Needs to be created

---

## Recommended Development Order

### Option 1: Happy Path (Auth → Dashboard → Payment)
Implement the core flow that a user would experience:

```
Welcome → Create Account → Recovery Phrase → Biometric Setup 
  → Invite Partner → Dashboard → Add Expense → Settings → Paywall → Payment
```

**Time:** 4 weeks  
**Best for:** Getting to MVP quickly

### Option 2: Components First (Build reusable blocks)
Build and test components in isolation:

```
Buttons → Inputs → Cards → Categories → Charts 
  → Then build screens using components
```

**Time:** 5 weeks  
**Best for:** Code quality & reusability

---

## Before You Code: External Setup

### Supabase Project
1. Create account at supabase.com
2. Create new project
3. Get `SUPABASE_URL` and `SUPABASE_ANON_KEY`
4. Add to `.env` file

### Google ML Kit
1. Enable in Firebase Console
2. Get API key
3. Add to Android & iOS native configs

### Midtrans
1. Create sandbox account at dashboard.midtrans.com
2. Get `CLIENT_KEY` and `SERVER_KEY`
3. Add to `.env` file

### Firebase (optional, for analytics)
1. Create Firebase project
2. Add google-services.json (Android)
3. Add GoogleService-Info.plist (iOS)

---

## Testing Commands

```bash
# Analyze code for errors
flutter analyze

# Run unit tests
flutter test

# Run on iOS
flutter run -d ios

# Run on Android
flutter run -d android

# Build release APK
flutter build apk --release

# Build iOS IPA
flutter build ios --release
```

---

## Progress Tracking

Use this checklist to track your progress:

### Week 1: Foundation
- [ ] Project created with dependencies
- [ ] theme.dart working
- [ ] components.dart imported and tested
- [ ] main.dart loads without errors
- [ ] Welcome page displays
- [ ] Create Account page displays
- [ ] Recovery phrase generation works

### Week 2: Core Features
- [ ] Dashboard displays (with mock data)
- [ ] Expenses list displays
- [ ] Add Expense form works
- [ ] Category auto-suggestion works
- [ ] Encryption service working
- [ ] Supabase integration working

### Week 3: Advanced Features
- [ ] Settings page displays
- [ ] Budget limits working
- [ ] Paywall displays (if trial expired)
- [ ] Payment integration working
- [ ] Read-only mode implemented

### Week 4: Polish & Launch
- [ ] All screens completed
- [ ] Sync working (Realtime from partner)
- [ ] Offline mode working
- [ ] All tests passing
- [ ] App icons set
- [ ] Ready for App Store submission

---

## Common Pitfalls to Avoid

❌ **Don't:**
- Hardcode colors instead of using AppColors
- Use generic font names instead of Plus Jakarta Sans
- Forget to encrypt data before uploading to Supabase
- Build UI before setting up theme/design tokens
- Skip error handling (network, encryption, payment failures)

✅ **Do:**
- Use components from components.dart everywhere
- Centralize all styling in theme.dart
- Encrypt locally before any backend call
- Implement error screens for edge cases
- Test on real devices (not just emulator)

---

## Getting Help

If you get stuck:

1. **Theme/Colors:** Check `lib/config/theme.dart`
2. **Widgets:** Check `lib/core/widgets/components.dart`
3. **Encryption:** Refer to `core_encryption.dart` implementation
4. **Navigation:** Check routes.dart setup
5. **Data models:** Refer to models/ folder
6. **API calls:** Check repositories/ pattern

---

## Architecture Pattern (Clean Architecture + Riverpod)

Every feature follows this structure:

```
features/
└── feature_name/
    ├── presentation/
    │   ├── pages/        ← Full-screen UI
    │   ├── widgets/      ← Reusable UI components
    │   └── providers/    ← Riverpod state management
    ├── data/
    │   ├── repositories/ ← Data access layer
    │   └── models/       ← Data models
    └── domain/
        └── usecases/     ← Business logic (optional for MVP)
```

**Benefits:**
- Testable
- Scalable
- Loosely coupled
- Clear separation of concerns

---

## Environment Variables (.env)

Create `.env` file in root:

```
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_anon_key_here
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here
MIDTRANS_CLIENT_KEY=your_client_key
MIDTRANS_SERVER_KEY=your_server_key
GOOGLE_ML_KIT_API_KEY=your_api_key
```

Load in dart:

```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

await dotenv.load();
final supabaseUrl = dotenv.env['SUPABASE_URL']!;
```

---

## Timeline Summary

**Week 1:** Project setup + Auth (9 screens)  
**Week 2:** Dashboard + Expenses (8 screens)  
**Week 3:** Settings + Payment (8 screens)  
**Week 4:** Sync + Polish + Testing

**Target:** Working MVP in 4 weeks with 1–2 developers

---

## Questions Before You Start?

Before diving into code, confirm:

1. ✅ Do you have the Claude Design artifacts (HTML/React)?
2. ✅ Do you have Figma designs ready?
3. ✅ Is Supabase setup complete?
4. ✅ Do you have app icons ready?
5. ✅ Are you starting with 1 or 2 developers?

If you answered yes to all, **you're ready to start!**

---

**Next Step:** Open `development_roadmap.md` and start Phase 1. Good luck! 🚀
