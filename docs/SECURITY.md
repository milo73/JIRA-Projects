# Security Best Practices

## 🔒 Overview

This document outlines security best practices for managing and maintaining SoapUI test projects. Security is paramount when dealing with test automation, as projects often contain or reference sensitive information.

## ⚠️ Critical Security Rules

### Rule #1: Never Commit Credentials

**ABSOLUTELY PROHIBITED IN VERSION CONTROL:**

- ❌ Passwords (plain text or encoded)
- ❌ API keys
- ❌ System tokens
- ❌ User tokens
- ❌ Authentication tokens
- ❌ Private keys
- ❌ Certificates
- ❌ Connection strings with credentials
- ❌ Personal email addresses with passwords
- ❌ Service account credentials

### Rule #2: Always Use Parameterization

All sensitive data must be parameterized and stored outside version control.

### Rule #3: Review Before Commit

Always perform a security review before committing changes.

## 🚨 Identified Security Issues

### Current Repository Concerns

The following files currently contain hardcoded credentials and should be addressed:

1. **`rest-projects/sso/REST-SSO-Login.xml`**
   - Contains hardcoded usernames
   - Contains hardcoded passwords
   - Contains system tokens
   - **Action Required**: Parameterize all credentials

**Example of problematic content:**
```json
{
    "systemToken":"24b30fc4-bc6b-49a8-906a-ec1e8ca9e8fc",
    "userName":"m.diest@dtg.nl",
    "password":"Welkom@01"
}
```

### Remediation Required

These credentials must be:
1. Removed from the XML files
2. Stored in secure credential vaults
3. Referenced via property expansion
4. Never committed to version control

## 🛡️ Secure Credential Management

### Method 1: Project Properties

Use SoapUI project-level properties to store credentials.

**Setup:**
1. Open project in SoapUI
2. Right-click project → **Custom Properties**
3. Add properties:
   - `username`
   - `password`
   - `systemToken`
   - `baseUrl`

**Usage in Requests:**
```json
{
    "systemToken": "${#Project#systemToken}",
    "userName": "${#Project#username}",
    "password": "${#Project#password}"
}
```

**Important**: Do NOT save these properties in the project XML. Add them manually when loading the project.

### Method 2: Environment Variables

Use operating system environment variables.

**Setup (Linux/Mac):**
```bash
export SOAPUI_USERNAME="user@example.com"
export SOAPUI_PASSWORD="SecurePassword123"
export SOAPUI_SYSTEM_TOKEN="token-value"
```

**Setup (Windows):**
```cmd
set SOAPUI_USERNAME=user@example.com
set SOAPUI_PASSWORD=SecurePassword123
set SOAPUI_SYSTEM_TOKEN=token-value
```

**Usage in SoapUI:**
```json
{
    "systemToken": "${#Env#SOAPUI_SYSTEM_TOKEN}",
    "userName": "${#Env#SOAPUI_USERNAME}",
    "password": "${#Env#SOAPUI_PASSWORD}"
}
```

### Method 3: External Property Files

Store credentials in external files that are NOT committed to version control.

**Create**: `credentials-local.properties`
```properties
# Local credentials - DO NOT COMMIT
username=user@example.com
password=SecurePassword123
systemToken=token-value
baseUrl=https://api.example.com
```

**Add to .gitignore:**
```
*-local.properties
credentials*.properties
secrets*.properties
```

**Load in SoapUI:**
```groovy
// In Setup Script
def propsFile = new File("credentials-local.properties")
def props = new Properties()
propsFile.withInputStream { props.load(it) }

props.each { key, value ->
    testRunner.testCase.setPropertyValue(key.toString(), value.toString())
}
```

**Usage:**
```json
{
    "userName": "${#TestCase#username}",
    "password": "${#TestCase#password}"
}
```

### Method 4: SoapUI Pro Encrypted Vaults (Recommended)

If using SoapUI Pro, leverage encrypted property vaults.

**Setup:**
1. Go to **File → Preferences → Global Properties**
2. Click **Enable Property Vaults**
3. Create a new encrypted vault
4. Add sensitive properties
5. Protect with master password

**Usage:**
```json
{
    "userName": "${#vault#username}",
    "password": "${#vault#password}"
}
```

### Method 5: CI/CD Secret Management

For automated testing, use your CI/CD platform's secret management.

