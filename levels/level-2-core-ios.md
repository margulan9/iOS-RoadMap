# Level 2 · Core iOS Developer

> Goal: build and ship production-ready apps with networking, persistence, and a proper architecture.
> Prerequisites: Level 1 completed.

**[← Level 1](level-1-foundation.md)** | **[Level 3 →](level-3-intermediate.md)**

---

## Topic Map

```mermaid
flowchart TD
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

---

## Networking

- [ ] `URLSession` — `URLRequest`, `URLSessionTask`, `dataTask`
- [ ] Async/Await with URLSession (modern approach)
- [ ] HTTP methods — GET, POST, PUT, DELETE
- [ ] REST API principles — endpoints, status codes, headers
- [ ] JSON parsing with `Codable` / `Decodable` / `Encodable`
- [ ] Error handling — response validation, network errors

---

## UI

- [ ] Frame vs Bounds — what each represents, when they differ
- [ ] Compressing and Hugging priority in AutoLayout
- [ ] SwiftUI fundamentals — `View`, `VStack`, `HStack`, `ZStack`, `List`, `NavigationStack`
- [ ] SwiftUI state management — `@State`, `@Binding`, `@ObservedObject`, `@EnvironmentObject`
- [ ] SwiftUI modifiers and view composition

---

## Memory Intro

- [ ] Value types vs Reference types — when each is copied
- [ ] Stack vs Heap — allocation, lifetime
- [ ] ARC basics — strong, weak, unowned references

---

## Architecture Intro

- [ ] MVC (Model-View-Controller) — iOS default, strengths and weaknesses
- [ ] MVVM (Model-View-ViewModel) — data binding, separation of concerns

---

## Persistence

- [ ] Keychain — storing sensitive data (tokens, passwords)
- [ ] File system — Documents, Caches, Temporary directories, `FileManager`
- [ ] Core Data basics — `NSManagedObject`, `NSManagedObjectContext`, fetch requests

---

## Testing Basics

- [ ] `XCTest` framework setup
- [ ] Unit tests — structure, naming conventions
- [ ] Test definitions — test target, test class, test method
- [ ] Given-When-Then pattern (AAA: Arrange-Act-Assert)

---

## Tools

- [ ] Xcode project vs workspace — targets, schemes, build settings
- [ ] Swift Package Manager (SPM) — adding and managing dependencies
- [ ] Cocoapods — `Podfile`, `pod install`, integration
- [ ] Carthage — basic usage and comparison with SPM

---

**Next:** [Level 3 — Intermediate →](level-3-intermediate.md)
