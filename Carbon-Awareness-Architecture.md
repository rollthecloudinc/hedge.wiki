This document will describe the architectural strategy for introducing carbon awareness into Vertigo.

```mermaid
flowchart LR
subgraph Client;
browser
end;
subgraph edge;
browser-->carbon_optimized_rewrite
end;
subgraph us-east-2;
carbon_optimized_rewrite-->api
end;
```