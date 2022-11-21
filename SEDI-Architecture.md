Architecture of clean data store.

```mermaid
flowchart BT
proxy-->northcali[North California]
proxy-->eastus
subgraph EDGE
proxy
end
subgraph AWS
northcali
end
subgraph Azure
eastus
end
```