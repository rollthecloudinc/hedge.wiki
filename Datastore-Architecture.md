```mermaid
flowchart TB
druidA-->apigateway
druidB-->apigateway
druidC-->apigateway
apigateway-->repoA1
apigateway-->repoA2
apigateway-->repoA3
apigateway-->repoB1
apigateway-->repoC1
apigateway-->repoC2
subgraph Verti-go
subgraph AWS
apigateway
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
end
```