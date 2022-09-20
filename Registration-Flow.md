Registration flow

```mermaid
sequenceDiagram
  Vertigo->>Github: Exchange access
  Github-->>Vertigo: Access Token
  Vertigo->>Github: Get user
  Github-->>Vertigo: User Info
  Vertigo->>Github: List Emails
  Github-->>Vertigo: Email Addresses
  Vertigo->>Cognito: Signup User
  Cognito-->>Vertigo: User Info
```