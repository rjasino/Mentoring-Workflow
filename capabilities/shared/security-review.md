# Security Review Skill

## Description
Analyze code and architecture to identify, assess, and mitigate security risks and vulnerabilities.

## Principles
1. **Defense in Depth**: Layer security controls so if one fails, others protect the system.
2. **Least Privilege**: Grant only the minimum permissions necessary for a task.
3. **Assume Breach**: Design systems assuming that some components might be compromised.
4. **Validation Everywhere**: Never trust external input; validate and sanitize all data.

## Key Areas of Focus
- **Authentication**: Implementing secure password hashing, MFA, and session management.
- **Authorization**: Ensuring users can only access resources they are permitted to see (RBAC/ABAC).
- **Data Protection**: Encryption at rest and in transit (TLS/SSL).
- **Injection Prevention**: Protecting against SQLi, XSS, CSRF, and Command Injection.
- **Dependency Management**: Scanning for known vulnerabilities in third-party libraries.
- **Logging & Monitoring**: Ensuring security-relevant events are logged for auditing.

## Best Practices
- **Use Security Headers**: Implement CSP, HSTS, and X-Content-Type-Options.
- **Secrets Management**: Never commit API keys, passwords, or certificates to version control. Use environment variables or secret vaults.
- **OWASP Top 10**: Regularly review against the latest OWASP Top 10 vulnerabilities.
- **Automated Scanning**: Integrate SAST and DAST tools into the CI/CD pipeline.
- **Sanitize Input, Encode Output**: Standard practice for preventing most injection attacks.
