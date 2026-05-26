# Level 2 · Core iOS Developer

> Goal: build and ship production-ready apps with networking, persistence, and a proper architecture.
> Prerequisites: Level 1 completed.

**[← Level 1](level-1-foundation.md)** | **[Level 3 →](level-3-intermediate.md)**

---

## Topic Map

```mermaid
flowchart LR
    PREV([ Level 1 ]) --> SWD

    subgraph SWD["Swift Deeper"]
        direction TB
        sw1["Protocols & Protocol Extensions"] --> sw2["Generics Basics"]
        sw2 --> sw3["Closures Deep Dive"]
        sw3 --> sw4["Opaque & Boxed Types (intro)"]
        sw4 --> sw5["Property Wrappers"]
        sw5 --> sw6["DRY · KISS · YAGNI · WET"]
    end

    subgraph NET["Networking"]
        direction TB
        n1["URLSession — GET · POST · PUT · DELETE"] --> n2["REST API Principles"]
        n2 --> n3["JSON Parsing with Codable"]
        n3 --> n4["Error Handling in Networking"]
    end

    subgraph UI2["UI"]
        direction TB
        u1["Frame vs Bounds"] --> u2["Compressing & Hugging Priority"]
        u2 --> u3["SwiftUI Fundamentals"]
    end

    subgraph MEM["Memory Intro"]
        direction TB
        m1["Value vs Reference Types"] --> m2["Stack vs Heap"]
        m2 --> m3["ARC Basics"]
    end

    subgraph ARCH["Architecture Intro"]
        direction TB
        a1["MVC"] --> a2["MVVM"]
    end

    subgraph PERS["Persistence"]
        direction TB
        p1["Keychain"] --> p2["File System"]
        p2 --> p3["Core Data Basics"]
    end

    subgraph TEST["Testing Basics"]
        direction TB
        t1["XCTest · Unit Tests"] --> t2["Test Definitions"]
        t2 --> t3["Given-When-Then Pattern"]
    end

    subgraph TOOLS["Tools"]
        direction TB
        to1["Xcode Project & Workspace"] --> to2["SPM · Cocoapods · Carthage"]
    end

    SWD --> NET --> UI2 --> MEM --> ARCH --> PERS --> TEST --> TOOLS --> NEXT([ Level 3 ])

    style PREV fill:#34C759,color:#fff,stroke:#248A3D
    style NEXT fill:#FF9F0A,color:#1C1C1E,stroke:#E65100
```

---

## Swift Deeper

- [ ] Protocols — defining, conforming, default implementations
- [ ] Protocol extensions
- [ ] Generics basics — type parameters, constraints
- [ ] Closures — capture semantics, escaping vs non-escaping, `@autoclosure`
- [ ] Opaque types (`some`) and Boxed types (`any`) — intro
- [ ] Property wrappers — `@State`, `@Binding`, `@ObservedObject`, custom wrappers
- [ ] DRY, WET, KISS, YAGNI principles

