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

Redirect edge requests to data centers favoring renewable energy.

```mermaid
flowchart LR
subgraph client;
browser
end;
subgraph edge location;
browser-->renewable_redirect
renewable_redirect-->objectstore
end;
subgraph us-east-2;
renewable_redirect-->api
end;
```