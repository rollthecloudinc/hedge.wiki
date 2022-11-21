Architecture of clean data store.

```mermaid
flowchart BT
proxy-->sanfran[San Francisco]
proxy-->montreal[Montreal]
proxy-->eastus
subgraph EDGE
proxy
end
subgraph AWS
sanfran
montreal
end
subgraph Azure
eastus
end
```