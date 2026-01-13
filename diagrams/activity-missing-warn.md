```mermaid
sequenceDiagram
    participant Activity missing checker
    participant Database@{ "type": "database" }
    loop Every day
        Activity missing checker->>Database: getActivitys()
        Database->>Activity missing checker: Return Activitys list
        Activity missing checker->>Activity missing checker: isMissingActivityCreated()
        Note over Activity missing checker:Only if isMissingActivityCreated() is true
        Activity missing checker->>Window UI: sendEvent(ActivityMissing)
    end
```