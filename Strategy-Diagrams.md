Verti-go transforms github into a NoSQL database.

## Storage Model A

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

## Access Model A-A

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

## Access Model A-B

Devices can circumvent cache and/or request any version of a file inside Github repository.

```mermaid
flowchart LR
subgraph Client;
device
end;
subgraph Server;
device<-->lambda[Lambda]
end;
subgraph Github;
lambda<-->repository[Repository]
end;
```
