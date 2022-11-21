Architecture of clean data store.

```mermaid
flowchart BT
proxy-->sanfran[San Francisco]
proxy-->montreal[Montreal]
proxy-->london[London]
proxy-->dublin[Dublin]
proxy-->ashburn[Ashburn VA]
proxy-->eastus
subgraph EDGE
proxy
end
subgraph AWS
sanfran
montreal
london
dublin
ashburn
end
subgraph Azure
eastus
end
```