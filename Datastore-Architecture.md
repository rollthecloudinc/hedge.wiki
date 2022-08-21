```mermaid
flowchart TB
druidA-->apigateway
druidB-->apigateway
druidC-->apigateway
apigateway-->lambda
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
end
subgraph Github
subgraph Outside Org 2
repoF
repoE
end
subgraph Outside Org 1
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