This document will describe the architectural strategy for introducing carbon awareness into Vertigo.

```mermaid
flowchart LR
subgraph Client;
browser
end;
subgraph Edge;
browser-->carbon_optimized_rewrite
end;
subgraph Data Center;
carbon_optimized_rewrite-->datacenter
end;
```