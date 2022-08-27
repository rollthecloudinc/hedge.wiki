```mermaid
flowchart LR
subgraph Client;
json[JSON]
end;
subgraph Server;
json-->lambda
end;
subgraph Github;
lambda-->repository[Repository]
end;
```