# Level 1 · Foundation

> Goal: learn core Swift and build your first real iOS app.
> No prior iOS experience required — basic programming knowledge helps.

**[← RoadMap overview](../README.md)** | **[Level 2 →](level-2-core-ios.md)**

---

## Topic Map

```mermaid
flowchart TD
    START([ Start Here ]) --> SB

    subgraph SB["Swift Basics"]
        direction TB
        s1["Variables · Constants · Types"] --> s2["Optionals & nil Handling"]
        s2 --> s3["Control Flow · Guard"]
        s3 --> s4["Functions & Closures"]
        s4 --> s5["Enums · Structs · Classes"]
        s5 --> s6["Properties · Extensions · Error Handling"]
        s6 --> s7["OOP · POP · Declarative vs Imperative"]
    end

    subgraph UI["UI Basics"]
        direction TB
        u1["Xcode IDE & Concepts"] --> u2["App Lifecycle"]
        u2 --> u3["ViewController Lifecycle"]
        u3 --> u4["AutoLayout Basics"]
        u4 --> u5["UITableView & UICollectionView"]
        u5 --> u6["Navigation Controllers"]
        u6 --> u7["UIGestureRecognizer"]
    end

    subgraph DA["Data"]
        direction TB
        d1["UserDefaults"]
        d2["Property List"]
    end

    subgraph TO["Tools"]
        direction TB
        t1["Git: commits · branches · PRs · merge conflicts"]
    end

    SB --> UI --> DA --> TO --> NEXT([ Level 2 ])

    style START fill:#34C759,color:#fff,stroke:#248A3D
    style NEXT fill:#007AFF,color:#fff,stroke:#0055B3
```

---

## Swift Basics

- [ ] Variables, constants, and types (`Int`, `String`, `Bool`, `Double`)
- [ ] Optionals — unwrapping, nil-coalescing, optional chaining
- [ ] Control flow — `if/else`, `switch`, `for`, `while`, `guard`
- [ ] Functions — parameters, return types, default values
- [ ] Closures — syntax, trailing closure, capturing values
- [ ] Enums — raw values, associated values
- [ ] Structs and Classes — differences, when to use each
- [ ] Properties — stored, computed, property observers (`willSet`, `didSet`)
- [ ] Extensions
- [ ] Error handling — `throw`, `try`, `catch`, `Result`
- [ ] `array`, `dictionary`, `set` — basics and common operations
- [ ] OOP (Object-Oriented Programming)
- [ ] POP (Protocol-Oriented Programming)
- [ ] Declarative vs Imperative programming

---

## UI Basics

- [ ] Xcode IDE — project navigator, canvas, inspectors, build & run
- [ ] App lifecycle — `UIApplicationDelegate`, app states
- [ ] ViewController lifecycle — `viewDidLoad`, `viewWillAppear`, `viewDidAppear`, etc.
- [ ] AutoLayout — constraints, stack views, common pitfalls
- [ ] `UITableView` & `UICollectionView` — cells, data source, delegate
- [ ] Navigation — `UINavigationController`, `UITabBarController`, push/pop/present
- [ ] `UIGestureRecognizer` — tap, swipe, pinch, pan

---

## Data

- [ ] `UserDefaults` — storing and reading simple values
- [ ] Property List (`.plist`) — structure, reading, writing

---

## Tools

- [ ] Git basics — `init`, `add`, `commit`, `push`, `pull`
- [ ] Branches — create, switch, merge
- [ ] Pull requests and code review flow
- [ ] Resolving merge conflicts

---

**Next:** [Level 2 — Core iOS Developer →](level-2-core-ios.md)
