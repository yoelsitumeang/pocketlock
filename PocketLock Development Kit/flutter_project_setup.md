# Flutter Project Setup Guide — PocketLock Expense Tracker

## Project Structure

```
pocketlock/
├── lib/
│   ├── main.dart                          # App entry point
│   ├── config/
│   │   ├── app_config.dart               # App configuration (API endpoints, etc.)
│   │   ├── routes.dart                   # Route definitions
│   │   └── theme.dart                    # Design tokens & app theme
│   ├── features/
│   │   ├── auth/
│   │   │   ├── data/
│   │   │   │   └── repositories/
│   │   │   │       └── auth_repository.dart
│   │   │   ├── domain/
│   │   │   │   └── usecases/
│   │   │   │       └── login_usecase.dart
│   │   │   └── presentation/
│   │   │       ├── pages/
│   │   │       │   ├── welcome_page.dart
│   │   │       │   ├── create_account_page.dart
│   │   │       │   ├── recovery_phrase_page.dart
│   │   │       │   ├── recovery_confirm_page.dart
│   │   │       │   ├── biometric_setup_page.dart
│   │   │       │   ├── invite_partner_page.dart
│   │   │       │   ├── partner_join_page.dart
│   │   │       │   ├── biometric_unlock_page.dart
│   │   │       │   ├── password_login_page.dart
│   │   │       │   └── account_recovery_page.dart
│   │   │       ├── widgets/
│   │   │       │   ├── recovery_phrase_grid.dart
│   │   │       │   └── biometric_prompt.dart
│   │   │       └── providers/ (riverpod)
│   │   │           └── auth_provider.dart
│   │   │
│   │   ├── dashboard/
│   │   │   ├── presentation/
│   │   │   │   ├── pages/
│   │   │   │   │   ├── dashboard_page.dart
│   │   │   │   │   └── dashboard_empty_page.dart
│   │   │   │   ├── widgets/
│   │   │   │   │   ├── hero_card.dart
│   │   │   │   │   ├── budget_health_card.dart
│   │   │   │   │   ├── category_breakdown.dart
│   │   │   │   │   ├── monthly_trend_chart.dart
│   │   │   │   │   ├── anomalies_section.dart
│   │   │   │   │   └── trial_banner.dart
│   │   │   │   └── providers/
│   │   │   │       └── dashboard_provider.dart
│   │   │   └── data/
│   │   │       └── repositories/
│   │   │           └── dashboard_repository.dart
│   │   │
│   │   ├── expenses/
│   │   │   ├── presentation/
│   │   │   │   ├── pages/
│   │   │   │   │   ├── expenses_list_page.dart
│   │   │   │   │   ├── expense_detail_page.dart
│   │   │   │   │   ├── add_expense_page.dart
│   │   │   │   │   └── expenses_empty_page.dart
│   │   │   │   ├── widgets/
│   │   │   │   │   ├── expense_row.dart
│   │   │   │   │   ├── expense_search_filter.dart
│   │   │   │   │   ├── category_selector.dart
│   │   │   │   │   ├── amount_input.dart
│   │   │   │   │   ├── receipt_scanner.dart
│   │   │   │   │   └── receipt_ocr_result.dart
│   │   │   │   └── providers/
│   │   │   │       └── expenses_provider.dart
│   │   │   └── data/
│   │   │       ├── repositories/
│   │   │       │   └── expenses_repository.dart
│   │   │       └── models/
│   │   │           └── expense_model.dart
│   │   │
│   │   ├── budgeting/
│   │   │   ├── presentation/
│   │   │   │   ├── pages/
│   │   │   │   │   └── budget_limits_page.dart
│   │   │   │   ├── widgets/
│   │   │   │   │   ├── budget_progress_bar.dart
│   │   │   │   │   └── budget_input.dart
│   │   │   │   └── providers/
│   │   │   │       └── budgets_provider.dart
│   │   │   └── data/
│   │   │       └── repositories/
│   │   │           └── budgets_repository.dart
│   │   │
│   │   ├── settings/
│   │   │   ├── presentation/
│   │   │   │   ├── pages/
│   │   │   │   │   ├── settings_page.dart
│   │   │   │   │   ├── recovery_phrase_display_page.dart
│   │   │   │   │   ├── device_management_page.dart
│   │   │   │   │   └── category_rename_page.dart
│   │   │   │   ├── widgets/
│   │   │   │   │   └── settings_section.dart
│   │   │   │   └── providers/
│   │   │   │       └── settings_provider.dart
│   │   │   └── data/
│   │   │       └── repositories/
│   │   │           └── settings_repository.dart
│   │   │
│   │   ├── payment/
│   │   │   ├── presentation/
│   │   │   │   ├── pages/
│   │   │   │   │   ├── paywall_page.dart
│   │   │   │   │   ├── payment_processing_page.dart
│   │   │   │   │   ├── payment_success_page.dart
│   │   │   │   │   └── payment_pending_page.dart
│   │   │   │   ├── widgets/
│   │   │   │   │   ├── paywall_card.dart
│   │   │   │   │   └── read_only_mode_indicator.dart
│   │   │   │   └── providers/
│   │   │   │       └── payment_provider.dart
│   │   │   └── data/
│   │   │       └── repositories/
│   │   │           └── payment_repository.dart
│   │   │
│   │   └── sync/
│   │       ├── presentation/
│   │       │   └── widgets/
│   │       │       ├── sync_indicator.dart
│   │       │       ├── offline_banner.dart
│   │       │       └── conflict_badge.dart
│   │       └── domain/
│   │           └── sync_service.dart
│   │
│   ├── core/
│   │   ├── constants/
│   │   │   ├── app_constants.dart
│   │   │   ├── category_constants.dart
│   │   │   └── endpoints.dart
│   │   ├── encryption/
│   │   │   ├── encryption_service.dart
│   │   │   ├── key_derivation_service.dart
│   │   │   ├── biometric_service.dart
│   │   │   └── secure_storage_service.dart
│   │   ├── networking/
│   │   │   ├── dio_client.dart
│   │   │   ├── interceptors/
│   │   │   │   ├── auth_interceptor.dart
│   │   │   │   └── error_interceptor.dart
│   │   │   └── exceptions/
│   │   │       └── network_exceptions.dart
│   │   ├── local_database/
│   │   │   ├── drift_database.dart (or database.g.dart after build)
│   │   │   └── daos/
│   │   │       ├── expense_dao.dart
│   │   │       ├── budget_dao.dart
│   │   │       └── household_dao.dart
│   │   ├── utils/
│   │   │   ├── logger.dart
│   │   │   ├── validators.dart
│   │   │   ├── formatters.dart
│   │   │   ├── currency_formatter.dart
│   │   │   └── date_utils.dart
│   │   ├── widgets/
│   │   │   ├── buttons/
│   │   │   │   ├── primary_button.dart
│   │   │   │   ├── secondary_button.dart
│   │   │   │   ├── ghost_button.dart
│   │   │   │   └── danger_button.dart
│   │   │   ├── inputs/
│   │   │   │   ├── text_input_field.dart
│   │   │   │   ├── password_input_field.dart
│   │   │   │   ├── number_input_field.dart
│   │   │   │   └── date_picker_field.dart
│   │   │   ├── cards/
│   │   │   │   ├── base_card.dart
│   │   │   │   ├── expense_card.dart
│   │   │   │   └── summary_card.dart
│   │   │   ├── bottom_sheets/
│   │   │   │   └── base_bottom_sheet.dart
│   │   │   ├── modals/
│   │   │   │   └── base_modal.dart
│   │   │   ├── chips/
│   │   │   │   ├── category_chip.dart
│   │   │   │   └── filter_chip.dart
│   │   │   ├── badges/
│   │   │   │   └── status_badge.dart
│   │   │   ├── banners/
│   │   │   │   ├── trial_banner.dart
│   │   │   │   ├── offline_banner.dart
│   │   │   │   └── info_banner.dart
│   │   │   ├── loaders/
│   │   │   │   ├── skeleton_loader.dart
│   │   │   │   └── shimmer_loader.dart
│   │   │   └── navigation/
│   │   │       ├── bottom_nav_bar.dart
│   │   │       ├── app_bar.dart
│   │   │       └── navigation_rail.dart
│   │   └── providers/
│   │       ├── app_state_provider.dart
│   │       ├── connectivity_provider.dart
│   │       └── theme_provider.dart
│   │
│   └── models/
│       ├── expense.dart
│       ├── budget.dart
│       ├── household.dart
│       ├── user.dart
│       └── payment_transaction.dart
│
├── test/
│   ├── unit/
│   │   ├── encryption_service_test.dart
│   │   ├── validators_test.dart
│   │   └── formatters_test.dart
│   ├── widget/
│   │   ├── buttons_test.dart
│   │   ├── inputs_test.dart
│   │   └── cards_test.dart
│   └── integration/
│       ├── auth_flow_test.dart
│       └── expense_flow_test.dart
│
├── assets/
│   ├── images/
│   │   ├── logo.png
│   │   ├── illustrations/
│   │   └── icons/
│   └── fonts/
│       ├── plus_jakarta_sans/
│       └── jetbrains_mono/
│
├── android/
├── ios/
├── web/
│
├── pubspec.yaml
├── pubspec.lock
├── analysis_options.yaml
├── .env.example
└── README.md
```

