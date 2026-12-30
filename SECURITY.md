# Security Policy

## Supported Versions

Security fixes generally target the latest code on the default branch. Older releases or separately deployed instances may not receive fixes unless a maintainer applies the patch to a maintained deployment.

## Reporting a Vulnerability

Do not disclose vulnerabilities in a public issue or pull request.

Please report suspected vulnerabilities through the maintainer profile or repository issue tracker:

- https://github.com/Point-3lank/SchoolarlyQ/issues
- https://github.com/Point-3lank

Include:

- A description of the vulnerability and affected component
- Steps to reproduce or a proof of concept
- The impact and likely attack scenario
- Any logs or screenshots that are safe to share
- Your suggested remediation, if available

Do not access or modify data you do not own, expose real credentials, or disrupt the service while testing.

## Response Expectations

The maintainer will aim to acknowledge valid reports, investigate reproducible findings, and coordinate a fix and disclosure timeline. Response and resolution times can vary based on severity and maintainer availability.

For confirmed vulnerabilities, the maintainer may request a security advisory, private pull request, or embargo until remediation is ready.

## Deployment Security

Operators should:

- Keep dependencies and the Next.js runtime updated
- Use separate credentials for each provider
- Store secrets in environment variables or a secret manager
- Restrict database and object-storage access
- Rotate credentials after suspected exposure
- Enable provider logging and backup controls
- Secure administrative accounts with strong credentials
- Enforce HTTPS and appropriate content-security headers
- Review uploaded files and AI API usage limits
- Avoid logging passwords, tokens, or sensitive user records

## Scope

This policy covers the repository source and vulnerabilities in deployments the Point-3lank school initiative operates or is authorized to assess. Original-project maintainers and third-party deployment operators remain responsible for repositories or infrastructure outside the school initiative's control.
