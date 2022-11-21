Architecture of clean data store.

```mermaid
flowchart BT
proxy-->sanfran[San Francisco]
proxy-->montreal[Montreal]
proxy-->london[London]
proxy-->dublin[Dublin]
proxy-->ashburn[Ashburn VA]
proxy-->frankfurt[Frankfurt]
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
frankfurt
end
subgraph Azure
eastus
end
```