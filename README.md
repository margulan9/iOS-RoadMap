# iOS Developer RoadMap

A structured, visual learning path from zero to expert iOS developer.
Designed for new learners, juniors, and mid-level developers who want a clear path forward.

---

## Learning Path

```mermaid
flowchart TD
    L1["Level 1 · Foundation\nSwift Basics · UIKit · Data · Git"]
    L2["Level 2 · Core iOS\nNetworking · Persistence · Architecture · Testing"]
    L3["Level 3 · Intermediate\nMemory · Concurrency · Patterns · Combine"]
    L4["Level 4 · Advanced\nInternals · Sync Primitives · Tooling · Security"]
    L5["Level 5 · Expert\nCI/CD · Platform · System Design · a11y · i18n"]

    L1 --> L2 --> L3 --> L4 --> L5

    style L1 fill:#34C759,color:#fff,stroke:#248A3D
    style L2 fill:#007AFF,color:#fff,stroke:#0055B3
    style L3 fill:#FF9F0A,color:#1C1C1E,stroke:#E65100
    style L4 fill:#FF3B30,color:#fff,stroke:#C9190B
    style L5 fill:#AF52DE,color:#fff,stroke:#8944AB
```

---

## Levels

| # | Level | Focus | Goal |
|---|---|---|---|
| 1 | [Foundation](levels/level-1-foundation.md) | Swift basics · UIKit · Data · Git | Build your first iOS app |
| 2 | [Core iOS](levels/level-2-core-ios.md) | Networking · Persistence · Architecture · Testing | Ship production-ready apps |
| 3 | [Intermediate](levels/level-3-intermediate.md) | Memory · Concurrency · Design Patterns · Combine | Write reliable, well-structured code |
| 4 | [Advanced](levels/level-4-advanced.md) | Internals · Sync Primitives · Tooling · Security | Understand iOS under the hood |
| 5 | [Expert](levels/level-5-expert.md) | CI/CD · Platform · System Design | Engineer at scale |

---

## How to use

- Follow levels in order — each builds on the previous
- Aim for ~80% coverage of a level before moving on
- Resource links are embedded in each level file
- See [resources.md](resources.md) for the full curated reference list

---

## Contributing

Found a missing topic or a better resource? PRs are welcome.
Keep additions level-appropriate and include a source link where possible.
