Registration flow

```mermaid
sequenceDiagram
  Vertigo->>Github: Exchange access
  Github-->>Vertigo: Access Token
  Vertigo->>Github: Get user
  Github-->>Vertigo: User Info
```