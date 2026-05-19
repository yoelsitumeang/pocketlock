# Claude Code Setup Guide — PocketLock Development

## Overview

You're ready to move to **Claude Code** — a powerful command-line development environment that lets you build directly in your terminal with AI assistance.

**Key advantages of Claude Code:**
- ✅ Full filesystem access (create/edit/delete files instantly)
- ✅ Run Flutter commands directly
- ✅ Execute bash scripts
- ✅ Manage project structure autonomously
- ✅ See real-time build output
- ✅ No context switching between tools

---

## What You Have

### Documentation (Complete)
1. ✅ **PocketLock_PRD_v1.3.md** — Full product spec
2. ✅ **flutter_project_setup.md** — Project structure
3. ✅ **theme.dart** — Design tokens
4. ✅ **components.dart** — Reusable widgets
5. ✅ **development_roadmap.md** — Screen-by-screen plan
6. ✅ **QUICK_START.md** — Setup guide
7. ✅ **laptop_assessment.md** — Your laptop is viable
8. ✅ **action_plan.md** — Immediate steps

### Your Design
- ✅ **Claude Design artifact:** `Couple Expense Tracker.html`
  - Visual designs for all screens
  - Component layouts
  - Color scheme implementation
  - Responsive design patterns

### Ready to Implement
- ✅ Design system (colors, typography, spacing)
- ✅ Component library (buttons, inputs, cards)
- ✅ Project structure (folder organization)
- ✅ Development roadmap (30+ screens)
- ✅ Encryption architecture specs
- ✅ Payment integration (Midtrans)

---

## Moving to Claude Code

Claude Code is a command-line AI development tool that:
- Creates and edits files autonomously
- Runs bash commands
- Executes Flutter build commands
- Manages project initialization
- Provides real-time feedback

### Installation (5 minutes)

```bash
# Install Claude Code CLI
curl https://modelcontextprotocol.io/claude-code/install.sh | bash

# Verify installation
claude-code --version

# Initialize for Flutter development
claude-code init --template flutter
```

### Authentication

```bash
# Set your Anthropic API key
export ANTHROPIC_API_KEY="your-api-key-here"

# Or add to ~/.bashrc or ~/.zshrc for persistence
echo 'export ANTHROPIC_API_KEY="your-api-key-here"' >> ~/.zshrc
```

---

## Project Initialization with Claude Code

### Step 1: Create Project Directory

```bash
mkdir pocketlock
cd pocketlock
```

### Step 2: Initialize Flutter Project via Claude Code

Send this command to Claude Code:

```
claude-code: Create a Flutter project structure for PocketLock with all dependencies.

REQUIREMENTS:
1. Create pubspec.yaml with all dependencies from PocketLock_PRD_v1.3
2. Create folder structure:
   - lib/
   - lib/config/
   - lib/core/
   - lib/features/
   - assets/
   - test/
3. Initialize git repository
4. Create .gitignore for Flutter
```

Claude Code will automatically:
- Create all folders
- Generate pubspec.yaml
- Initialize version control
- Set up build configuration

### Step 3: Copy Design Tokens and Components

```
claude-code: Add design system files to the project.

FILES TO CREATE:
1. lib/config/theme.dart - [paste theme.dart content]
2. lib/core/widgets/components.dart - [paste components.dart content]

STRUCTURE:
- Colors, typography, spacing tokens
- Reusable widget components
- Dark/light theme definitions
- Material 3 theming
```

### Step 4: Create Initial Project Structure

```
claude-code: Generate the complete Flutter project structure based on development_roadmap.md.

STRUCTURE:
- lib/main.dart
- lib/config/
  - theme.dart
  - routes.dart
  - app_config.dart
- lib/features/
  - auth/
    - presentation/pages/
    - presentation/widgets/
    - presentation/providers/
    - data/repositories/
  - dashboard/
  - expenses/
  - etc.
```

---

## Working with Your Design

### Option 1: Export Design from Claude Design

Since your design is in Claude Design artifact (`Couple Expense Tracker.html`):

