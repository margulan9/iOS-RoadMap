# Level 3 · Intermediate

> Goal: understand memory, concurrency, and architecture patterns well enough to write reliable production code.
> Prerequisites: Level 2 completed.

**[← Level 2](level-2-core-ios.md)** | **[Level 4 →](level-4-advanced.md)**

---

## Topic Map

```mermaid
flowchart TD
    PREV([ Level 2 ]) --> SWD

    subgraph SWD["Swift"]
        direction TB
        sw1["Generics Advanced"] --> sw2["Method Dispatch"]
        sw2 --> sw3["Big O for Collections"]
        sw3 --> sw4["Protocol Composition & Extension"]
        sw4 --> sw5["Opaque & Boxed Types (deep dive)"]
    end

    subgraph MEM["Memory"]
        direction TB
        m1["Autoreleasepool"] --> m2["COW & COA"]
        m2 --> m3["Capture List"]
        m3 --> m4["Weak Object Array"]
    end

    subgraph ARCH["Architecture & Design Patterns"]
        direction TB
        a1["SOLID Principles"] --> a2["IoC & Dependency Injection"]
        a2 --> a3["Composition over Inheritance"]
        a3 --> a4["GoF Design Patterns"]
        a4 --> a5["Cocoa Design Patterns"]
        a5 --> a6["Protocol-Oriented Design"]
    end

    subgraph UI3["UI Advanced"]
        direction TB
        u1["CALayer vs UIView"] --> u2["Core Animation"]
        u2 --> u3["Responder Chain & Hit Testing"]
        u3 --> u4["Run Loop"]
        u4 --> u5["Reusable Cell Issues"]
    end

    subgraph MT["Multithreading"]
        direction TB
        t1["Thread · Multithreading vs Parallelism"] --> t2["GCD — Barrier · Groups · QoS"]
        t2 --> t3["Operations & OperationQueue"]
        t3 --> t4["GCD vs Operation"]
        t4 --> t5["Async/Await Basics"]
        t5 --> t6["Concurrency Problems — race · deadlock · priority inversion"]
    end

    subgraph TEST["Testing"]
        direction TB
        te1["UI Tests"] --> te2["Testing Pyramid"]
        te2 --> te3["Page Object Pattern"]
        te3 --> te4["Swift Testing Framework"]
    end

    subgraph PERS["Persistence"]
        direction TB
        p1["Core Data Advanced\nmigrations · threading · NSFetchedResultsController"] --> p2["SwiftData Intro"]
    end

    subgraph CMB["Combine"]
        direction TB
        c1["Publishers & Subscribers"] --> c2["Operators & Transformations"]
        c2 --> c3["Error Handling in Combine"]
        c3 --> c4["Combine + SwiftUI"]
    end

    SWD --> MEM --> ARCH --> UI3 --> MT --> TEST --> PERS --> CMB --> NEXT([ Level 4 ])

    style PREV fill:#007AFF,color:#fff,stroke:#0055B3
    style NEXT fill:#FF3B30,color:#fff,stroke:#C9190B
```

---

## Swift

- [ ] Generics advanced — generic types, `where` clauses, associated types
- [ ] Method dispatch — static, dynamic, witness table, message dispatch
- [ ] Big O for each collection — insert, lookup, delete for Array, Dictionary, Set
- [ ] Protocol Composition (`SomeProtocol & AnotherProtocol`)
- [ ] Protocol Extension — default implementations, constrained extensions
- [ ] Opaque types (`some`) vs Boxed types (`any`) — deep dive

---

## Memory

- [ ] Autoreleasepool — when and why to use it
- [ ] COW (Copy-on-Write) — how Swift implements it for value types
- [ ] COA (Copy-on-Assignment)
- [ ] Capture list in closures — `[weak self]`, `[unowned self]`, strong capture
- [ ] Weak object array — `NSHashTable`, `NSPointerArray`

---

## Architecture & Design Patterns

- [ ] SOLID principles — Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion
- [ ] Inversion of Control (IoC)
- [ ] Dependency Injection — constructor, property, method injection
- [ ] Composition over Inheritance
- [ ] GoF Design Patterns — creational, structural, behavioral (key patterns: Factory, Singleton, Observer, Decorator, Strategy, Facade, Adapter)
- [ ] Cocoa Design Patterns — Delegate, Target-Action, KVO, Notification, Responder Chain
- [ ] Protocol-Oriented Design

---

## UI Advanced

- [ ] `CALayer` vs `UIView` — relationship, when to use each
- [ ] Core Animation — `CABasicAnimation`, `CAKeyframeAnimation`, `CAAnimationGroup`
- [ ] Responder Chain — how events travel through the hierarchy
- [ ] Hit testing — `hitTest(_:with:)`, `point(inside:with:)`
- [ ] Run Loop — modes, sources, timers
- [ ] Reusable cell issues — state persistence, image flickering, race conditions

---

## Multithreading

- [ ] Thread — `Thread` class, main vs background
- [ ] Multithreading vs Parallelism — conceptual difference
- [ ] GCD — `DispatchQueue`, serial vs concurrent, global queues
- [ ] GCD Barrier — `async(flags: .barrier)` for safe concurrent reads/writes
- [ ] GCD Groups — `DispatchGroup`, `notify`, `wait`
- [ ] QoS levels — userInteractive, userInitiated, default, utility, background, and common pitfalls
- [ ] `Operation` and `OperationQueue` — dependencies, cancellation, KVO
- [ ] GCD vs Operation — when to choose each
- [ ] Async/Await basics — `async`, `await`, `Task`
- [ ] Concurrency problems — race conditions, deadlocks, priority inversion

---

## Testing

- [ ] UI Tests — `XCUITest`, element queries, interactions
- [ ] Testing Pyramid — unit / integration / UI proportions
- [ ] UI Testing with Page Object pattern
- [ ] Swift Testing framework — `@Test`, `#expect`, `#require`, parameterized tests

---

## Persistence

- [ ] Core Data advanced — migrations (lightweight and manual), `NSFetchedResultsController`, threading rules
- [ ] SwiftData intro — `@Model`, `@Query`, `ModelContainer`

---

## Combine

- [ ] Publishers and Subscribers
- [ ] Operators — `map`, `filter`, `flatMap`, `combineLatest`, `merge`, `zip`
- [ ] Error handling — `catch`, `replaceError`, `retry`
- [ ] Combine + SwiftUI — `@Published`, `ObservableObject`, `.onReceive`

---

**Resources**

- [Tinkoff iOS Interview Guide](https://www.tinkoff.ru/career/it/interview/mobile/?internal_source=it_interview)
- [Data Persistence in iOS](https://iosapptemplates.com/blog/ios-development/data-persistence-ios-swift)

---

**Next:** [Level 4 — Advanced →](level-4-advanced.md)