---

## pubspec.yaml Dependencies

```yaml
name: pocketlock
description: Private shared expense tracker with end-to-end encryption.
publish_to: 'none'

environment:
  sdk: '>=3.0.0 <4.0.0'
  flutter: '>=3.10.0'

dependencies:
  flutter:
    sdk: flutter

  # State Management & Navigation
  riverpod: ^2.4.0
  flutter_riverpod: ^2.4.0
  go_router: ^11.0.0

  # Encryption & Security
  pointycastle: ^3.8.0
  cryptography: ^2.4.0
  flutter_secure_storage: ^9.0.0
  local_auth: ^2.1.0
  flutter_appauth: ^5.1.0

  # Backend & Networking
  supabase_flutter: ^1.10.0
  dio: ^5.3.0

  # Local Database
  drift: ^2.13.0
  sqlite3_flutter_libs: ^0.5.14
  sqflite_common_ffi: ^2.3.0

  # Key Derivation (Argon2)
  argon2: ^2.1.0

  # Recovery Phrase (BIP-39)
  bip39: ^1.0.6

  # Payment Processing (Midtrans)
  midtrans_sdk: ^1.4.0

  # OCR & ML
  google_mlkit_text_recognition: ^0.11.0
  camera: ^0.10.5
  image_picker: ^1.0.0

  # UI & Components
  flutter_staggered_animations: ^0.1.3
  shimmer: ^3.0.0
  syncfusion_flutter_charts: ^23.1.0  # For trending charts
  fl_chart: ^0.63.0  # Alternative lighter option for charts
  intl: ^0.19.0

  # Utilities
  logger: ^2.0.0
  get_it: ^7.6.0
  freezed_annotation: ^2.4.0
  json_serializable: ^6.7.0
  equatable: ^2.0.5
  dartz: ^0.10.1

dev_dependencies:
  flutter_test:
    sdk: flutter

  # Linting & Analysis
  flutter_lints: ^3.0.0
  very_good_analysis: ^5.1.0

  # Code Generation
  build_runner: ^2.4.0
  freezed: ^2.4.0
  drift_dev: ^2.13.0
  json_serializable: ^6.7.0

  # Testing
  mocktail: ^1.0.0
  integration_test:
    sdk: flutter

flutter:
  uses-material-design: true

  # Fonts
  fonts:
    - family: PlusJakartaSans
      fonts:
        - asset: assets/fonts/plus_jakarta_sans/PlusJakartaSans-Regular.ttf
          weight: 400
        - asset: assets/fonts/plus_jakarta_sans/PlusJakartaSans-Medium.ttf
          weight: 500
        - asset: assets/fonts/plus_jakarta_sans/PlusJakartaSans-SemiBold.ttf
          weight: 600
        - asset: assets/fonts/plus_jakarta_sans/PlusJakartaSans-Bold.ttf
          weight: 700

    - family: JetBrainsMono
      fonts:
        - asset: assets/fonts/jetbrains_mono/JetBrainsMono-Regular.ttf
          weight: 400
        - asset: assets/fonts/jetbrains_mono/JetBrainsMono-Bold.ttf
          weight: 700

  # Assets
  assets:
    - assets/images/
    - assets/images/illustrations/
```