**Jenkins Example:**
```groovy
withCredentials([
    string(credentialsId: 'api-username', variable: 'API_USER'),
    string(credentialsId: 'api-password', variable: 'API_PASS')
]) {
    sh """
        export SOAPUI_USERNAME='${API_USER}'
        export SOAPUI_PASSWORD='${API_PASS}'
        /opt/soapui/bin/testrunner.sh project.xml
    """
}
```

**GitLab CI Example:**
```yaml
test:
  script:
    - export SOAPUI_USERNAME=$API_USERNAME
    - export SOAPUI_PASSWORD=$API_PASSWORD
    - testrunner.sh project.xml
  variables:
    API_USERNAME: $VAULT_USERNAME
    API_PASSWORD: $VAULT_PASSWORD
```

## 🔍 Credential Detection

### Pre-Commit Checks

Run these checks before committing:

```bash
# Search for potential passwords
grep -r "password" --include="*.xml" .

# Search for tokens
grep -r "token" --include="*.xml" . | grep -v "Property"

# Search for email patterns
grep -r "@dtg.nl" --include="*.xml" .

# Search for common credential patterns
grep -r "userName.*:" --include="*.xml" .
grep -r "systemToken.*:" --include="*.xml" .

# Check for specific sensitive patterns
grep -Er "(password|token|apikey|secret)" --include="*.xml" . | \
    grep -v "Property" | \
    grep -v "TestCase"
```

### Automated Git Hook

Create `.git/hooks/pre-commit`:

```bash
#!/bin/bash

# Pre-commit hook to detect credentials
echo "Checking for credentials..."

# Patterns to detect
PATTERNS=(
    "password.*:.*\"[^$]"
    "token.*:.*\"[^$]"
    "apikey.*:.*\"[^$]"
    "secret.*:.*\"[^$]"
)

FOUND=0

for pattern in "${PATTERNS[@]}"; do
    if git diff --cached --name-only | xargs grep -E "$pattern" 2>/dev/null; then
        echo "ERROR: Found potential credential: $pattern"
        FOUND=1
    fi
done

if [ $FOUND -eq 1 ]; then
    echo "COMMIT REJECTED: Remove credentials before committing"
    exit 1
fi

echo "No credentials detected. Proceeding with commit."
exit 0
```

Make it executable:
```bash
chmod +x .git/hooks/pre-commit
```

## 🌐 Endpoint Security

### Use Appropriate Endpoints by Environment

Never use production endpoints in development/test projects unless explicitly testing production monitoring.

**Good Practice:**
```xml
<!-- TEST environment -->
<con:endpoint>https://api.test.example.com</con:endpoint>

<!-- Use properties -->
<con:endpoint>${#Project#baseUrl}</con:endpoint>
```

**Bad Practice:**
```xml
<!-- Hardcoded production endpoint in test project -->
<con:endpoint>https://api.production.example.com</con:endpoint>
```

### HTTPS Only

Always use HTTPS for sensitive operations:

- ✅ `https://api.example.com`
- ❌ `http://api.example.com`

**Exception**: Internal development servers without certificates (document clearly).

## 🔐 Authentication Best Practices

### Token Management

**Do:**
- Use short-lived tokens
- Implement token refresh logic
- Store tokens securely
- Invalidate tokens after use (where applicable)

**Don't:**
- Hardcode tokens in test cases
- Share tokens across environments
- Use personal tokens in shared projects
- Commit tokens to version control

### OAuth 2.0

When using OAuth 2.0:

1. **Use Authorization Code Flow** for user-based testing
2. **Use Client Credentials Flow** for service-to-service
3. **Store client secrets securely**
4. **Never commit refresh tokens**

**Example (parameterized):**
```json
{
    "grant_type": "client_credentials",
    "client_id": "${#Project#clientId}",
    "client_secret": "${#Project#clientSecret}",
    "scope": "api.read api.write"
}
```

## 📝 Logging and Reporting Security

### Mask Sensitive Data in Logs

**Setup Script Example:**
```groovy
// Mask password in logs
def password = context.expand('${#Project#password}')
def maskedPassword = "*".repeat(password.length())
log.info("Using password: ${maskedPassword}")

// Make request
// ...
```

### Sanitize Test Reports

Before sharing test reports:

1. **Remove request/response details** containing credentials
2. **Redact sensitive headers** (Authorization, API-Key, etc.)
3. **Mask tokens and passwords**
4. **Remove personal identifiable information (PII)**

### Configure SoapUI Reporting

Disable sensitive output in reports:

1. Go to **Preferences → Test Reports**
2. Uncheck **Include Request/Response**
3. Check **Mask Sensitive Data**
4. Configure **Sanitization Rules**

