This document will describe the architectural strategy for introducing carbon awareness into Vertigo.

```mermaid
flowchart LR
subgraph client;
browser
end;
subgraph edge location;
browser-->carbon_optimized_rewrite
end;
subgraph us-east-2;
carbon_optimized_rewrite-->api
end;
```