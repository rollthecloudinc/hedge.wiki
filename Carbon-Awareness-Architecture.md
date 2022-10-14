This document will describe the architectural strategy for introducing carbon awareness into Vertigo.

renewtheweb.com
* companion site discussing approach?

Keywords:
* clean forward
* carbon shift
* pure
* responsible forward
* ethical_forward
* renewable_rewrite
* renewable_route
* renewable_forward

Carbon Intensity Balancing using Lambda@Edge

```mermaid
flowchart LR
subgraph client;
browser
end;
subgraph edge location;
browser-->carbon_optimized_rewrite
carbon_optimized_rewrite-->objectstore
end;
subgraph us-east-2;
carbon_optimized_rewrite-->api
end;
```