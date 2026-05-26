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

---

## Memory Internals

- [ ] MRC (Manual Reference Counting) — `retain`, `release`, `autorelease`
- [ ] Side Tables — what they store, when they are created
- [ ] `HeapObject` — structure, reference count fields
- [ ] Existential container — how `any Protocol` is stored in memory (value buffer, witness table pointers)
- [ ] Memory Layout — `MemoryLayout<T>.size`, `.stride`, `.alignment`

---

## Architecture Patterns

- [ ] MVP (Model-View-Presenter)
- [ ] VIPER — View, Interactor, Presenter, Entity, Router
- [ ] Clean Architecture — layers, dependency rule, use cases
- [ ] Unidirectional Data Flow — Redux-style state management
- [ ] The Composable Architecture (TCA) — `Store`, `Reducer`, `Effect`
- [ ] Modular Architecture — feature modules, shared modules, dependency graph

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

---

## UI Internals

- [ ] Layout Engine — how UIKit resolves constraints, `layoutSubviews` pass
- [ ] AutoLayout internals — Cassowary algorithm, constraint solving

---

## Library & Frameworks

- [ ] Static vs Dynamic libraries — linking, binary size, launch time tradeoffs
- [ ] Libraries vs Frameworks — bundle structure, resources
- [ ] Binary frameworks in Swift — `.xcframework`, ABI stability, module stability
- [ ] Cocoapods under the hood — workspace generation, `xcconfig` injection, dependency resolution
- [ ] Tuist — project generation, `Project.swift`, modular workspace management

**Resources**

- [Static vs Dynamic Frameworks — EmergeTools](https://www.emergetools.com/blog/posts/static-vs-dynamic-frameworks-ios-discussion-chat-gpt)
- [Static vs Dynamic Libs — YouTube](https://www.youtube.com/live/IqsKGyklmL0?si=_hoW4plFdZ41vVcz)

---

## Xcode & Build

- [ ] Xcode build system — build phases, build rules, dependency tracking
- [ ] Schemes and configurations — Debug vs Release, custom configurations
- [ ] Managing environments — `xcconfig` files, build variables, plist injection
- [ ] Code signing — certificates, provisioning profiles, entitlements
- [ ] Incremental builds and derived data

---

## Performance & Debugging

- [ ] Instruments — Time Profiler (CPU), Allocations (memory), Leaks
- [ ] Core Animation instrument — off-screen rendering, blended layers, FPS
- [ ] Memory Graph Debugger — visualizing retain cycles
- [ ] App startup optimization — pre-main time, static initializers, dylib loading
- [ ] Retain cycle detection — `weak`, `unowned`, Instruments

---

## Security

- [ ] OAuth2 flows — authorization code, PKCE
- [ ] Sign in with Apple — implementation and requirements
- [ ] Biometric authentication — `LocalAuthentication` framework, Face ID / Touch ID
- [ ] Certificate pinning — SPKI pinning, leaf pinning, intermediate CA pinning
- [ ] Privacy Manifests — required reason APIs, `PrivacyInfo.xcprivacy`

---

**Next:** [Level 5 — Expert →](level-5-expert.md)