## 🔧 Test Data Security

### Synthetic Test Data

Use synthetic data for testing:

**Good:**
- `user.test@example.com`
- `testuser123`
- `00000000-0000-0000-0000-000000000000` (UUID)

**Bad:**
- Real user emails
- Actual customer data
- Production identifiers

### Data Masking

When using production-like data:

```groovy
// Mask email addresses
def email = "john.doe@example.com"
def maskedEmail = email.replaceAll(/(?<=.{2}).(?=.*@)/, "*")
// Result: jo******@example.com

// Mask tokens
def token = "abc123def456ghi789"
def maskedToken = token.take(4) + "*".repeat(token.length() - 8) + token.takeLast(4)
// Result: abc1**********h789
```

## 🚨 Incident Response

### If Credentials Are Committed

**Immediate Actions:**

1. **Rotate Credentials Immediately**
   - Change all exposed passwords
   - Regenerate all exposed tokens
   - Revoke all exposed API keys

2. **Remove from Git History**
   ```bash
   # WARNING: This rewrites history
   git filter-branch --force --index-filter \
     "git rm --cached --ignore-unmatch path/to/file" \
     --prune-empty --tag-name-filter cat -- --all

   # Force push (coordinate with team)
   git push --force --all
   ```

3. **Notify Security Team**
   - Report the incident
   - Document what was exposed
   - Follow incident response procedures

4. **Review Access Logs**
   - Check for unauthorized access
   - Monitor for suspicious activity
   - Document timeline

### Prevention

- Enable branch protection rules
- Require code reviews
- Use automated secret scanning
- Implement pre-commit hooks
- Conduct security training

## 🔍 Security Scanning Tools

### Git Secret Scanning

Use tools to detect committed secrets:

**git-secrets:**
```bash
# Install
brew install git-secrets  # macOS
apt-get install git-secrets  # Linux

# Setup
git secrets --install
git secrets --register-aws

# Scan
git secrets --scan
```

**TruffleHog:**
```bash
# Install
pip install truffleHog

# Scan
trufflehog --regex --entropy=True .
```

**Gitleaks:**
```bash
# Install
brew install gitleaks

# Scan
gitleaks detect --source . --verbose
```

### SoapUI Security Testing

Use SoapUI Pro security testing features:

1. **SQL Injection Testing**
2. **XSS Testing**
3. **XML Bomb Testing**
4. **Malformed XML Testing**
5. **Boundary Value Testing**

## 📚 Security Checklist

### Before Committing

- [ ] No hardcoded credentials
- [ ] All passwords parameterized
- [ ] All tokens parameterized
- [ ] No production data
- [ ] No personal information
- [ ] Endpoints appropriate for environment
- [ ] Ran credential detection scripts
- [ ] Reviewed diff for sensitive data
- [ ] Logs don't expose secrets
- [ ] Documentation doesn't contain credentials

### Project Configuration

- [ ] Credentials stored in properties (not in XML)
- [ ] Properties loaded from external sources
- [ ] .gitignore includes credential files
- [ ] Environment variables configured
- [ ] CI/CD secrets configured
- [ ] Token refresh implemented
- [ ] HTTPS used for sensitive endpoints
- [ ] Authentication properly implemented

### Team Practices

- [ ] Security training completed
- [ ] Incident response plan in place
- [ ] Pre-commit hooks installed
- [ ] Code review includes security check
- [ ] Regular security audits scheduled
- [ ] Credential rotation policy defined
- [ ] Access controls implemented
- [ ] Security documentation maintained

## 📞 Reporting Security Issues

If you discover a security vulnerability:

1. **Do NOT create a public issue**
2. **Contact security team directly**
3. **Email**: security@dtg.nl (if applicable)
4. **Include**:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested remediation

## 📚 Additional Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [SoapUI Security Testing](https://www.soapui.org/docs/security-testing/)
- [Git Secret Management](https://docs.github.com/en/code-security/secret-scanning)

## 🔄 Regular Security Reviews

### Monthly
- Review access permissions
- Check for expired credentials
- Audit test configurations

### Quarterly
- Security training refresher
- Credential rotation
- Tool updates

### Annually
- Comprehensive security audit
- Policy review and update
- Penetration testing (if applicable)

---

**Last Updated**: 2025-12-01
**Document Version**: 1.0
**Security Contact**: QA Security Team
**Review Cycle**: Quarterly

**Remember**: Security is everyone's responsibility. When in doubt, ask!
