# Level 4 · Advanced

> Goal: understand how iOS works under the hood — memory internals, sync primitives, advanced architecture, tooling, and security.
> Prerequisites: Level 3 completed.

**[← Level 3](level-3-intermediate.md)** | **[Level 5 →](level-5-expert.md)**

---

## Topic Map

```mermaid
flowchart TD
    PREV([ Level 3 ]) --> SWI

    subgraph SWI["Swift Internals"]
        direction TB
        si1["Swift Metatypes"] --> si2["Inlinable & @_transparent"]
        si2 --> si3["Array Under the Hood"]
        si3 --> si4["Hash & Collisions"]
        si4 --> si5["OrderedSet · OrderedDictionary"]
        si5 --> si6["Unsafe Swift"]
    end

    subgraph MEMI["Memory Internals"]
        direction TB
        mi1["MRC (Manual Reference Counting)"] --> mi2["Side Tables"]
        mi2 --> mi3["HeapObject"]
        mi3 --> mi4["Existential Container"]
        mi4 --> mi5["Memory Layout"]
    end

    subgraph ARCHP["Architecture Patterns"]
        direction TB
        ap1["MVP"] --> ap2["VIPER"]
        ap2 --> ap3["Clean Architecture"]
        ap3 --> ap4["Unidirectional Data Flow"]
        ap4 --> ap5["The Composable Architecture (TCA)"]
        ap5 --> ap6["Modular Architecture"]
    end

    subgraph CONC["Concurrency Advanced"]
        direction TB
        ca1["Actors & MainActor"] --> ca2["Sendable Protocol"]
        ca2 --> ca3["Structured Concurrency — Task · TaskGroup"]
        ca3 --> ca4["Task Cancellation"]
        ca4 --> ca5["Lock · RWLock · SerialQueue · Semaphores"]
        ca5 --> ca6["Recursive Lock · Condition Lock"]
        ca6 --> ca7["Deinit: which thread calls it"]
        ca7 --> ca8["Safe Access to Global Shared State"]
    end

    subgraph UIL["UI Internals"]
        direction TB
        ul1["Layout Engine"] --> ul2["AutoLayout Internals"]
    end

    subgraph LIB["Library & Frameworks"]
        direction TB
        lb1["Static vs Dynamic Libraries"] --> lb2["Libraries vs Frameworks"]
        lb2 --> lb3["Binary Frameworks in Swift"]
        lb3 --> lb4["Cocoapods Under the Hood"]
        lb4 --> lb5["Tuist"]
    end

    subgraph XCO["Xcode & Build"]
        direction TB
        xc1["Xcode Build System"] --> xc2["Schemes & Configurations"]
        xc2 --> xc3["Managing Environments — Debug · Staging · Prod"]
        xc3 --> xc4["Code Signing & Provisioning Profiles"]
    end

    subgraph PERF["Performance & Debugging"]
        direction TB
        pf1["Instruments — Time Profiler · Allocations · Leaks"] --> pf2["Core Animation Instrument"]
        pf2 --> pf3["Memory Graph Debugger"]
        pf3 --> pf4["App Startup Optimization"]
        pf4 --> pf5["Retain Cycle Detection"]
    end

    subgraph SEC["Security"]
        direction TB
        s1["OAuth2 & Sign in with Apple"] --> s2["Biometric Auth — Face ID · Touch ID"]
        s2 --> s3["Certificate Pinning"]
        s3 --> s4["Privacy Manifests"]
    end

    SWI --> MEMI --> ARCHP --> CONC --> UIL --> LIB --> XCO --> PERF --> SEC --> NEXT([ Level 5 ])

    style PREV fill:#FF9F0A,color:#1C1C1E,stroke:#E65100
    style NEXT fill:#AF52DE,color:#fff,stroke:#8944AB
```

---

## Swift Internals