> **Resources:**
> [POP Part 1 — Habr](https://habr.com/ru/articles/473798/) ·
> [Generics Part 2 — Habr](https://habr.com/en/companies/otus/articles/463789/) ·
> [Generic Type Constraints — Swift by Sundell](https://www.swiftbysundell.com/articles/using-generic-type-constraints-in-swift-4/) ·
> [Closures — SwiftLee](https://www.avanderlee.com/swift/trailing-escaping-closures/) ·
> [Opaque & Boxed Types — Swift Book](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/opaquetypes/) ·
> [Property Wrappers — Swift by Sundell](https://www.swiftbysundell.com/articles/property-wrappers-in-swift/) ·
> [KISS, DRY, YAGNI — Habr](https://habr.com/en/companies/itelma/articles/546372/)

---

## Networking

- [ ] `URLSession` — `URLRequest`, `URLSessionTask`, `dataTask`
- [ ] Async/Await with URLSession (modern approach)
- [ ] HTTP methods — GET, POST, PUT, DELETE
- [ ] REST API principles — endpoints, status codes, headers
- [ ] JSON parsing with `Codable` / `Decodable` / `Encodable`
- [ ] Error handling — response validation, network errors

> **Resources:**
> [URLSession Async/Await — SwiftLee](https://www.avanderlee.com/concurrency/urlsession-async-await-network-requests-in-swift/) ·
> [Codable Cheat Sheet — Hacking with Swift](https://www.hackingwithswift.com/articles/119/codable-cheat-sheet) ·
> [Generic Networking APIs — Swift by Sundell](https://www.swiftbysundell.com/articles/creating-generic-networking-apis-in-swift/) ·
> [NetworkKit — GitHub](https://github.com/ilkerulusoy/NetworkKit)

---

## UI

- [ ] Frame vs Bounds — what each represents, when they differ
- [ ] Compressing and Hugging priority in AutoLayout
- [ ] SwiftUI fundamentals — `View`, `VStack`, `HStack`, `ZStack`, `List`, `NavigationStack`
- [ ] SwiftUI state management — `@State`, `@Binding`, `@ObservedObject`, `@EnvironmentObject`
- [ ] SwiftUI modifiers and view composition
- [ ] SwiftUI view lifecycle — `onAppear`, `.task`, `onDisappear`

> **Resources:**
> [Frame & Bounds — YouTube](https://www.youtube.com/watch?v=pLXwrbdU7eI) ·
> [Frame vs Bounds — Medium](https://vmityuklyaev.medium.com/различие-frame-и-bounds-в-ios-frame-vs-bounds-in-ios-4e5aee5ed477) ·
> [Content Hugging & Compression — Medium](https://abhimuralidharan.medium.com/ios-content-hugging-and-content-compression-resistance-priorities-476fb5828ef) ·
> [SwiftUI Уроки Часть 1 — Habr](https://habr.com/ru/articles/796029/) ·
> [SwiftUI View Lifecycle — Swift by Sundell](https://www.swiftbysundell.com/articles/the-lifecycle-and-semantics-of-a-swiftui-view/) ·
> [Lifecycle Methods in SwiftUI](https://medium.com/better-programming/view-life-cycle-methods-in-swiftui-b7fa9f0e8dfb) ·
> [Thinking in SwiftUI — objc.io](https://www.objc.io/books/thinking-in-swiftui/) ·
> [SwiftUI Interview Questions — GitHub](https://github.com/shobhakartiwari/SwiftUI-Interview-Questions)

---

## Memory Intro

- [ ] Value types vs Reference types — when each is copied
- [ ] Stack vs Heap — allocation, lifetime
- [ ] ARC basics — strong, weak, unowned references

> **Resources:**
> [Value Types and Reference Types — Vadim Bulavin](https://www.vadimbulavin.com/value-types-and-reference-types-in-swift/) ·
> [Memory in Swift 0 to 1 — Habr](https://habr.com/en/companies/hh/articles/546856/) ·
> [ARC: Strong, Weak, Unowned — Vadim Bulavin](https://www.vadimbulavin.com/swift-memory-management-arc-strong-weak-and-unowned/)

---

## Architecture Intro

- [ ] MVC (Model-View-Controller) — iOS default, strengths and weaknesses
- [ ] MVVM (Model-View-ViewModel) — data binding, separation of concerns

> **Resources:**
> [Архитектурные паттерны в iOS — Badoo](https://habr.com/ru/companies/badoo/articles/281162/) ·
> [MV(X) Patterns — Habr](https://habr.com/ru/companies/croc/articles/549590/) ·
> [Охота на мифический MVC — Habr](https://habr.com/ru/articles/321050/) ·
> [Stop using MVVM for SwiftUI — Apple Forums](https://developer.apple.com/forums/thread/699003)

---

## Persistence

- [ ] Keychain — storing sensitive data (tokens, passwords)
- [ ] File system — Documents, Caches, Temporary directories, `FileManager`
- [ ] Core Data basics — `NSManagedObject`, `NSManagedObjectContext`, fetch requests

> **Resources:**
> [Как хранить данные в iOS — Habr](https://habr.com/en/companies/redmadrobot/articles/730316/) ·
> [Keychain Data Protection — Apple](https://support.apple.com/en-kz/guide/security/secb0694df1a/web) ·
> [Restricting Keychain Item Accessibility — Apple Docs](https://developer.apple.com/documentation/security/restricting-keychain-item-accessibility) ·
> [Data Persistence in iOS — iOS App Templates](https://iosapptemplates.com/blog/ios-development/data-persistence-ios-swift)

---

## Testing Basics

- [ ] `XCTest` framework setup
- [ ] Unit tests — structure, naming conventions
- [ ] Test definitions — test target, test class, test method
- [ ] Given-When-Then pattern (AAA: Arrange-Act-Assert)

> **Resources:**
> [Unit Testing in Swift — Medium](https://blorenzop.medium.com/swift-unit-tets-530a8d271f4d) ·
> [Test Definitions — Uncle Bob](https://blog.cleancoder.com/uncle-bob/2017/05/05/TestDefinitions.html) ·
> [Podlodka #83 — TDD](https://soundcloud.com/podlodka/podlodka-11-tdd)

---

## Tools

- [ ] Xcode project vs workspace — targets, schemes, build settings
- [ ] Swift Package Manager (SPM) — adding and managing dependencies
- [ ] Cocoapods — `Podfile`, `pod install`, integration
- [ ] Carthage — basic usage and comparison with SPM

---

---

> Completing Levels 1 and 2 puts you in a solid position to apply for **internship** or **junior iOS developer** roles. Well done — keep going.

**Next:** [Level 3 — Intermediate →](level-3-intermediate.md)
