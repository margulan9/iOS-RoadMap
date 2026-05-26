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
- [ ] Covariance and Contravariance in Swift

> **Resources:**
> [Method Dispatch in Swift — Habr](https://habr.com/en/articles/714830/) ·
> [Generics Part 2 — Habr](https://habr.com/en/companies/otus/articles/463789/) ·
> [Protocol Composition — Forums](https://forums.swift.org/t/protocol-extension-with-type-restriction-anyobject-class/39632/4) ·
> [POP Part 2 — Habr](https://habr.com/ru/articles/474558/) ·
> [POP Part 3 — Habr](https://habr.com/ru/articles/474830/) ·
> [Opaque Types — Swift Book](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/opaquetypes/) ·
> [Covariance and Contravariance — Medium](https://medium.com/@aunnnn/covariance-and-contravariance-in-swift-32f3be8610b9)

---

## Memory

- [ ] Autoreleasepool — when and why to use it
- [ ] COW (Copy-on-Write) — how Swift implements it for value types
- [ ] COA (Copy-on-Assignment)
- [ ] Capture list in closures — `[weak self]`, `[unowned self]`, strong capture
- [ ] Weak object array — `NSHashTable`, `NSPointerArray`

> **Resources:**
> [Autoreleasepool in Swift — SwiftRocks](https://swiftrocks.com/autoreleasepool-in-swift) ·
> [Copy-on-Write — Habr](https://habr.com/en/articles/673372/) ·
> [Copy on Write — Medium](https://medium.com/@nitingeorge_39047/copy-on-write-in-swift-b44949436e4f) ·
> [You don't (always) need [weak self]](https://medium.com/@almalehdev/you-dont-always-need-weak-self-a778bec505ef) ·
> [Золотые правила "weak self" — Habr](https://habr.com/ru/companies/otus/articles/666436/) ·
> [Swift Arrays Holding Weak References](https://www.marcosantadev.com/swift-arrays-holding-elements-weak-references/) ·
> [Swift 4 Weak References — Mike Ash](https://www.mikeash.com/pyblog/friday-qa-2017-09-22-swift-4-weak-references.html)

---

## Architecture & Design Patterns

- [ ] SOLID principles — Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion
- [ ] Inversion of Control (IoC)
- [ ] Dependency Injection — constructor, property, method injection
- [ ] Composition over Inheritance
- [ ] GoF Design Patterns — creational, structural, behavioral (Factory, Singleton, Observer, Decorator, Strategy, Facade, Adapter)
- [ ] Cocoa Design Patterns — Delegate, Target-Action, KVO, Notification, Responder Chain
- [ ] Protocol-Oriented Design

> **Resources:**
> [SOLID в Swift — Habr](https://habr.com/ru/articles/746410/) ·
> [SOLID — Sandi Metz Talk](https://www.youtube.com/watch?v=v-2yFMzxqwU) ·
> [IoC in iOS — jonfir.github.io](https://jonfir.github.io/posts/ioc-ios/) ·
> [Inversion of Control in Swift](https://blog.stackademic.com/inversion-of-control-in-swift-a-path-to-cleaner-code-406e4f4361c3) ·
> [Dependency Injection in Swift](https://blog.stackademic.com/dependency-injection-in-swift-9fa9bacedff9) ·
> [Composition vs Inheritance — SwiftLee](https://www.avanderlee.com/swift/composition-inheritance-code-architecture/) ·
> [GoF Patterns — DigitalOcean](https://www.digitalocean.com/community/tutorials/gangs-of-four-gof-design-patterns) ·
> [GoF Swift — Medium](https://medium.com/@suresh.kansujiya/gang-of-four-swift-ios-9eda6bd3e264) ·
> [Design Patterns Catalog — Refactoring Guru](https://refactoring.guru/ru/design-patterns/catalog) ·
> [Design Patterns in Swift — GitHub](https://github.com/ochococo/Design-Patterns-In-Swift) ·
> [Software Architecture — Martin Fowler](https://martinfowler.com/architecture/)

---

## UI Advanced

- [ ] `CALayer` vs `UIView` — relationship, when to use each
- [ ] Core Animation — `CABasicAnimation`, `CAKeyframeAnimation`, `CAAnimationGroup`
- [ ] Responder Chain — how events travel through the hierarchy
- [ ] Hit testing — `hitTest(_:with:)`, `point(inside:with:)`
- [ ] Run Loop — modes, sources, timers
- [ ] Reusable cell issues — state persistence, image flickering, race conditions

> **Resources:**
> [Getting Pixels onto the Screen — objc.io](https://www.objc.io/issues/3-views/moving-pixels-onto-the-screen/) ·
> [UIKit про UI? — Habr](https://habr.com/ru/companies/skyeng/articles/591423/) ·
> [CALayer & UIView — Habr](https://habr.com/en/articles/464463/) ·
> [Core Animation Performance — WWDC](https://www.youtube.com/watch?v=TQRJXLXhG2o) ·
> [Core Animation Advanced — Book](https://www.amazon.com/iOS-Core-Animation-Advanced-Techniques-ebook/dp/B00EHJCORC) ·
> [Offscreen Rendering — Habr](https://habr.com/ru/companies/e-legion/articles/415543/) ·
> [Оптимизация рендера в iOS — Habr](https://habr.com/ru/articles/647177/) ·
> [Responder Chain — Apple Docs](https://developer.apple.com/documentation/uikit/touches_presses_and_gestures/using_responders_and_the_responder_chain_to_handle_events) ·
> [Responder Chain — SwiftRocks](https://swiftrocks.com/understanding-the-ios-responder-chain.html) ·
> [Responder Chain & Hit Testing — YouTube](https://www.youtube.com/watch?v=xzzvV1WUfms) ·
> [Hit Test — Yandex Maps](https://medium.com/yandex-maps-mobile/держим-удар-с-hittest-542653d51a8c) ·
> [Run Loop in Swift — Medium](https://stevenpcurtis.medium.com/what-is-a-runloop-anyway-swift-and-ios-guide-aa574577331b) ·
> [Demystifying iOS Layout — GC](https://tech.gc.com/demystifying-ios-layout/) ·
> [WWDC 2011 — UIKit Rendering](https://www.youtube.com/watch?v=Qusz9R39ndw)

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

> **Resources:**
> [Про многопоточность 1 — Thread — Habr](https://habr.com/en/articles/572316/) ·
> [Про многопоточность 2 — GCD — Habr](https://habr.com/en/articles/578752/) ·
> [GCD and Dispatch Queues — Habr](https://habr.com/en/articles/320152/) ·
> [Про многопоточность 3 — Operation — Habr](https://habr.com/en/articles/755762/) ·
> [Operation and OperationQueue — Habr](https://habr.com/en/articles/335756/) ·
> [GCD Каверзные Вопросы — YouTube](https://www.youtube.com/watch?v=uEeFqIUXJcE) ·
> [Concurrency in iOS — Medium](https://medium.com/@ines.bokri.belgacem/concurrency-in-ios-a-developers-guide-704cf737d52f) ·
> [Master Async/Await in Swift](https://curatedios.substack.com/p/29-asyncawait) ·
> [Async/Await — SwiftLee](https://www.avanderlee.com/swift/async-await/) ·
> [Async/Await vs GCD — Habr](https://habr.com/ru/articles/727788/) ·
> [Concurrency Pitfalls — Medium](https://medium.com/@almalehdev/concurrency-visualized-part-3-pitfalls-and-conclusion-2b893e04b97d) ·
> [Thread Sanitizer & Data Races — SwiftLee](https://www.avanderlee.com/swift/thread-sanitizer-data-races/) ·
> [Swift Concurrency Glossary](https://www.massicotte.org/concurrency-glossary)

---

## Testing

- [ ] UI Tests — `XCUITest`, element queries, interactions
- [ ] Testing Pyramid — unit / integration / UI proportions
- [ ] UI Testing with Page Object pattern
- [ ] Swift Testing framework — `@Test`, `#expect`, `#require`, parameterized tests

> **Resources:**
> [Getting Started with XCUITest — Swift by Sundell](https://www.swiftbysundell.com/articles/getting-started-with-xcode-ui-testing-in-swift/) ·
> [Testing Pyramid — Hacking with Swift](https://www.hackingwithswift.com/books/testing/the-testing-pyramid) ·
> [Page Object Pattern in Swift](https://swiftwithmajid.com/2021/03/24/ui-testing-using-page-object-pattern-in-swift/) ·
> [Swift Testing Framework — SwiftLee](https://www.avanderlee.com/swift-testing/modern-unit-test/) ·
> [Mutation Testing — Podlodka](https://soundcloud.com/podlodka/podlodka-4-mutatsionnoe-testirovanie)

---

## Persistence

- [ ] Core Data advanced — migrations (lightweight and manual), `NSFetchedResultsController`, threading rules
- [ ] SwiftData intro — `@Model`, `@Query`, `ModelContainer`

> **Resources:**
> [Data Persistence in iOS — iOS App Templates](https://iosapptemplates.com/blog/ios-development/data-persistence-ios-swift) ·
> [Core Data — Apple Docs](https://developer.apple.com/documentation/coredata) ·
> [SwiftData — Apple Docs](https://developer.apple.com/documentation/swiftdata)

---

## Combine

- [ ] Publishers and Subscribers
- [ ] Operators — `map`, `filter`, `flatMap`, `combineLatest`, `merge`, `zip`
- [ ] Error handling — `catch`, `replaceError`, `retry`
- [ ] Combine + SwiftUI — `@Published`, `ObservableObject`, `.onReceive`

> **Resources:**
> [Combine Part 1 — Habr](https://habr.com/ru/companies/simbirsoft/articles/712332/) ·
> [Combine Part 2 — Habr](https://habr.com/ru/companies/simbirsoft/articles/731918/)

---

**Next:** [Level 4 — Advanced →](level-4-advanced.md)
