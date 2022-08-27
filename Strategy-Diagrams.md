```mermaid
flowchart LR
subgraph Druid;
json[JSON]
end;
subgraph Vertigo;
json-->lambda
end;
subgraph Github;
lambda-->repository[Repository]
end;
```