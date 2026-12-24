# OIDC Authorization Server (Node.js)

A custom OpenID Connect (OIDC) & OAuth 2.0 backend implementation built with Node.js, featuring discovery endpoints, JWKS publishing, token verification, Docker containerization, and automated GitHub Actions workflows.

## Architecture
```mermaid
sequenceDiagram
    participant Client as OAuth Client
    participant Server as OIDC Server (Node.js)
    participant Keys as JWKS / Discovery

    Client->>Server: Authorization Request
    Server-->>Client: Authorization Code
    Client->>Server: Token Request (code)
    Server-->>Client: ID Token (JWT) + Access Token
    Client->>Keys: Fetch /.well-known & JWKS (public.pem)
    Keys-->>Client: Public Key for Verification
```

## ✨ Features
- **OIDC Discovery & JWKS**: Dedicated routes (`routes/discoveryRoutes.js`, `routes/jwksRoutes.js`) for OpenID configuration and public key distribution (`keys/public.pem`).
- **OAuth Client & Auth Flows**: Client management, authorization codes, and user models (`models/OAuthClient.js`, `models/AuthorizationCode.js`, `models/User.js`).
- **Auth Middleware**: Request authentication and authorization middleware (`middleware/authMiddleware.js`, `middleware/authorize.js`).
- **Token Verification Script**: Included test utility (`test/verifyToken.js`).
- **Docker Ready**: Includes `Dockerfile` and `.dockerignore` for containerized deployment.
- **CI/CD Automation**:
  - `.github/workflows/publish-ghcr.yml` — Automatically builds and publishes Docker images to GitHub Container Registry (GHCR).
  - `.github/workflows/pr-ai-review.yml` — Automated AI-assisted pull request code review workflow (`.github/scripts/ai_review.cjs`).

## 📁 Project Structure
- `config/` — Database and cryptographic key configuration (`db.js`, `key.js`)
- `keys/` — Public key (`public.pem`) for JWT verification
- `middleware/` — Authentication and authorization middleware
- `models/` — `User`, `OAuthClient`, and `AuthorizationCode` models
- `routes/` — Auth, client, discovery, and JWKS routes
- `test/` — Token verification utility (`verifyToken.js`)
- `.github/` — CI/CD workflows and AI PR review script

## 🚀 Getting Started
```bash
npm install
# Configure your environment variables (.env) for database and keys
node test/verifyToken.js
```

## 🐳 Docker
```bash
docker build -t oidc-poc .
docker run -p 3000:3000 oidc-poc
```
