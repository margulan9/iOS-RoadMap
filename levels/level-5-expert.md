# Level 5 · Expert

> Goal: engineer iOS at scale — CI/CD pipelines, platform breadth, system design, accessibility, and localization.
> Prerequisites: Level 4 completed.

**[← Level 4](level-4-advanced.md)** | **[← RoadMap overview](../README.md)**

---

## Topic Map

```mermaid
flowchart LR
    PREV([ Level 4 ]) --> CICD

    subgraph CICD["CI/CD & Deployment"]
        direction TB
        cd1["Fastlane — lanes · match · gym · pilot"] --> cd2["Xcode Cloud"]
        cd2 --> cd3["GitHub Actions for iOS"]
        cd3 --> cd4["Code Signing at Scale"]
        cd4 --> cd5["App Store Connect & TestFlight"]
        cd5 --> cd6["App Store Submission Process"]
    end

    subgraph ASW["Advanced Swift"]
        direction TB
        as1["Swift Macros — @Observable · @Model · custom macros"] --> as2["Result Builders"]
        as2 --> as3["Swift 6 Strict Concurrency"]
    end

    subgraph PADV["Persistence Advanced"]
        direction TB
        pa1["SwiftData Advanced\nRelationships · Migrations · Querying · Performance"]
    end

    subgraph PLAT["Platform & Frameworks"]
        direction TB
        pl1["Core ML — model integration · Vision · NLP"] --> pl2["ARKit — scene setup · object detection · face tracking"]
        pl2 --> pl3["Cross-Platform — macOS · tvOS · watchOS · visionOS"]
        pl3 --> pl4["App Extensions — widgets · share · action extensions"]
        pl4 --> pl5["Deep Linking & Universal Links"]
    end

    subgraph ACCS["Accessibility"]
        direction TB
        ac1["VoiceOver & Accessibility Labels"] --> ac2["WCAG 2.1 Compliance"]
        ac2 --> ac3["Dynamic Type · Color Contrast · Touch Targets"]
    end

    subgraph LOCA["Localization"]
        direction TB
        l1["String Catalogs (.xcstrings)"] --> l2["RTL Language Support"]
        l2 --> l3["Locale-Aware Formatting — dates · numbers · currency"]
    end

    subgraph SYS["System Design"]
        direction TB
        sd1["iOS System Design Interviews — scalable architecture"] --> sd2["Build Time Optimization\nmodularization · parallelism · caching"]
        sd2 --> sd3["Large Codebase Modular Architecture\nfeature modules · shared frameworks · dependency graph"]
    end

    CICD --> ASW --> PADV --> PLAT --> ACCS --> LOCA --> SYS --> DONE([ Expert ])

    style PREV fill:#FF3B30,color:#fff,stroke:#C9190B
    style DONE fill:#AF52DE,color:#fff,stroke:#8944AB
```

---

## CI/CD & Deployment

- [ ] Fastlane — `lane`, `match` (code signing), `gym` (build), `pilot` (TestFlight upload), `deliver` (App Store)
- [ ] Xcode Cloud — workflows, triggers, test plans, artifacts
- [ ] GitHub Actions for iOS — `xcodebuild` in CI, simulators, caching derived data
- [ ] Code signing at scale — provisioning profiles, certificates rotation, `fastlane match`
- [ ] App Store Connect — metadata, screenshots, App Review guidelines
- [ ] TestFlight — beta distribution, internal vs external testers, feedback
- [ ] App Store submission — versioning, release notes, phased release