- [ ] Swift metatypes — `Type.self`, `type(of:)`, `Any.Type`, `AnyClass`
- [ ] `@inlinable` and `@_transparent` — when and why to use
- [ ] Array under the hood — contiguous storage, bridging to NSArray, capacity growth
- [ ] Hash and collisions — how `Hashable` works, collision strategies
- [ ] `OrderedSet` and `OrderedDictionary` (Swift Collections package)
- [ ] Unsafe Swift — `UnsafePointer`, `UnsafeMutableBufferPointer`, `withUnsafeBytes`
- [ ] Method Swizzling in Swift

> **Resources:**
> [Introduction to Swift Metatypes — Medium](https://medium.com/swiftcraft/introduction-to-swift-metatypes-21949842d7a) ·
> [What's .Type and .self — SwiftRocks](https://swiftrocks.com/whats-type-and-self-swift-metatypes.html) ·
> [Metatypes in Swift — Kodeco](https://www.kodeco.com/books/swift-cookbook/v1.0/chapters/7-metatypes-in-swift) ·
> [Swift Metatypes — HolySwift](https://holyswift.app/how-to-use-metatypes-in-swift/) ·
> [Что означают A.Type и A.self — Habr Q&A](https://qna.habr.com/q/468113) ·
> [Understanding @inlinable — SwiftRocks](https://swiftrocks.com/understanding-inlinable-in-swift) ·
> [Inlinable Optimization — YouTube](https://www.youtube.com/watch?v=qJR4ypzmDAg) ·
> [How Hashable Works — SwiftRocks](https://swiftrocks.com/how-hashable-works-in-swift) ·
> [Unsafe Swift — objc.io](https://www.objc.io/blog/2018/01/30/opaque-vs-unsafe-pointers/) ·
> [Method Swizzling in Swift — Guardsquare](https://www.guardsquare.com/blog/swift-native-method-swizzling)

---

## Memory Internals

- [ ] MRC (Manual Reference Counting) — `retain`, `release`, `autorelease`
- [ ] Side Tables — what they store, when they are created
- [ ] `HeapObject` — structure, reference count fields
- [ ] Existential container — how `any Protocol` is stored in memory (value buffer, witness table pointers)
- [ ] Memory Layout — `MemoryLayout<T>.size`, `.stride`, `.alignment`

> **Resources:**
> [Как устроен счетчик ссылок — Habr](https://habr.com/ru/companies/vivid_money/articles/592599/#weak_and_side_table) ·
> [Память в Swift от 0 до 1 — Habr](https://habr.com/en/companies/hh/articles/546856/) ·
> [Управление памятью в Swift — Habr](https://habr.com/ru/articles/592385/) ·
> [Управление памятью — Swiftme](https://swiftme.ru/upravlenie-pamyatyu-v-swift-8281/) ·
> [Exploring Swift Memory Layout — Mike Ash — YouTube](https://www.youtube.com/watch?v=ERYNyrfXjlg) ·
> [Swift Memory Layout Part II — Mike Ash](https://www.mikeash.com/pyblog/friday-qa-2014-08-01-exploring-swift-memory-layout-part-ii.html) ·
> [Memory Management of Value Types — SwiftRocks](https://swiftrocks.com/memory-management-and-performance-of-value-types)

---

## Architecture Patterns

- [ ] MVP (Model-View-Presenter)
- [ ] VIPER — View, Interactor, Presenter, Entity, Router
- [ ] Clean Architecture — layers, dependency rule, use cases
- [ ] Unidirectional Data Flow — Redux-style state management
- [ ] The Composable Architecture (TCA) — `Store`, `Reducer`, `Effect`
- [ ] Modular Architecture — feature modules, shared modules, dependency graph

> **Resources:**
> [Архитектурные паттерны в iOS — Habr](https://habr.com/ru/companies/croc/articles/549590/) ·
> [Clean Architecture — Habr](https://habr.com/ru/companies/croc/articles/560674/) ·
> [Clean Swift — Habr](https://habr.com/ru/articles/453986/) ·
> [Clean Architecture — Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) ·
> [Clean Architecture and MVVM on iOS — OLX Tech](https://tech.olx.com/clean-architecture-and-mvvm-on-ios-c9d167d9f5b3) ·
> [Clean Architecture + MVVM — Habr](https://habr.com/ru/articles/808923/) ·
> [VIPER — objc.io](https://www.objc.io/issues/13-architecture/viper/) ·
> [Unidirectional Data Flow — Realm Academy](https://academy.realm.io/posts/benji-encz-unidirectional-data-flow-swift/) ·
> [TCA — Point-Free Tutorials](https://pointfreeco.github.io/swift-composable-architecture/1.9.0/tutorials/meetcomposablearchitecture/) ·
> [SOA в iOS — YouTube](https://www.youtube.com/watch?v=_kPz7MrejPA) ·
> [Advanced iOS App Architecture — Kodeco](https://www.kodeco.com/books/advanced-ios-app-architecture)

---

## Concurrency Advanced

- [ ] Actors — isolation, `actor` keyword, cross-actor calls
- [ ] `@MainActor` — ensuring UI work on main thread
- [ ] `Sendable` protocol — what it means, conformance rules
- [ ] Structured concurrency — `Task`, `TaskGroup`, child tasks, cancellation propagation
- [ ] Task cancellation — `Task.isCancelled`, `checkCancellation()`
- [ ] `Lock` (`NSLock`) — basic mutual exclusion
- [ ] `RWLock` (`pthread_rwlock`) — concurrent reads, exclusive writes
- [ ] `SerialQueue` as a synchronization mechanism
- [ ] `Semaphore` (`DispatchSemaphore`) — signaling between tasks
- [ ] Recursive Lock (`NSRecursiveLock`) — reentrant locking
- [ ] Condition Lock (`NSConditionLock`) — conditional waiting
- [ ] `deinit` and threading — which thread calls it and why it matters
- [ ] Safe access to global shared state — patterns and anti-patterns

> **Resources:**
> [Swift Actors — Swift by Sundell](https://www.swiftbysundell.com/articles/swift-actors/) ·
> [Sendable Protocol — SwiftLee](https://www.avanderlee.com/swift/sendable-protocol-closures/) ·
> [Task and TaskGroup — Hacking with Swift](https://www.hackingwithswift.com/quick-start/concurrency/what-are-tasks-and-task-groups) ·
> [Thread Safety in Swift — SwiftRocks](https://swiftrocks.com/thread-safety-in-swift) ·
> [GCD Serial Queue In Depth — Medium](https://shchukin-alex.medium.com/gcd-primitives-in-depth-serial-queue-c255cf98cf55) ·
> [Semaphores in Swift — Medium](https://medium.com/@roykronenfeld/semaphores-in-swift-e296ea80f860) ·
> [DispatchSemaphore — Medium](https://medium.com/@rahulsinghrajawat/dispatchsemaphore-in-swift-43d888d3724b) ·
> [Little Book of Semaphores — PDF](https://greenteapress.com/semaphores/LittleBookOfSemaphores.pdf) ·
> [Swift Concurrency Glossary](https://www.massicotte.org/concurrency-glossary)

---

## UI Internals

- [ ] Layout Engine — how UIKit resolves constraints, `layoutSubviews` pass
- [ ] AutoLayout internals — Cassowary algorithm, constraint solving

> **Resources:**
> [Demystifying iOS Layout — GC Tech](https://tech.gc.com/demystifying-ios-layout/) ·
> [Оптимизация рендера — Habr](https://habr.com/ru/articles/647177/) ·
> [Математические основы AutoLayout — YouTube](https://www.youtube.com/watch?v=-eGciYD9i3I) ·
> [Верстка и AutoLayout — YouTube](https://www.youtube.com/watch?v=cICoVLM665Y) ·
> [WWDC 2011 — UIKit Rendering](https://www.youtube.com/watch?v=Qusz9R39ndw)

---

## Library & Frameworks

- [ ] Static vs Dynamic libraries — linking, binary size, launch time tradeoffs
- [ ] Libraries vs Frameworks — bundle structure, resources
- [ ] Binary frameworks in Swift — `.xcframework`, ABI stability, module stability
- [ ] Cocoapods under the hood — workspace generation, `xcconfig` injection, dependency resolution
- [ ] Tuist — project generation, `Project.swift`, modular workspace management

> **Resources:**
> [Разбираем iOS-приложение — Habr](https://habr.com/ru/companies/alfa/articles/858252/) ·
> [Static vs Dynamic Library in iOS — Medium](https://pratheeshbennet.medium.com/static-library-vs-dynamic-library-in-ios-55478ed53a03) ·
> [Static vs Dynamic Frameworks — EmergeTools](https://www.emergetools.com/blog/posts/static-vs-dynamic-frameworks-ios-discussion-chat-gpt) ·
> [Static vs Dynamic Libs — YouTube](https://www.youtube.com/live/IqsKGyklmL0?si=_hoW4plFdZ41vVcz) ·
> [Tuist Documentation](https://docs.tuist.io)

---

## Xcode & Build

- [ ] Xcode build system — build phases, build rules, dependency tracking
- [ ] Schemes and configurations — Debug vs Release, custom configurations
- [ ] Managing environments — `xcconfig` files, build variables, plist injection
- [ ] Code signing — certificates, provisioning profiles, entitlements
- [ ] Incremental builds and derived data

> **Resources:**
> [Building Faster in Xcode — WWDC 2018](https://developer.apple.com/videos/play/wwdc2018/408/) ·
> [Managing Environments with xcconfig — NSHipster](https://nshipster.com/xcconfig/) ·
> [Inside Code Signing — objc.io](https://www.objc.io/issues/17-security/inside-code-signing/)

---

## Performance & Debugging

- [ ] Instruments — Time Profiler (CPU), Allocations (memory), Leaks
- [ ] Core Animation instrument — off-screen rendering, blended layers, FPS
- [ ] Memory Graph Debugger — visualizing retain cycles
- [ ] App startup optimization — pre-main time, static initializers, dylib loading
- [ ] Retain cycle detection — `weak`, `unowned`, Instruments

> **Resources:**
> [Instruments — Apple Developer Tutorials](https://developer.apple.com/tutorials/instruments) ·
> [Memory Leaks & Unit Tests — SwiftLee](https://www.avanderlee.com/swift/memory-leaks-unit-tests/) ·
> [App Launch Time Optimization — SwiftLee](https://www.avanderlee.com/optimization/launch-time-performance-optimization/) ·
> [Hardcore Debugging](https://blog.jacobstechtavern.com/p/hardcore-debugging) ·
> [Impress at Interviews by Inspecting App Bundle](https://blog.jacobstechtavern.com/p/impress-at-job-interviews-by-decompiling)

---

## Security

- [ ] OAuth2 flows — authorization code, PKCE
- [ ] Sign in with Apple — implementation and requirements
- [ ] Biometric authentication — `LocalAuthentication` framework, Face ID / Touch ID
- [ ] Certificate pinning — SPKI pinning, leaf pinning, intermediate CA pinning
- [ ] Privacy Manifests — required reason APIs, `PrivacyInfo.xcprivacy`
- [ ] iOS Sandbox — app container isolation

> **Resources:**
> [Sign in with Apple — Apple Docs](https://developer.apple.com/sign-in-with-apple/) ·
> [Keychain Data Protection — Apple](https://support.apple.com/en-kz/guide/security/secb0694df1a/web) ·
> [Restricting Keychain Accessibility — Apple Docs](https://developer.apple.com/documentation/security/restricting-keychain-item-accessibility) ·
> [Certificate Check on iOS — StackOverflow](https://stackoverflow.com/questions/64737897/how-to-check-if-a-certificate-is-installed-and-trusted-on-ios) ·
> [Privacy Manifests — Apple Docs](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files) ·
> [iOS Sandbox — Medium](https://medium.com/techiepedia/demystifying-ios-ipados-sandbox-with-swift-code-8c9222d19380) ·
> [DeviceCheck — Apple Docs](https://developer.apple.com/documentation/devicecheck)

---

**Next:** [Level 5 — Expert →](level-5-expert.md)
