Architecture of clean data store.

```mermaid
flowchart BT
proxy-->sanfran[San Francisco]
proxy-->montreal[Montreal]
proxy-->london[London]
proxy-->dublin[Dublin]
proxy-->eastus
subgraph EDGE
proxy
end
subgraph AWS
sanfran
montreal
london
dublin
end
subgraph Azure
eastus
end
```