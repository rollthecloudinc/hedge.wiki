The below diagram describes the service communication channel during installation of the Github app.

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
  Vertigo->>Cognito: Set Email verified
  Cognito-->>Vertigo: Email Verified
  Vertigo->>Cognito: Confirm User Signup
  Cognito-->>Vertigo: Signup Confirmed
  Vertigo->>Cognito: Force password reset
  Cognito-->>Vertigo: Password reset forced
  Vertigo->>SES: Send temporary password email
  SES-->>Vertigo: Temporary password email sent
```