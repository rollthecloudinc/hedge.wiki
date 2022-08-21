```mermaid
flowchart TB
staticwebapps-->druidA
staticwebapps-->druidB
staticwebapps-->druidC
druidA-->apigateway
druidB-->apigateway
druidC-->apigateway
druidA-->identitypool
druidB-->identitypool
druidC-->identitypool
druidA-->nodeA
druidA-->nodeB
druidA-->nodeC
druidB-->nodeA
druidB-->nodeB
druidB-->nodeC
druidC-->nodeA
druidC-->nodeB
druidC-->nodeC
apigateway-->lambda
userpool-->lambda
identitypool-->userpool
tables-->lambda
nodeA-->lambda
nodeB-->lambda
nodeC-->lambda
lambda-->repoA
lambda-->repoB
lambda-->repoC
lambda-->repoD
lambda-->repoE
lambda-->repoF
subgraph Browser
druidA
druidB
druidC
end
subgraph Azure
staticwebapps
end
subgraph Verti-go
subgraph AWS
userpool
apigateway
lambda
subgraph Keyspaces
tables
end
subgraph Cognito
userpool
identitypool
end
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

# Resources

## Druid Site

### Assets

* HTML File
* JavaScript File
* CSS File

## Cognito User Pool

### Assets

* user

## Opensearch Node

### Assets

* index
* document
* field

## Github Repo

### Assets

* json file
* image file
* video file
* audio file

## Cassandra Table

### Assets

* Table
* Row

# Governance

1. Can site access requested resource. 
2. Can user access requested resource
3. Can user execute operation on resource
4. Can user execute operation on resource asset
5. Does operation have specific restrictions / limitations for the user

```mermaid
erDiagram
Resource {
  user string
  type string
  resource string
  id string
  op string
}
```