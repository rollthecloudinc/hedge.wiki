The client sends JSON file to the server 

## Object Store Model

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