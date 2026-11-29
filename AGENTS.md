# PROJECT KNOWLEDGE BASE

**Updated:** 2026-04-29
**Status:** 1.0 release candidate on TestFlight

## Issue Tracking

GitHub Issues: https://github.com/jbcrane13/GrowWise/issues — use `gh issue create/list/view`.

## Agent Readiness

Before starting work, read **`docs/architecture/ADR.md`** for architecture decisions.

| Resource | Location | Purpose |
|----------|----------|---------|
| ADRs | `docs/architecture/ADR.md` | Architecture decisions with rationale |
| Design spec | `docs/superpowers/specs/2026-03-09-full-ui-redesign-design.md` | Full UI redesign specification |
| PRD | `docs/product/gardening-app-prd.md` | Product requirements |

## Worktree setup

Run `bash scripts/setup-worktree.sh` in every new worktree before starting work. It is noninteractive and rerunnable: it checks that Swift, SwiftLint, SwiftFormat and git-lfs are installed (it never installs them) and enables and verifies the codex-review gate through `~/.claude/scripts/enable-review-gate.sh` (set `SKIP_REVIEW_GATE=1` on a host without Codex). It runs no builds or tests (those run on mac-mini over SSH) and leaves secrets, branches, pulls and pushes alone.

## Agent skills

### Issue tracker

GitHub Issues on `jbcrane13/GrowWise`, through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five triage roles map to this repo's labels: `triage`, `status:needs-info`, `status:ready`, `needs:blake`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: the architecture records are in `docs/architecture/ADR.md`. `GLOSSARY.md` does not exist yet; it is created at the repo root when the first domain term is defined (the domain-modeling convention). See `docs/agents/domain.md`.

## OVERVIEW

GrowWise (branded **Cultivation**) is an iOS gardening companion app (iOS 17+) using Swift 6 strict concurrency, SwiftData with CloudKit sync, and SwiftUI. After a full UI redesign (March 2026), i[...]

## STRUCTURE

