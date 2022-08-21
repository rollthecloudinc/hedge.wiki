```mermaid
flowchart TB
druidA-->apigateway
druidB-->apigateway
druidC-->apigateway
apigateway-->lambda
nodeA-->lambda
nodeB-->lambda
nodeC-->lambda
lambda-->repoA
lambda-->repoB
lambda-->repoC
lambda-->repoD
lambda-->repoE
lambda-->repoF
subgraph Azure
druidA
druidB
druidC
end
subgraph Verti-go
subgraph AWS
apigateway
lambda
subgraph Opensearch
nodeA
nodeB
nodeC
end
end
subgraph Github
subgraph User
repoF
repoE
end
subgraph Org
repoD
end
subgraph RollTheCloud Org
repoC
repoB
repoA
end
end
end
```