## Storage Model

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

## Access Model

Devices can request the current version of files through a Github pages website.

```mermaid
flowchart LR
subgraph Client;
device[Device]
end;
subgraph Github;
device<-->pages[Pages Site]
end;
```
