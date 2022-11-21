Architecture of clean data store.

```mermaid
flowchart BT
client-->us-east-1
client-->eastus
subgraph AWS
us-east-1
end
subgraph Azure
eastus
end
```