# Authentication & Authorization Skill

## Description
Implementing secure mechanisms for verifying user identity (AuthN) and controlling access to resources (AuthZ).

## Principles
1. **Never Roll Your Own Crypto**: Always use trusted, audited libraries and protocols (OAuth2, OIDC).
2. **Explicit Deny**: Access should be denied by default and granted explicitly.
3. **Defense in Depth**: Use multiple layers of verification (e.g., JWT for session, DB check for roles).
4. **Visibility**: Log significant security events (logins, failures, permission changes).

## Authentication (AuthN) Guidelines
- **Passwords**: Use strong hashing algorithms (bcrypt, Argon2). Never store in plain text.
- **Sessions vs JWTs**: Choose tokens (JWT) for stateless APIs or sessions for stateful web apps.
- **MFA/2FA**: Implement multi-factor authentication for sensitive accounts.
- **OAuth2/OIDC**: Integrate with third-party providers (Google, GitHub, etc.) where appropriate.

## Authorization (AuthZ) Guidelines
- **RBAC (Role-Based Access Control)**: Assigning permissions to roles, and roles to users.
- **ABAC (Attribute-Based Access Control)**: Using attributes (department, region, time) to determine access.
- **Policy enforcement**: Centralize authorization logic to prevent "leaky" access.

## Best Practices
- **Short-Lived Tokens**: Use short expiration times for access tokens and refresh tokens for longevity.
- **Secure Handling**: Use `HttpOnly`, `Secure`, and `SameSite` flags for cookies.
- **Audit Trails**: Maintain a history of permission changes and access logs.
- **Token Invalidation**: Have a mechanism to revoke tokens (e.g., blacklist or versioned tokens).
