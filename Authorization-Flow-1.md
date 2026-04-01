# OAuth 2.0 Authorization Flow

Summary  
A compact diagram and steps for the OAuth 2.0 Authorization Code flow shown in the screenshot: the browser attempts an authenticated request, the client redirects the user to the Authorization Server for consent, the server issues an authorization code, the client exchanges the code for a token and calls the Resource Server.

## Components
- Resource Owner
- Browser
- Authorization Client
- Authorization Server
- Resource Server

## Flow diagram
```mermaid
flowchart LR
  RO["Resource Owner\n(User)"]
  B["Browser"]
  C["Auth Client"]
  AS["Auth Server"]
  RS["Resource Server\n(API Server)"]

  RO --> B
  B -->|1. Authenticated, unauthorized request| C
  C -->|2. Redirect user to Authorization Server| B
  B -->|Authorization request| AS
  AS -->|Authorization code| B
  B -->|Redirect back with code| C
  C -->|Token exchange| AS
  C -->|Call API with Authorization: Bearer &lt;access_token&gt;| RS
  RS -->|Protected resource / API response| C
