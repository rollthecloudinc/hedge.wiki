```mermaid
flowchart TB
druidA-->apigateway
druidB-->apigateway
druidC-->apigateway
apigateway-->repoA
apigateway-->repoB
apigateway-->repoC
apigateway-->repoD
apigateway-->repoE
apigateway-->repoF
subgraph Verti-go
subgraph AWS
apigateway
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