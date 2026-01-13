```mermaid
sequenceDiagram
    loop Every day
        Hype report checker->>Hype report generator: isHypeReportDay()
    end
    participant Database@{ "type": "database" }
    Hype report generator->>Database: getUserReportData()
    Database->>Hype report generator: Return User Report Data
    Hype report generator-->>Window UI: produceReport()
```