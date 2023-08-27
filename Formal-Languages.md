# Introduction

```mermaid
flowchart TB
  subgraph eid[Recursively Enumerable]
    subgraph sid[Context Sensitive]
      subgraph fid[Context Free]
        subgraph rid[Regular]
        end
      end
    end
  end

style eid fill:#8f8,stroke:#000
style sid fill:#afa,stroke:#000
style fid fill:#cfc,stroke:#000
style rid fill:#fff,stroke:#000
```