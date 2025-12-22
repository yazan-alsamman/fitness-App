# Security Policy

## Supported Versions

We release patches for security vulnerabilities. Which versions are eligible for receiving such patches depends on the CVSS v3.0 Rating:

| Version | Supported          |
| ------- | ------------------ |
| 1.9.x   | :white_check_mark: |
| < 1.9   | :x:                |

## Reporting a Vulnerability

We take the security of wger Flutter app seriously. If you believe you have found a security vulnerability, please report it to us as described below.

### Please do NOT:

- Open a public GitHub issue
- Discuss the vulnerability in public forums or chat rooms
- Share the vulnerability with others until it has been resolved

### Please DO:

1. **Email us directly** at security@yourdomain.com (replace with actual security email)
   - Include a detailed description of the vulnerability
   - Include steps to reproduce the issue
   - Include potential impact assessment
   - Include any suggested fixes (if available)

2. **Use GitHub Security Advisories** (if you have access)
   - Go to the Security tab in the repository
   - Click "Report a vulnerability"
   - Fill out the security advisory form

### What to Include

When reporting a vulnerability, please include:

- **Type of vulnerability** (e.g., XSS, SQL injection, authentication bypass)
- **Location** (file path, function name, or URL)
- **Steps to reproduce** (detailed steps to trigger the vulnerability)
- **Potential impact** (what could an attacker do?)
- **Suggested fix** (if you have one)
- **Proof of concept** (if applicable, but be careful not to include exploit code)

### Response Timeline

- **Initial Response**: Within 48 hours
- **Status Update**: Within 7 days
- **Fix Timeline**: Depends on severity
  - Critical: As soon as possible (typically within 7 days)
  - High: Within 30 days
  - Medium: Within 90 days
  - Low: Best effort

### Disclosure Policy

- We will acknowledge receipt of your vulnerability report within 48 hours
- We will provide regular updates on the status of the vulnerability
- We will notify you when the vulnerability is fixed
- We will credit you in the security advisory (if you wish)
- We will not take legal action against security researchers who:
  - Act in good faith
  - Do not access or modify data that does not belong to them
  - Do not disrupt our services
  - Do not violate any laws

## Security Best Practices

### For Users

- Keep the app updated to the latest version
- Use strong, unique passwords
- Enable two-factor authentication if available
- Be cautious when granting app permissions
- Only download the app from official sources

### For Developers

- Follow secure coding practices
- Keep dependencies up to date
- Use HTTPS for all network communications
- Implement proper authentication and authorization
- Validate and sanitize all user inputs
- Use parameterized queries to prevent SQL injection
- Implement proper error handling (don't expose sensitive information)
- Use secure storage for sensitive data
- Follow the principle of least privilege

## Known Security Considerations

### Data Storage

- Sensitive data is stored using secure storage mechanisms
- API keys and tokens are stored securely
- User credentials are never stored in plain text

### Network Security

- All API communications use HTTPS/TLS
- Certificate pinning is implemented where applicable
- Network requests are validated and sanitized

### Authentication

- Passwords are hashed using secure algorithms
- Session tokens are securely managed
- Authentication tokens expire appropriately

## Security Updates

Security updates will be released as patches to supported versions. We recommend:

- Enabling automatic updates when available
- Regularly checking for updates manually
- Reviewing security advisories in the repository

## Security Audit

If you're interested in conducting a security audit:

1. Contact us first to coordinate
2. We can provide a test environment if needed
3. Follow responsible disclosure practices
4. Share findings with us before public disclosure

## Contact

For security-related questions or concerns:

- **Security Email**: security@yourdomain.com (replace with actual email)
- **GitHub Security**: Use the Security tab in the repository

## Acknowledgments

We appreciate the security researchers and community members who help keep wger secure. Thank you for your responsible disclosure!

## Additional Resources

- [OWASP Mobile Security](https://owasp.org/www-project-mobile-security/)
- [Flutter Security Best Practices](https://flutter.dev/docs/development/data-and-backend/security)
- [Dart Security](https://dart.dev/guides/libraries/security)

