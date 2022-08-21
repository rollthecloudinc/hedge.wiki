```mermaid
flowchart TB
druidA-->vertigo
druidB-->vertigo
druidC-->vertigo
vertigo-->repoA1
vertigo-->repoA2
vertigo-->repoA3
vertigo-->repoB1
vertigo-->repoC1
vertigo-->repoC2
subgraph AWS
vertigo
end
subgraph Github
subgraph Cluster C
repoC1
repoC2
end
subgraph Cluster B
repoB1
end
subgraph Cluster A
repoA1
repoA2
repoA3
end
end
```