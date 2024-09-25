Data Pipe Line
```mermaid
sequenceDiagram
    participant F as Frontend
    participant A as API<br>GraphQLServer on<br>ServiceWorker
    participant B as Bus-MessageTransitionBus
    participant D as SqliteServer on<br> WebWorker
    F->>+A: call SelectQuery
    A->>+B: Make Transition
    B-->>B: Generate TransitionId & Store PromiseResolver
    B->>+D: Send Query with TransitionId - used Message
    D->>-B: Send Result with TransitionId - used Message
    B-->>B: Find PromiseResolver with TransitionId
    B->>-A: Send Result
    A->>-F: Send Response
```

DB Relation
```mermaid
erDiagram
    schedule {
        number id PK
        number year
        number month
        number date
        number start
        number beforeTime
        number breakTime
        number workoutTimes
        enum type
    }
    schedule ||--o{ schedule_exercise : scheduleId
    schedule_exercise {
        number scheduleId
        number exerciseId
    }
    schedule_exercise ||--o{ exercise : exerciseId
    exercisePreset {
        number id PK
        string name
        number deps
        number createdAt
    }
    exercisePreset ||--o{ exercisePreset_exercise : exercisePresetId
    exercisePreset_exercise {
        number exercisePresetId FK
        number exerciseId FK
    }
    exercisePreset_exercise ||--o{ exercise : exerciseId
    exercise {
        number id PK
        number exercise
        number deps
    }
    exercise ||--o{ sets : exerciseId
    sets {
        number id PK
        number exerciseId FK
        number repeat
        boolean isDone 
        enum weightUnit "kg or lb"
        number weight
        number duration
    }
```

