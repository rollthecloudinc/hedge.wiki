The client sends JSON file to the server 

## Object Store Model

1. Client sends JSON file to the server
2. Server commits JSON file to Github repository

```mermaid
flowchart LR
subgraph Client;
json[JSON]
end;
subgraph Server;
json-->lambda[Lambda]
end;
subgraph Github;
lambda-->repository[Repository]
end;
```