```
claude-code: Extract design specifications from my Claude Design file.

DESIGN FILE: Couple Expense Tracker.html

EXTRACT AND DOCUMENT:
1. Screen list (all screens included)
2. Color palette (if custom)
3. Component styles (buttons, inputs, cards)
4. Typography (font families, sizes)
5. Spacing rules
6. Responsive breakpoints

OUTPUT:
Create lib/design/design_specs.md with all specifications.
```

### Option 2: Use Design System You Already Have

Your design likely follows the PocketLock design system:
- ✅ Dark mode (teal accent #2DD4BF, amber alerts #F59E0B)
- ✅ Plus Jakarta Sans typography
- ✅ 4px spacing grid
- ✅ Material 3 components

If your design matches, you can use `theme.dart` and `components.dart` directly.

---

## Full Project Setup with Claude Code

Here's a complete prompt to set up everything at once:

```
claude-code: Initialize the complete PocketLock Flutter project.

PROJECT: PocketLock - Private Shared Expense Tracker

REQUIREMENTS:

1. PROJECT STRUCTURE:
   Create complete folder hierarchy:
   - lib/main.dart (entry point)
   - lib/config/ (theme, routes, config)
   - lib/core/ (encryption, widgets, utils)
   - lib/features/ (auth, dashboard, expenses, etc.)
   - assets/ (images, fonts)
   - test/ (unit, widget, integration tests)

2. DEPENDENCIES:
   Create pubspec.yaml with all packages:
   - flutter_riverpod (state management)
   - go_router (navigation)
   - drift (local database)
   - cryptography (encryption)
   - supabase_flutter (backend)
   - google_mlkit_text_recognition (OCR)
   - camera (receipt scanning)
   - local_auth (biometric)
   - midtrans_sdk (payments)
   - (and 20+ more from PocketLock_PRD_v1.3)

3. DESIGN SYSTEM:
   Add files:
   - lib/config/theme.dart (colors, typography, spacing)
   - lib/core/widgets/components.dart (reusable UI)

4. INITIAL FILES:
   - lib/main.dart (basic app structure)
   - lib/config/routes.dart (GoRouter setup)
   - lib/core/encryption/encryption_service.dart
   - pubspec.yaml
   - .gitignore

5. VERSION CONTROL:
   - Initialize git
   - Create initial commit

FOLLOW: PocketLock_PRD_v1.3.md for all specifications
USE DESIGN: theme.dart and components.dart provided
```

Claude Code will execute this and create your entire project structure.

---

## Developing Screens with Claude Code

Once initialized, build screens using simple prompts:

### Example 1: Build Welcome Screen

```
claude-code: Create the Welcome screen for auth flow.

REQUIREMENTS:
- File: lib/features/auth/presentation/pages/welcome_page.dart
- Use components.dart (PrimaryButton, GhostButton)
- Apply theme.dart colors and typography
- Design from Couple Expense Tracker.html (if using custom design)

LAYOUT:
- App logo centered
- Tagline: "Track together. Trust no one else."
- Two buttons: "Create Account" (primary) + "I Have an Account" (ghost)
- Security badge at bottom: "🔒 End-to-end encrypted"

NAVIGATION:
- Tap "Create Account" → create_account_page
- Tap "I Have an Account" → password_login_page

DESIGN SPECS:
[Use colors from theme.dart: AppColors.accentTeal, AppColors.textPrimary, etc.]
```

Claude Code will:
1. Create the file
2. Implement full widget
3. Apply styling
4. Add navigation
5. Show you the code

### Example 2: Build Create Account Page

```
claude-code: Create the Create Account page.

FILE: lib/features/auth/presentation/pages/create_account_page.dart

COMPONENTS:
- TextInputField for email
- PasswordInputField for password
- Password strength indicator (linear progress bar)
- PrimaryButton for "Create Account"
- GhostButton for "I Already Have an Account"

LOGIC:
- Email validation (email format check)
- Password validation (min 8 chars, complexity)
- Real-time password strength calculation
- Call AuthRepository.createAccount() on submit
- Show loading state
- Navigate to recovery_phrase_page on success
- Show error banner on failure

STYLING:
- Use components from components.dart
- Use AppTypography and AppColors from theme.dart
- Spacing: AppSpacing constants
```

---

## Building with Claude Code: Step-by-Step

### Phase 1: Foundation (Done via Single Prompt)

```
claude-code: Complete Phase 1 setup for PocketLock.

PHASE 1 TASKS:
1. ✅ Create Flutter project structure
2. ✅ Add all dependencies (pubspec.yaml)
3. ✅ Copy theme.dart and components.dart
4. ✅ Create lib/main.dart with app initialization
5. ✅ Create lib/config/routes.dart with GoRouter
6. ✅ Create lib/core/encryption/encryption_service.dart
7. ✅ Create lib/core/utils/validators.dart
8. ✅ Initialize git

COMPLETION CHECK:
- Run: flutter pub get
- Run: flutter run -d emulator-5554
- App should launch with placeholder screen
```

This single prompt accomplishes 3–4 hours of manual setup.

### Phase 2: Auth Screens (5–6 prompts)

```
claude-code: Build all authentication screens (Phase 2).

SCREENS TO BUILD:
1. welcome_page.dart
2. create_account_page.dart
3. recovery_phrase_page.dart
4. recovery_confirm_page.dart
5. biometric_setup_page.dart
6. invite_partner_page.dart
7. partner_join_page.dart
8. biometric_unlock_page.dart
9. password_login_page.dart

Each screen:
- Use components from components.dart
- Apply theme.dart colors/typography
- Implement navigation with GoRouter
- Add basic state management (Riverpod)
- Implement form validation
- Show loading/error states

BUILD ORDER:
Start with welcome_page, then create_account, then recovery_phrase, etc.
Each is dependent on previous being functional.
```

### Phase 3: Dashboard & Expenses (5–6 prompts)

```
claude-code: Build dashboard and expenses screens (Phase 3).

SCREENS:
1. dashboard_page.dart (with charts)
2. dashboard_empty_page.dart
3. expenses_list_page.dart
4. expenses_search_filter.dart
5. expense_detail_page.dart
6. add_expense_page.dart (manual entry)
7. add_expense_ocr_page.dart (receipt scanning)

FEATURES:
- Dashboard: hero card, budget health, category breakdown, trends
- Expenses: grouped by date, search/filter, edit/delete
- Add expense: manual entry, category suggestion, OCR
- All using BudgetProgressBar, ExpenseRow, CategoryChip components

CHARTS:
- Category breakdown: use fl_chart
- Monthly trend: use fl_chart
- Both populated from mock data initially
```

### Phase 4: Settings & Payment (3–4 prompts)

```
claude-code: Build settings and payment screens (Phase 4).

SCREENS:
1. settings_page.dart
2. budget_limits_page.dart
3. categories_page.dart
4. recovery_phrase_display_page.dart
5. device_management_page.dart
6. paywall_page.dart
7. payment_success_page.dart

FEATURES:
- Settings: profile, budget limits, categories, devices
- Recovery: display 12-word phrase (requires auth)
- Paywall: show features, price (Rp 149k), upgrade button
- Payment: Midtrans integration (scaffold for now)

STYLING:
Apply StatusBadge, InfoBanner, BaseCard components
```

---

## Integration with Your Design

### If Using Your Custom Design:

```
claude-code: Integrate custom design specifications.

YOUR DESIGN FILE: Couple Expense Tracker.html

EXTRACT FROM DESIGN:
1. Component styles (button colors, border radius, padding)
2. Typography (font sizes, weights, line heights)
3. Color palette (if different from PocketLock defaults)
4. Spacing/layout grid
5. Component states (hover, active, disabled)

APPLY TO PROJECT:
1. Update lib/config/theme.dart with custom colors
2. Update lib/core/widgets/components.dart styles
3. Ensure all screens match design pixel-perfectly
4. Add custom component styling if needed
5. Test responsive layouts

COMPARISON:
- If design matches PocketLock system → use as-is
- If design differs → update theme.dart and components.dart
```

---

## Running the Project with Claude Code

### Initialize Dependencies

```bash
claude-code: Install all Flutter dependencies.

COMMAND: flutter pub get

VERIFY:
- Check pubspec.lock created
- Confirm no conflicts
```

### Test on Android Emulator

```bash
claude-code: Run the app on Android emulator.

COMMAND: flutter run -d emulator-5554

VERIFY:
- App launches
- Welcome screen displays
- No build errors
- Hot reload works (modify a string, save, reload)
```

### Test on iOS (if upgrading RAM)

```bash
claude-code: Build for iOS simulator.

COMMAND: 
- cd ios
- pod install
- cd ..
- flutter run -d iphone

VERIFY:
- App launches on simulator
- Screen renders correctly
- No memory pressure
```

---

## Key Claude Code Commands

### File Operations

```bash
# Create new file
claude-code: Create lib/features/auth/pages/welcome_page.dart with [content]

# Edit existing file
claude-code: Update lib/config/theme.dart to add [change]

# View file
claude-code: Show me lib/main.dart

# Delete file
claude-code: Delete lib/old_file.dart
```

### Flutter Commands

```bash
# Get dependencies
claude-code: Run: flutter pub get

# Format code
claude-code: Run: flutter format lib/

# Analyze code
claude-code: Run: flutter analyze

# Run tests
claude-code: Run: flutter test

# Build APK
claude-code: Run: flutter build apk --release

# Build IPA
claude-code: Run: flutter build ios --release
```

### Project Organization

```bash
# Create multiple files at once
claude-code: Create project structure for auth feature:
- lib/features/auth/presentation/pages/
- lib/features/auth/presentation/widgets/
- lib/features/auth/presentation/providers/
- lib/features/auth/data/repositories/
- lib/features/auth/data/models/

# Organize existing files
claude-code: Move all files in lib/widgets/ to lib/core/widgets/
```

---

## Workflow: From Design to Code

### Step 1: Examine Your Design
```
claude-code: Analyze my custom design file (Couple Expense Tracker.html).

EXTRACT:
1. All screens included
2. Color palette
3. Typography
4. Component styles
5. Layout patterns
6. Spacing

CREATE: lib/design/DESIGN_SPECS.md with findings
```

### Step 2: Compare with PocketLock System
```
claude-code: Compare my design to PocketLock design system.

COMPARE:
- My colors vs AppColors (theme.dart)
- My typography vs AppTypography
- My spacing vs AppSpacing
- My components vs components.dart

OUTPUT:
- Differences found (if any)
- What needs updating
- Recommendation: use as-is or modify
```

### Step 3: Build First Screen
```
claude-code: Build the welcome screen matching my design.

MY DESIGN: Couple Expense Tracker.html (welcome screen section)

USE:
- My custom colors (from DESIGN_SPECS.md)
- My typography
- My layout/spacing
- My component styles

IMPLEMENT: lib/features/auth/presentation/pages/welcome_page.dart
```

### Step 4: Create Screen by Screen
Repeat Step 3 for each screen in development_roadmap.md, following your design.

---

## Memory Transfer to Claude Code

Everything you need is already documented:

### 1. Product Knowledge
- **Source:** PocketLock_PRD_v1.3.md
- **Include in prompts:** When building payment, encryption, or critical features
- **Example:** "Follow payment flow from PocketLock_PRD_v1.3 (Section 9.3)"

### 2. Technical Architecture
- **Source:** flutter_project_setup.md + architecture diagrams
- **Include in prompts:** When structuring features or databases
- **Example:** "Use repository pattern from flutter_project_setup.md"

### 3. Design System
- **Source:** theme.dart + components.dart
- **Include in prompts:** Every screen build
- **Example:** "Use AppColors.accentTeal and PrimaryButton from components.dart"

### 4. Development Plan
- **Source:** development_roadmap.md
- **Include in prompts:** To know which screen next
- **Example:** "Build screen X from Phase Y section of development_roadmap.md"

### 5. Design
- **Source:** Your custom Couple Expense Tracker.html
- **Include in prompts:** For pixel-perfect implementation
- **Example:** "Match styling from my Couple Expense Tracker design"

---

## Sample Claude Code Workflow (Complete)

Here's how a full development session looks:

```
# Session 1: Setup (30 min)

claude-code: Initialize PocketLock Flutter project.
[Provides all requirements from flutter_project_setup.md]
→ Creates entire project structure automatically

# Session 2: Theme & Components (15 min)

claude-code: Add design system files.
[Pastes theme.dart and components.dart content]
→ Creates lib/config/theme.dart and lib/core/widgets/components.dart

# Session 3: Phase 1 Complete (1 hour)

claude-code: Complete Phase 1 foundation.
[Specifies all Phase 1 tasks]
→ Creates encryption service, validators, routes, main.dart

# Session 4: Welcome Screen (20 min)

claude-code: Build welcome_page.dart matching my design.
[References both components.dart and custom design]
→ Creates welcome page with navigation

# Session 5: Auth Flow (2 hours)

claude-code: Build all auth screens (Phase 2).
[Lists 9 screens to build in order]
→ Creates all auth pages with state management

# Session 6: Dashboard (1.5 hours)

claude-code: Build dashboard screens with charts.
[Specifies dashboard requirements]
→ Creates dashboard, expenses list, add expense forms

# Session 7: Settings & Payment (1 hour)

claude-code: Build settings and paywall screens.
[Specifies UI and Midtrans integration]
→ Creates settings pages and payment scaffolds

# Total time: ~6 hours with Claude Code
# Equivalent manual effort: ~40 hours
```

---

## Tips for Working with Claude Code

### 1. Be Specific in Prompts
```
❌ DON'T: "Build the dashboard"
✅ DO: "Build dashboard_page.dart with hero card showing 
         'Rp 5.247.000', budget health chips, and fl_chart 
         category breakdown. Use AppColors.accentTeal and 
         BudgetProgressBar component."
```

### 2. Reference Your Documentation
```
"Follow the specifications from development_roadmap.md, Phase 3, Screen 3.1.
Match colors from theme.dart and use components from components.dart.
Implement styling from my Couple Expense Tracker design."
```

### 3. Ask for Multiple Things at Once
```
"Create 3 screens:
1. dashboard_page.dart (with charts)
2. expenses_list_page.dart (with grouping)
3. add_expense_page.dart (with form)

Use this order → build all 3 together for consistency."
```

### 4. Iterate on Styling
```
"The welcome_page.dart you built looks good, but:
- Increase button border radius to 12px (AppRadius.md)
- Change accent color to AppColors.accentTeal
- Add security badge at bottom

Update welcome_page.dart with these changes."
```

---

## Next Steps (Right Now)

### Step 1: Install Claude Code (if not installed)

```bash
# Install
curl https://modelcontextprotocol.io/claude-code/install.sh | bash

# Verify
claude-code --version
```

### Step 2: Set API Key

```bash
# Add to terminal
export ANTHROPIC_API_KEY="your-api-key"

# Or permanently (add to ~/.zshrc or ~/.bashrc)
echo 'export ANTHROPIC_API_KEY="your-api-key"' >> ~/.zshrc
source ~/.zshrc
```

### Step 3: Start Development

```bash
# Create directory
mkdir pocketlock
cd pocketlock

# First Claude Code command (initialize project)
claude-code: Initialize the complete PocketLock Flutter project.

PROJECT: PocketLock - Private Shared Expense Tracker

SPECIFICATIONS:
[Paste the full requirements from flutter_project_setup.md]
```

Claude Code will build your entire project structure automatically.

---

## Troubleshooting

### If Claude Code Doesn't Create Files

```bash
# Check you have proper API key
echo $ANTHROPIC_API_KEY

# Check Claude Code is installed
which claude-code

# Check Flutter is installed
flutter --version

# Initialize project manually first
flutter create --empty pocketlock
cd pocketlock

# Then use Claude Code for file creation
claude-code: Add design system to existing project...
```

### If Build Fails

```bash
# Clean and rebuild
flutter clean
flutter pub get

# Check dependencies
flutter pub outdated

# Analyze issues
flutter analyze

# Then ask Claude Code to fix
claude-code: Fix the following build error: [paste error]
```

---

## You're Ready

You have:
1. ✅ Complete product documentation
2. ✅ Design system (theme + components)
3. ✅ Development roadmap (screens to build)
4. ✅ Your custom design (Couple Expense Tracker)
5. ✅ Laptop assessment (you can ship)
6. ✅ Claude Code setup guide (this file)

**Next:** Open terminal, install Claude Code, and run your first initialization prompt.

**You're going from 0 to shipping in 4–5 weeks.** 🚀
