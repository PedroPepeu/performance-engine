## Login

```mermaid
sequenceDiagram
    actor User
    User->>Window UI: Enter credentials
    Window UI->>Login: Submit form
    Login->>Auth Service: LoginRequest()
    participant Database@{ "type": "database" }
    Auth Service->>Database: validateUserCredentials()
    Database->>Auth Service: Return Validation Result
    Auth Service-->>Login: Send JWT Token

    User->>Window UI: Request Protected Resource
    Window UI->>Web App: Request Resource<br/>(JWT in Header)
    Web App->>Auth Service: Validate JWT
    Auth Service->>Web App: Return Validation Result
    Web App-->>Login: Return Protected Resource
```

## Register

```mermaid
sequenceDiagram
    actor User
    User->>Window UI: Enter credentials
    Window UI->>Register: Submit form
    Register->>Auth Service: RegisterRequest()
    participant Database@{ "type": "database" }
    Auth Service->>Database: validateUserRegisterCredentials()
    Database->>Auth Service: Return Validation Result
    Auth Service-->>Register: Send JWT Token

    User->>Window UI: Request Protected Resource
    Window UI->>Web App: Request Resource<br/>(JWT in Header)
    Web App->>Auth Service: Validate JWT
    Auth Service->>Web App: Return Validation Result
    Web App-->>Register: Return Protected Resource
```