> **Resources:**
> [Fastlane Getting Started](https://docs.fastlane.tools/getting-started/ios/setup/) ·
> [Xcode Cloud — Apple Docs](https://developer.apple.com/documentation/xcode/getting-started-with-xcode-cloud) ·
> [GitHub Actions for iOS](https://docs.github.com/en/actions/use-cases-and-examples/deploying/installing-an-apple-certificate-on-macos-runners-for-xcode-development)

---

## Advanced Swift

- [ ] Swift macros — `@attached`, `@freestanding`, `@Observable`, `@Model`, writing custom macros
- [ ] Result builders — `@resultBuilder`, use cases (SwiftUI `ViewBuilder`, custom DSLs)
- [ ] Swift 6 strict concurrency — complete concurrency checking, migration strategies, `Sendable` enforcement

> **Resources:**
> [Swift Macros — SwiftLee](https://www.avanderlee.com/swift/macros/) ·
> [Result Builders — Swift by Sundell](https://www.swiftbysundell.com/articles/deep-dive-into-swift-function-builders/) ·
> [Swift 6 Migration — SwiftLee](https://www.avanderlee.com/concurrency/swift-6-migrating-xcode-projects-packages/)

---

## Persistence Advanced

- [ ] SwiftData advanced — `@Relationship`, `FetchDescriptor`, `SortDescriptor`, `#Predicate`
- [ ] SwiftData migrations — `VersionedSchema`, `MigrationStage`
- [ ] SwiftData performance — lazy loading, batch fetching, background contexts

> **Resources:**
> [SwiftData — Apple Docs](https://developer.apple.com/documentation/swiftdata)

---

## Platform & Frameworks

- [ ] Core ML — integrating `.mlmodel` files, `Vision` framework for image tasks, NLP with `NaturalLanguage`
- [ ] ARKit — `ARSession`, `ARSCNView`, `ARWorldTrackingConfiguration`, plane detection
- [ ] macOS — `AppKit` vs `SwiftUI`, `NSWindowController`, `Catalyst`
- [ ] watchOS — `WatchKit`, complications, `WKExtensionDelegate`, communication with iOS
- [ ] tvOS — focus engine, `UICollectionView` layouts for TV
- [ ] visionOS — `RealityKit`, `ImmersiveSpace`, `WindowGroup`
- [ ] App Extensions — WidgetKit, Share Extension, Action Extension, Notification Content Extension
- [ ] Deep Linking — custom URL schemes, Universal Links, `NSUserActivity`

> **Resources:**
> [Core ML — Apple Docs](https://developer.apple.com/documentation/CoreML/integrating-a-core-ml-model-into-your-app) ·
> [ARKit — Apple Docs](https://developer.apple.com/documentation/arkit/arkit-in-ios) ·
> [WidgetKit — Apple Docs](https://developer.apple.com/documentation/widgetkit/creating-a-widget-extension) ·
> [Universal Links — Apple Docs](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app) ·
> [What is Long Polling?](https://www.pubnub.com/guides/long-polling/)

---

## Accessibility

- [ ] VoiceOver — `accessibilityLabel`, `accessibilityHint`, `accessibilityTraits`
- [ ] WCAG 2.1 Level AA compliance for mobile
- [ ] Dynamic Type — `UIFontMetrics`, scalable custom fonts
- [ ] Color contrast ratios — minimum 4.5:1 for text
- [ ] Touch target sizes — minimum 44×44 pt
- [ ] Accessibility audits — Accessibility Inspector in Xcode
- [ ] Voice Control support

> **Resources:**
> [Accessibility Checklist — Hacking with Swift](https://www.hackingwithswift.com/articles/91/checklist-how-to-make-your-ios-app-more-accessible) ·
> [WCAG 2.1 Mobile — W3C](https://www.w3.org/WAI/standards-guidelines/mobile/) ·
> [Accessibility — Apple Docs](https://developer.apple.com/accessibility/)

---

## Localization

- [ ] String Catalogs (`.xcstrings`) — Xcode 15+ unified format
- [ ] RTL language support — `UISemanticContentAttribute`, layout mirroring
- [ ] Locale-aware formatting — `DateFormatter`, `NumberFormatter`, `Locale`
- [ ] Plural handling — `stringsdict`, String Catalog pluralization rules
- [ ] Testing localization — scheme language overrides, pseudolanguages

> **Resources:**
> [Discover String Catalogs — WWDC 2023](https://developer.apple.com/videos/play/wwdc2023/10155/)

---

## System Design

- [ ] iOS system design interviews — offline-first apps, feed pagination, image caching, real-time sync
- [ ] Build time optimization — modularization, parallel compilation, explicit modules, derived data caching
- [ ] Large codebase modular architecture — feature modules, shared framework layers, public/internal/private API boundaries, avoiding circular dependencies

> **Resources:**
> [System Design Interview for iOS — Medium](https://medium.com/@akash.verma272/system-design-interview-for-ios-application-412bccb9705d) ·
> [iOS System Design — YouTube](https://www.youtube.com/watch?v=UBmT1XUw2Dk) ·
> [Leetcode Patterns — YouTube](https://www.youtube.com/watch?v=uCwqp5CKPSU)

---

**[← RoadMap overview](../README.md)**
