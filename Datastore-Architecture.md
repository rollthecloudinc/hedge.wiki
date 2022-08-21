```mermaid
flowchart TB
druidA-->vertigo
druidB-->vertigo
druidC-->vertigo
vertigo-->storeA1
vertigo-->storeA2
vertigo-->storeA3
vertigo-->storeB1
vertigo-->storeC1
vertigo-->storeC2
subgraph Site C
storeC1
storeC2
end
subgraph Site B
storeB1
end
subgraph Site A
storeA1
storeA2
storeA3
end
```