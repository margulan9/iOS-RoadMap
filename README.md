<div align="center">

# 📱 iOS Developer RoadMap

![Swift](https://img.shields.io/badge/Swift-5.9+-F05138?style=for-the-badge&logo=swift&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-15+-147EFB?style=for-the-badge&logo=xcode&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-iOS%2016+-000000?style=for-the-badge&logo=apple&logoColor=white)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**A structured, visual learning path from zero to expert iOS developer.**
Designed for new learners, juniors, and mid-level developers who want a clear path forward.

[🚀 Start Here](#-level-1--foundation) · [📚 Resources](resources.md) · [🤝 Contributing](#-contributing)

</div>

---

## 🗺️ The Path

```mermaid
flowchart LR
    L1["Level 1 · Foundation\nSwift Basics · UIKit · Data · Git"]
    L2["Level 2 · Core iOS\nNetworking · Persistence · Architecture · Testing"]
    L3["Level 3 · Intermediate\nMemory · Concurrency · Design Patterns · Combine"]
    L4["Level 4 · Advanced\nInternals · Sync Primitives · Tooling · Security"]
    L5["Level 5 · Expert\nCI/CD · Platform · System Design · Accessibility · Localization"]

    L1 --> L2 --> L3 --> L4 --> L5

    style L1 fill:#34C759,color:#fff,stroke:#248A3D
    style L2 fill:#007AFF,color:#fff,stroke:#0055B3
    style L3 fill:#FF9F0A,color:#1C1C1E,stroke:#E65100
    style L4 fill:#FF3B30,color:#fff,stroke:#C9190B
    style L5 fill:#AF52DE,color:#fff,stroke:#8944AB
```

> **Rule of thumb:** Aim for ~80% coverage of each level before moving on. Depth beats speed.

---

## 📋 Prerequisites

Before you begin, make sure you have:

- [ ] A Mac running macOS Ventura or later
- [ ] Xcode 15+ installed from the App Store
- [ ] Basic programming concepts (variables, loops, functions)
- [ ] An Apple ID (free — no paid developer account needed to start)

No prior Swift or mobile experience required.

---

## 🎯 Levels at a Glance

| # | Level | Focus Areas | What You'll Build | Time Estimate |
|---|-------|-------------|-------------------|---------------|
| 1 | 🟢 **Foundation** | Swift basics · UIKit · Data · Git | Your first iOS app | 4–8 weeks |
| 2 | 🔵 **Core iOS** | Networking · Persistence · Architecture · Testing | Production-ready apps | 6–10 weeks |
| 3 | 🟡 **Intermediate** | Memory · Concurrency · Design Patterns · Combine | Reliable, well-structured code | 8–12 weeks |
| 4 | 🔴 **Advanced** | Internals · Sync Primitives · Tooling · Security | Deep iOS understanding | 10–16 weeks |
| 5 | 🟣 **Expert** | CI/CD · Platform · Accessibility · Localization · System Design | Engineer at scale | Ongoing |

---

## 🟢 Level 1 — Foundation

> **Goal:** Build and ship your first iOS app to a simulator.

**Topics:**
- Swift fundamentals — types, optionals, closures, error handling
- UIKit basics — UIViewController, UIView, Auto Layout
- Data — UserDefaults, basic JSON parsing with Codable
- Git — commits, branches, pull requests

**By the end you can build:**
- A to-do list app
- A simple weather app using a public API
- A multi-screen app with navigation

📖 [Level 1 Details →](levels/level-1-foundation.md)

---

## 🔵 Level 2 — Core iOS

> **Goal:** Ship production-ready apps with real data and solid architecture.

**Topics:**
- Networking — URLSession, async/await, REST APIs
- Persistence — Core Data, SwiftData, Keychain
- Architecture — MVC, MVVM, Coordinator pattern
- Testing — XCTest, unit tests, UI tests

**By the end you can build:**
- A full CRUD app with a remote backend
- An app with offline-first support
- A codebase another developer can read and extend

> Finishing Levels 1 and 2 puts you in a solid position to apply for **internship** or **junior iOS developer** roles.

📖 [Level 2 Details →](levels/level-2-core-ios.md)

---

## 🟡 Level 3 — Intermediate

> **Goal:** Write code that performs, scales, and doesn't surprise you.

**Topics:**
- Memory management — ARC, retain cycles, Instruments
- Concurrency — Swift Concurrency (async/await, actors), GCD
- Design Patterns — Factory, Observer, Decorator, Dependency Injection
- Combine — publishers, subscribers, reactive data flow

**By the end you can build:**
- Apps with zero memory leaks (verified with Instruments)
- Smooth, non-blocking UIs under heavy network load
- Reactive UIs with Combine pipelines

📖 [Level 3 Details →](levels/level-3-intermediate.md)

---

## 🔴 Level 4 — Advanced

> **Goal:** Understand iOS from the inside out.

**Topics:**
- Swift & memory internals — metatypes, HeapObject, existential container, side tables
- Sync Primitives — locks, semaphores, actors, structured concurrency
- Tooling — Instruments, build system, code signing, environments
- Security — certificate pinning, biometrics, privacy manifests

**By the end you can:**
- Profile and fix performance issues with Instruments
- Secure apps that handle sensitive user data properly
- Debug any crash — even in production

📖 [Level 4 Details →](levels/level-4-advanced.md)

---

## 🟣 Level 5 — Expert

> **Goal:** Engineer at scale. Design, deliver, and ship to the world.

**Topics:**
- CI/CD — Fastlane, GitHub Actions, Xcode Cloud, TestFlight automation
- Platform — Core ML, ARKit, WidgetKit, cross-platform (macOS · watchOS · visionOS)
- System Design — modularization, large codebase architecture
- Accessibility & Localization

**By the end you can:**
- Own an app's entire release pipeline
- Design a multi-module architecture for a team
- Ship to a global audience with full accessibility support

📖 [Level 5 Details →](levels/level-5-expert.md)

---

## 🚀 Start Here Today

```
1. Fork this repo
2. Open levels/level-1-foundation.md
3. Check off topics as you learn them
4. Build at least one project per level
5. Move on when you hit ~80% coverage
```

**First resource to open:** [Apple's Swift Tour](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/guidedtour/) — free, official, and the best starting point.

---

## ❓ FAQ

**Q: Do I need to know another programming language first?**
No. Swift is beginner-friendly. Start at Level 1.

**Q: Should I use SwiftUI or UIKit?**
Start with UIKit at Level 1 — it teaches you how iOS actually works. SwiftUI is introduced at Level 2 and deepened throughout.

**Q: How long will the whole roadmap take?**
Realistically 1–2 years of consistent effort. Most people are productive juniors after Levels 1–2 (3–6 months).

**Q: Can I skip levels?**
You can, but each level builds directly on the previous one. If something in Level 3 feels confusing, the answer is almost always in Level 2.

---

## 🤝 Contributing

Found a missing topic, a broken link, or a better resource?
**PRs are welcome.** Please:

- Keep additions level-appropriate
- Include a source link for any new resource
- Follow the existing file structure

---

<div align="center">

Made with ❤️ for the iOS community
⭐ Star this repo if it helped you — it helps others find it

</div>
