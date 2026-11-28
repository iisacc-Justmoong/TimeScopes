# Time Scopes

Time Scopes is a SwiftUI iOS app for visualizing life-time metrics, calendar and reminder events, and Screen Time usage in the Pulse tab.

**Features**
- Home dashboard with life-time and remaining-time metrics.
- Calendar and Reminders timeline views (read-only).
- Pulse Screen Time reports (weekly, daily, and today).
- Pulse Daily Journal now accepts direct entry capture without rotating prompt questions.
- Preferences tab for managing permissions.

**Requirements**
- iOS 18.5 deployment target (see project settings).
- Screen Time data requires a real device and user authorization.

**Build**
```bash
open "Time Scopes.xcodeproj"
```

```bash
xcodebuild -scheme "Time Scopes" -derivedDataPath "$PWD/build" build
```

**Tests (TDD)**
```bash
xcodebuild -scheme "Time Scopes" -derivedDataPath "$PWD/build" test -destination "platform=iOS Simulator,name=iPhone 17"
```

```bash
scripts/ci/run_tests_with_coverage.sh
```

- `scripts/ci/run_tests_with_coverage.sh` executes tests with code coverage and applies a minimum coverage gate. Xcode build outputs use `build/`; result bundles use `resources/.state/test-results/`.
- Journal changes are covered by Pulse view rendering tests and WidgetSnapshot legacy decode coverage.
- Weekly Rhythm widget chart bounds are covered by `WidgetLayoutMetricsTests`.
- Coverage threshold can be overridden per run:
  - `MIN_COVERAGE=55 scripts/ci/run_tests_with_coverage.sh`
- The previously cited workflow `.github/workflows/ios-tests.yml` is not present in `.github/workflows/`, so automatic CI on `main`, `codex/**` pushes and pull requests is not configured in this tree. Run the tests locally with the `xcodebuild` and `scripts/ci/run_tests_with_coverage.sh` commands above.

**Permissions**
- Calendar access (EventKit).
- Reminders access (EventKit).
- Screen Time access (FamilyControls + DeviceActivity).

**Project Structure**
- `src/Time Scopes/` SwiftUI app source.
- `src/Time Scopes/App/View/` screens and reusable views.
- `src/Time Scopes/App/Domain/` models and calculation services.
- `src/Time Scopes/App/Data/` persistence and store abstractions.
- `src/Time Scopes/App/Events/` and `src/Time Scopes/App/User/` time/event calculations and user state.
- `src/Time Scopes/App/Utility/` UI helpers and date utilities.
- `src/PulseReportExtension/` DeviceActivity report extension used by Pulse.
- `Resource/` design assets and screenshots (not shipped in the app bundle).

## Source layout

Application and library projects live under `src/`; automated test projects live under `tests/`. Build configuration stays at the root, and all build output belongs under `build/`.

<!-- workspace-docs:readme:start -->
## Documentation entry points

- Human overview: this English `README.md`.
- Agent instructions: [AGENT.md](AGENT.md).
- Human documentation: [documentation index](docs/README.md).
- Structured agent documentation: [agent index](docs/agent-index.json).
<!-- workspace-docs:readme:end -->