```
GrowWise/                    # App shell (entry point, assets, info.plist, CloudKit schemas)
GrowWisePackage/             # Core Swift Package (all logic)
  Sources/
    GrowWiseModels/          # @Model classes, Enums (no dependencies, CloudKit-ready)
    GrowWiseServices/        # Business logic, security, CloudKit (@Observable, Actors)
    GrowWiseFeature/         # SwiftUI views (Strict MV architecture)
      Design/                # CultivationTheme.swift — single source of truth for all tokens
      Views/
        Garden/              # GardenView, GardenViewModel, GardenHeroHeader,
        │                    #   GardenBedSection, PlantQuickCard
        Home/                # HomeView, HomeViewModel, HomeHeroHeader
        Journal/             # JournalView
      Components/            # Shared UI: ViewModifiers.swift, GardenComponents.swift,
      │                      #   StatCard.swift
      OnboardingFlow/        # Onboarding wizard
      Main/MainAppView.swift # Root 4-tab TabView
  Tests/
    GrowWiseModelsTests/     # Model generation & defaults tests
    GrowWiseServicesTests/   # Logic and service tests
    GrowWiseFeatureTests/    # View and integration tests (GardenRepositoryTests)
GrowWiseUITests/             # Xcode UI tests (some skipped post-redesign)
docs/                        # ADRs, specs, runbooks, security docs
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| UI / Screens | `GrowWiseFeature/Views/` | 4-tab: Home, Garden, Journal, Profile |
| Design tokens | `GrowWiseFeature/Design/CultivationTheme.swift` | Colors, spacing, radius, animation, gradients |
| Shared UI components | `GrowWiseFeature/Design/ViewModifiers.swift` | GlassCard, GlassPill, IconBubble, StatusDot, GradientButtonStyle |
| Garden components | `GrowWiseFeature/Design/GardenComponents.swift` | PlantRow, BedGroupHeader, CompanionTipCard, TaskRow |
| Garden hero/bed | `GrowWiseFeature/Views/Garden/` | GardenHeroHeader, GardenBedSection, PlantQuickCard |
| Data / Persistence | `GrowWiseModels/` | SwiftData models, all properties optional |
| Business logic / Auth | `GrowWiseServices/` | DataService, KeychainManager, NotificationService, etc. |
| App entry point | `GrowWise/` | MainAppView init, CloudKit schemas |
| Tests | `GrowWisePackage/Tests/` | Swift Testing (`@Test`) + XCTest |

## NAVIGATION — 4 TABS

```
MainAppView (TabView)
├── Home    — Task dashboard (today's care tasks, grouped by urgency)
├── Garden  — Hero screen: plant list grouped by bed/area (primary feature tab)
├── Journal — Timeline of plant journal entries
└── Profile — Settings + learning tutorials
```

**Garden tab detail:**
- `GardenHeroHeader`: garden selector chips + total plant count + alert badge
- Grouped `LazyVStack`: plants grouped by `Plant.bed` (`GardenBed?` — nil = "Unassigned" section)
- Plant tap → `PlantQuickCard` bottom sheet → "View Full Details" → `PlantDetailView` push
- "Add Container" → `CreateBedSheet` → saves `GardenBed` linked to selected `Garden`
- `AddPlantSheet`: garden picker → bed picker (or inline "New Garden"/"New Container" creation)
- Long-press plant row → context menu → "Delete Plant"

## DESIGN SYSTEM — CultivationTheme

**File:** `GrowWisePackage/Sources/GrowWiseFeature/Design/CultivationTheme.swift`

Design language: **Clean Minimal + Premium** with glass-morphism.

Key tokens:
- Background: `#0C0C0C` (adaptive dark/light)
- Card surface: `rgba(255,255,255,0.04)` + `.ultraThinMaterial` + 1px border
- CTA gradient: `#2d6a4f → #52b788` (brand green)
- Status: alert=`#FF453A`, warning=`#FFD60A`, healthy=`#30D158`
- Typography: `.fontDesign(.rounded)` for headlines/CTAs
- Animations: spring-based throughout

Shared UI components (all in `ViewModifiers.swift`):
- `.glassCard()` — glass-morphism card modifier
- `GlassPill` — chip/toggle selector
- `IconBubble(systemName:color:size:iconSize:)` — tinted icon bubble
- `StatusDot(status:)` — health status indicator
- `GradientButtonStyle()` — full-width CTA button

## NAMING CONVENTIONS

All naming rules are enforced by SwiftLint (`.swiftlint.yml`). Violations block CI.

### Swift identifiers

| Construct | Convention | Example |
|-----------|------------|---------|
| Types, structs, classes, enums, protocols | `UpperCamelCase` | `GardenBed`, `BedType`, `DataService` |
| Enum cases | `lowerCamelCase` | `raisedBed`, `planterBox` |
| Enum raw values (String) | `snake_case` | `"raised_bed"`, `"planter_box"` |
| Functions and methods | `lowerCamelCase` | `loadGardens()`, `savePlant()` |
| Properties and variables | `lowerCamelCase` | `selectedBed`, `availableGardens` |
| Constants | `lowerCamelCase` (Swift style) | `brandLeaf`, `screenPadding` |
| Generic type parameters | Single `UpperCamelCase` letter or short noun | `T`, `Content`, `Element` |
| Acronyms in names | Treat as single word | `urlString` not `URLString`; `id` not `ID` |

### File naming

| Content | Convention | Example |
|---------|------------|---------|
| SwiftUI View | `UpperCamelCase` matching the primary type | `GardenView.swift`, `CreateBedSheet.swift` |
| `@Model` class | `UpperCamelCase` matching the type | `GardenBed.swift`, `Plant.swift` |
| `@Observable` service | `UpperCamelCase` + `Service` suffix | `DataService.swift`, `NotificationService.swift` |
| ViewModel | `UpperCamelCase` + `ViewModel` suffix | `GardenViewModel.swift` |
| Test file | Mirrors source file + `Tests` suffix | `GardenViewModelTests.swift` |

### Accessibility identifiers

Pattern: `{screen}_{element}_{descriptor}` — all `snake_case`.

```swift
// Good
.accessibilityIdentifier("garden_button_addbed")
.accessibilityIdentifier("addplant_textfield_name")
.accessibilityIdentifier("moveplant_bed_unassigned")

// Bad — wrong case, wrong separator
.accessibilityIdentifier("gardenButtonAddBed")
.accessibilityIdentifier("add-plant-text-field")
```

### SwiftData model properties

All `@Model` properties use `lowerCamelCase` and are optional for CloudKit compatibility:

```swift
// Good
public var gardenType: GardenType?
public var createdDate: Date?

// Bad — wrong case
public var GardenType: GardenType?
public var created_date: Date?
```

### Enforced by SwiftLint

- `identifier_name` — enforces `lowerCamelCase` for variables/functions, min length 2
- `type_name` — enforces `UpperCamelCase` for types, min length 3
- `modifier_order` — consistent modifier ordering (`public nonisolated static`)
- Custom `no_print_statements`, `todo_with_issue`, `fixme_with_issue` rules

---

## CONVENTIONS

- **Architecture:** Strict MV (Model-View). NO ViewModels (ADR-002). Exception: `GardenViewModel`/`HomeViewModel` for complex data grouping (ADR-015).
- **State:** `@State private var viewModel = GardenViewModel()` (not `@StateObject`)
- **Services:** Injected via `@Environment(Service.self)` — never instantiated locally in views
- **Observation:** `@Observable` only — never `ObservableObject`/`@Published`
- **Concurrency:** `@MainActor` for UI-bound services; Actors for concurrent state; `async/await`
- **Persistence:** SwiftData. All `@Model` properties optional or have defaults for CloudKit compatibility
- **Navigation:** `.sheet` for views that own their own `NavigationStack`; `navigationDestination(item:)` for standard pushes (ADR-012)
- **Error Handling:** No silent `try?` in views (ADR-007). `do/catch` with error state + alert for user-facing ops
- **Security:** Custom encryption stack (KeychainStorageService, SecureEnclaveKeyManager, KeyRotationManager) — may simplify in future
- **Issue Tracking:** Use GitHub Issues — `gh issue list --repo jbcrane13/GrowWise --label status:ready`

## ANTI-PATTERNS (DO NOT DO)

- **DO NOT** create `ObservableObject`/`@Published` ViewModels
- **DO NOT** use `@StateObject` — use `@State`
- **DO NOT** use `DispatchQueue` — use `async/await`
- **DO NOT** use `CoreData` — use SwiftData
- **DO NOT** hard-code colors, spacing, or radii — use `CultivationTheme.*`
- **DO NOT** use `.navigationDestination` for views that own their own `NavigationStack` (use `.sheet`)
- **NEVER** force-unwrap optionals (`plant.name!`)
- **NEVER** crash on init failure — multi-level fallback pattern
- **DO NOT** save files to root folder — place inside appropriate package target
- **DO NOT** initialize services locally in views — inject via `@Environment`
- **DO NOT** use `print()` — use `OSLog.Logger` with privacy annotations
- **DO NOT** run `xcodebuild test` locally — always SSH to mac-mini

## BUILD & TEST COMMANDS

> **CRITICAL:** Tests run on mac-mini via SSH, never locally.

```bash
# Build verification
ssh mac-mini "cd ~/Projects/GrowWise && xcodebuild -workspace GrowWise.xcworkspace -scheme GrowWise -sdk iphonesimulator build CODE_SIGN_IDENTITY='' CODE_SIGNING_REQUIRED=NO 2>&1 | tail -5"

# Swift package tests (fast)
ssh mac-mini "cd ~/Projects/GrowWise/GrowWisePackage && swift test 2>&1 | tail -20"

# SwiftLint
swiftlint lint --strict --config .swiftlint.yml
swiftlint lint --fix --config .swiftlint.yml

# SwiftFormat
swiftformat --config .swiftformat GrowWisePackage/Sources GrowWise

# Push to remote
git push
```

## TOOLING & QUALITY GATES

- **SwiftLint** — `.swiftlint.yml` in root. Runs via pre-commit hook.
- **SwiftFormat** — `.swiftformat` in root. Runs via pre-commit hook.
- **Pre-commit hooks** — quality hook (SwiftLint + SwiftFormat). If broken: re-run hook install script.
- **CI** — `.github/workflows/ci.yml` runs lint, format, tests, tech debt scan
- **Deploy** — `.github/workflows/deploy.yml` — triggered on `v*` tag push

## ACCESSIBILITY

**Mandatory:** Every interactive element MUST have `.accessibilityIdentifier("screen_element_descriptor")`.

Pattern: `{screen}_{element}_{descriptor}` (e.g., `garden_button_addbed`, `quickcard_button_water`)

No identifier = rejected.

## ENVIRONMENT & SECURITY

- No runtime secrets needed for local development — all secrets managed via iOS Keychain on-device
- See `.env.example` for Apple developer account configuration
- **Never log PII** — `OSLog.Logger` with `.private`/`.sensitive` annotations
- All security events through `AuditLogger`
- See `docs/security/` for full security documentation

## TECH DEBT TRACKING

TODOs must reference a GitHub issue:
```swift
// TODO(#123): description of what needs doing
```

## DEPLOYMENT & OBSERVABILITY

- **Deploy target:** TestFlight → App Store
- **Crashes:** App Store Connect → TestFlight / Xcode Organizer
- **CloudKit:** CloudKit Console
- **Error tracking:** Sentry (integrated in GrowWiseServices)
- **Analytics:** Amplitude (integrated in GrowWiseServices)
- **Runbooks:** `docs/runbooks/` — CloudKit sync, Keychain loss, crash on launch, migration failure

## SESSION CLOSE PROTOCOL

Before ending a session:
1. `git status` — verify what changed
2. `git add <files>` — stage code changes
3. `git commit -m "..."` — commit
4. `git push` — push to remote (mandatory)
5. `git push` — push to remote (mandatory)

## Activity — 2026-05-01
- 646a82d Potential fix for pull request finding
- fd22693 Potential fix for pull request finding
- d98a16c Potential fix for pull request finding
- a2d6c55 feat(#274): updateReminder cancels/reschedules notification
- 5bc80e3 feat(#274): updateReminder prefills default message on type change
- c34f785 feat(#274): updateReminder recalculates nextDueDate on schedule change
- 155995c feat(#274): updateReminder mutates editable fields and persists
- 43fe642 feat(#274): updateReminder validates title and custom frequency days
- 0aa10ca feat(#274): add ReminderError cases and updateReminder stub
- a9b4258 docs(#274): add implementation plan for full reminder editing
- e03b71e docs(#274): add design spec for full reminder editing
- e8e1f11 fix: resolve Swift 6 concurrency build failures for CodeQL analysis
- 8c5a7d4 Initial plan
- 2976bfd chore(#275): add SwiftLint no_growwise_user_facing custom rule
- 9fd7070 chore(#275): rename emergency SQLite filename prefix to Cultivation
- d4ac7c6 feat(#275): unify club invite share copy under ClubInviteSharing helper
- e5bb8d2 feat(#275): rename AR camera permission copy to Cultivation
- 0afc7e0 feat(#275): rename test-notification body to Cultivation
- 9ffaf73 feat(#275): rename paywall headline to "Unlock Cultivation Premium"
- 297c66d feat(#275): rename paywall tier label to Cultivation Pro/Premium
- d37c683 docs(#275): add implementation plan for Cultivation rename
- ce3bbbf docs(#275): add design spec for Cultivation rename + SwiftLint guard
- 78e1e9e Update docs, archive skill file, add accessibility IDs

## Activity — 2026-05-02
- c69aea1 Use 'some Sendable' in preload signature
- 9011e6e fix: Swift 6 concurrency fixes for Release archive
- a54b562 chore: bump build 1777745186 for TestFlight RC
- b299d58 Add 2026-05-01 activity log to AGENTS.md

## Activity — 2026-05-03
- f57563e fix(#284): replace file-scope SwiftLint suppressions with targeted directives
- 62af77e fix(#279): map createSmartReminder baseFrequencyDays to logical ReminderFrequency
- f34dadb fix(#213): serialize SwiftUI/SwiftData feature test suites to eliminate signal 5/11 crash
- 4a0bc47 fix(#284): resolve all swiftlint --strict violations
- 3eb8e19 Update AGENTS.md
- f8b7d10 Update AGENTS.md

## Activity — 2026-05-04
- c3e6aa7 fix: serialize FeatureFlagServiceTests to eliminate UserDefaults state leak
- 644f337 fix: stabilize ReminderServiceUpdateTests timing assertion

## Activity — 2026-05-11
- 1acc15f chore(deps): bump github.com/amplitude/amplitude-swift
- 09b3be2 chore(deps): bump github.com/getsentry/sentry-cocoa in /GrowWisePackage

## Activity — 2026-05-15
- 02eafa7 chore: bump build to 1777745189 (1777745188 already on TestFlight)
- c2d347b chore: bump build to 1777745188 for TestFlight
- c8ddb95 fix: address 1.0 release blockers

## Activity — 2026-05-18
- (no commits)

## Activity — 2026-05-21
- 628b04d fix: LightMeter shows recoverable error state instead of stuck loading
- 99aa716 fix: mark non-observable LightMeterService internals @ObservationIgnored
- e73faab fix: resolve iOS sim Swift 6 errors in LightMeterService
- 05121bb fix: mark LightMeterService static math nonisolated
- d3d7d0b feat: light meter utility (camera lux estimate) — closes #356

## Activity — 2026-05-22
- (no commits)

## Activity — 2026-05-23
- (no commits)

## Activity — 2026-05-24
- 0c012ba feat(#358): add club member profiles

## Activity — 2026-05-27
- chore: bump build to 1777746192 for TestFlight
