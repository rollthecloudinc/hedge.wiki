```mermaid
flowchart TB
druidA-->apigateway
druidB-->apigateway
druidC-->apigateway
apigateway-->lambda
opensearch-->lambda
lambda-->repoA
lambda-->repoB
lambda-->repoC
lambda-->repoD
lambda-->repoE
lambda-->repoF
subgraph Verti-go
subgraph AWS
apigateway
lambda
opensearch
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