---

## Key Setup Files

### 1. theme.dart — Design Tokens
This file centralizes all design system tokens so every screen uses the same colors, typography, and spacing.

### 2. routes.dart — Navigation
Defines all routes and how screens connect.

### 3. main.dart — App Entry Point
Sets up providers, theme, and root navigation.

### 4. Core Services
- `encryption_service.dart` — AES-256 encryption/decryption
- `key_derivation_service.dart` — Argon2id key generation
- `secure_storage_service.dart` — iOS Keychain / Android Keystore
- `biometric_service.dart` — Face ID / Fingerprint
- `sync_service.dart` — Supabase Realtime sync

### 5. Feature Folders
Each feature (auth, dashboard, expenses, etc.) is self-contained with:
- **presentation/** — UI pages, widgets, providers
- **data/** — repositories, models, API calls
- **domain/** — business logic, usecases (if using clean architecture)

---

## Next Steps to Build

### Phase 1: Foundation (Week 1)
1. ✅ Create Flutter project with dependencies
2. Create `theme.dart` with design tokens (colors, typography, spacing)
3. Create `routes.dart` with all screen routes
4. Create reusable component library (`core/widgets/`)
5. Set up encryption & secure storage services

### Phase 2: Authentication (Week 1–2)
1. Build welcome page
2. Build create account page
3. Build recovery phrase pages (display + confirm)
4. Build biometric setup page
5. Build invite partner + partner join pages
6. Connect to Supabase Auth

### Phase 3: Main App (Week 2–3)
1. Build dashboard with charts
2. Build expenses list with search/filter
3. Build add expense form + OCR integration
4. Build settings pages
5. Implement Drift local database

### Phase 4: Payment & Polish (Week 3–4)
1. Build paywall
2. Integrate Midtrans payment
3. Implement read-only mode
4. Sync + conflict resolution
5. Testing & App Store submission prep

---

This structure is **clean, scalable, and ready for a team to work on.**

Would you like me to now generate:
1. **theme.dart** with all design tokens?
2. **routes.dart** with navigation setup?
3. **main.dart** with app initialization?
4. **Component library** (buttons, inputs, cards, chips)?
5. **Detailed step-by-step implementation guide** for specific screens?
