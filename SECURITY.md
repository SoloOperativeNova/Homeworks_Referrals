# Security Policy

## Scope
This repository currently contains project-startup guidance, not a deployed website. Apply this policy to any website code added here and tailor controls to the actual data, threat model, and hosting environment.

## Baseline practices
- Never commit passwords, API keys, access tokens, private keys, production data, or sensitive personal information. Store server-side secrets in the hosting platform's secret manager or environment; ignore local `.env` files. Rotate any credential exposed in a commit—even if the commit is later amended.
- Keep dependencies maintained; review advisories and remove unused packages. Pin or lock dependencies where supported.
- Validate input at trusted server boundaries; encode output; use parameterized queries; enforce authentication and authorization server-side; apply least privilege and secure session/cookie settings.
- Use HTTPS in deployment, security headers appropriate to the application, safe error handling, and rate limiting for sensitive/high-abuse endpoints.
- Minimize collection and retention of user data. Obtain approval before adding tracking, analytics, or third-party data processors.
- Include accessibility, privacy, and security checks in review and release validation. Do not claim compliance or security certification without evidence.

## Reporting a vulnerability
Do not disclose exploitable details in a public issue. Contact the repository owner privately through the contact method configured in the GitHub repository. Include affected component, impact, and reproduction context. No response-time commitment is currently established; add one if a public project is launched.