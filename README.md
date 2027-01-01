# Handball Quiz (iOS)

**手球規則測驗 iOS** (`handball-quiz-ios`) — 100% offline-first indoor handball rules quiz (432 IHF questions across 19 rule chapters + built-in 2025 rulebook lookup) in Traditional Chinese (Hong Kong) and English.

| | |
| --- | --- |
| **Web PWA** | [`handball-quiz-web`](https://github.com/tanjt107/handball-quiz-web) ([Live](https://tanjt107.github.io/handball-quiz-web/)) |
| **Privacy Policy** | [https://tanjt107.github.io/handball-quiz-web/privacy/](https://tanjt107.github.io/handball-quiz-web/privacy/) |
| **Data source** | `hk-handball-api` (`/v1/rules/manifest` & `/v1/snapshots/rules/*`) |
| **Platform** | iOS 18+ (SwiftUI, Swift 6, XcodeGen) |

## Local setup

**Prerequisites:** Xcode 16+, [XcodeGen](https://github.com/yonaskolb/XcodeGen) (if modifying `project.yml`).

```bash
xcodegen generate
open HandballRulesQuiz.xcodeproj
```

Build from CLI:

```bash
xcodebuild -project HandballRulesQuiz.xcodeproj \
  -scheme HandballRulesQuiz \
  -destination 'generic/platform=iOS Simulator' \
  build CODE_SIGN_ALLOWED=NO
```
