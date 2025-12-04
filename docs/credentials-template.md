# SoapUI Credentials Configuration Template

This template helps you configure credentials for the SoapUI test projects.
**IMPORTANT**: Never commit files containing actual credentials to version control!

## Setup Instructions

1. Copy this file to create your local configuration:
   ```bash
   cp docs/credentials-template.md docs/credentials-local.properties
   ```

2. Edit `docs/credentials-local.properties` with your actual credentials

3. The `.gitignore` file is configured to exclude `*-local.*` files from version control

## Project-Level Properties

Each SoapUI project uses property expansion `${#Project#propertyName}` to reference credentials.
You need to manually configure these properties in SoapUI when loading a project.

### How to Add Properties in SoapUI

1. Open the project in SoapUI
2. Right-click on the project name (at the top of the tree)
3. Select **Custom Properties**
4. Click the **+** button to add new properties
5. Enter the property names and values from the appropriate section below

---

## SSO (Single Sign-On) Projects

**Used in:**
- `rest-projects/sso/REST-SSO-Login.xml`
- `rest-projects/sso/REST-Project-SsoTokenEndpoint-TEST-Env-soapui-project.xml`

**Required Properties:**

| Property Name | Description | Example Value |
|--------------|-------------|---------------|
| `systemToken` | System authentication token | `00000000-0000-0000-0000-000000000000` |
| `userName` | User email address | `testuser@example.com` |
| `password` | User password | `YourSecurePassword123!` |
| `userToken` | User authentication token | `11111111-1111-1111-1111-111111111111` |
| `newPassword` | New password for change operations | `NewSecurePassword456!` |

---

## SharePoint Projects

**Used in:**
- `rest-projects/sharepoint/SP2013-SharepointQuery-on-TEST-soapui-project.xml`
- `rest-projects/sharepoint/SP2013-SharepointQuery-on-PROD-soapui-project.xml`

**Required Properties:**

| Property Name | Description | Example Value |
|--------------|-------------|---------------|
| `sharepoint_username` | SharePoint service account username | `SV_ESB_Sharepoint` |
| `sharepoint_password` | SharePoint service account password | `YourSharePointPassword` |
| `sharepoint_domain` | Windows domain name | `DTGLAN` |

---

## Ternair Integration Project

**Used in:**
- `soap-projects/Ternair-soapui-project.xml`

**Required Properties:**

| Property Name | Description | Example Value |
|--------------|-------------|---------------|
| `ternair_username` | Ternair API username | `dtg.dev` |
| `ternair_password` | Ternair API password | `YourTernairPassword` |
| `ternair_domain` | Ternair domain | `ternair` |

---

## External ESB Project

**Used in:**
- `soap-projects/environments/external/External-ESB-TEST-Env-soapui-project.xml`

**Required Properties:**

| Property Name | Description | Example Value |
|--------------|-------------|---------------|
| `external_username` | External system username | `1571` |
| `external_password` | External system password | `YourExternalPassword` |
| `external_domain` | Windows domain | `dtglan` |

---

## Alternative: Environment Variables

Instead of project properties, you can use operating system environment variables.

### Setup (Linux/Mac):

```bash
# Add to ~/.bashrc or ~/.zshrc
export SOAPUI_SYSTEM_TOKEN="your-system-token"
export SOAPUI_USERNAME="testuser@example.com"
export SOAPUI_PASSWORD="YourPassword123"
export SOAPUI_USER_TOKEN="your-user-token"
export SOAPUI_NEW_PASSWORD="NewPassword456"

# SharePoint
export SOAPUI_SP_USERNAME="SV_ESB_Sharepoint"
export SOAPUI_SP_PASSWORD="SharePointPassword"
export SOAPUI_SP_DOMAIN="DTGLAN"

# Ternair
export SOAPUI_TERNAIR_USERNAME="dtg.dev"
export SOAPUI_TERNAIR_PASSWORD="TernairPassword"
export SOAPUI_TERNAIR_DOMAIN="ternair"

# External
export SOAPUI_EXTERNAL_USERNAME="1571"
export SOAPUI_EXTERNAL_PASSWORD="ExternalPassword"
export SOAPUI_EXTERNAL_DOMAIN="dtglan"

# Reload shell configuration
source ~/.bashrc  # or source ~/.zshrc
```

### Setup (Windows):

```cmd
REM Set environment variables (Command Prompt)
set SOAPUI_SYSTEM_TOKEN=your-system-token
set SOAPUI_USERNAME=testuser@example.com
set SOAPUI_PASSWORD=YourPassword123

REM For permanent variables, use System Properties > Environment Variables
```

### Using Environment Variables in SoapUI:

Change the project properties to reference environment variables:

Instead of: `${#Project#systemToken}`
Use: `${#Env#SOAPUI_SYSTEM_TOKEN}`

---

## Alternative: External Properties File

Create a file: `credentials-local.properties`

```properties
# SSO Credentials
systemToken=your-system-token-here
userName=testuser@example.com
password=YourSecurePassword123
userToken=your-user-token-here
newPassword=NewSecurePassword456

# SharePoint Credentials
sharepoint_username=SV_ESB_Sharepoint
sharepoint_password=YourSharePointPassword
sharepoint_domain=DTGLAN

# Ternair Credentials
ternair_username=dtg.dev
ternair_password=YourTernairPassword
ternair_domain=ternair

# External Credentials
external_username=1571
external_password=YourExternalPassword
external_domain=dtglan
```

**Load in SoapUI Setup Script:**

```groovy
// Add this to Project → Setup Script
def propsFile = new File("credentials-local.properties")
if (propsFile.exists()) {
    def props = new Properties()
    propsFile.withInputStream { props.load(it) }

    props.each { key, value ->
        project.setPropertyValue(key.toString(), value.toString())
    }
    log.info("Credentials loaded from external file")
} else {
    log.warn("credentials-local.properties file not found")
}
```

---

## CI/CD Integration

For automated testing in CI/CD pipelines, use your platform's secret management:

### Jenkins Example:

```groovy
withCredentials([
    string(credentialsId: 'soapui-system-token', variable: 'SYSTEM_TOKEN'),
    string(credentialsId: 'soapui-username', variable: 'USERNAME'),
    string(credentialsId: 'soapui-password', variable: 'PASSWORD')
]) {
    sh """
        export SOAPUI_SYSTEM_TOKEN='${SYSTEM_TOKEN}'
        export SOAPUI_USERNAME='${USERNAME}'
        export SOAPUI_PASSWORD='${PASSWORD}'
        /opt/soapui/bin/testrunner.sh project.xml
    """
}
```

### GitLab CI Example:

```yaml
test:
  script:
    - export SOAPUI_SYSTEM_TOKEN=$CI_SYSTEM_TOKEN
    - export SOAPUI_USERNAME=$CI_USERNAME
    - export SOAPUI_PASSWORD=$CI_PASSWORD
    - testrunner.sh project.xml
  variables:
    CI_SYSTEM_TOKEN: $VAULT_SYSTEM_TOKEN
    CI_USERNAME: $VAULT_USERNAME
    CI_PASSWORD: $VAULT_PASSWORD
```

---

## Security Reminders

- ✅ **DO** use property expansion for all credentials
- ✅ **DO** store credentials in local files excluded from git
- ✅ **DO** use environment variables for sensitive data
- ✅ **DO** rotate credentials regularly
- ✅ **DO** use separate credentials for each environment

- ❌ **DON'T** commit credentials to version control
- ❌ **DON'T** share credentials via email or chat
- ❌ **DON'T** use production credentials in test environments
- ❌ **DON'T** hardcode credentials in test cases
- ❌ **DON'T** commit files ending in `-local.*`

---

## Troubleshooting

### Property Not Found Error

**Error**: `Property [propertyName] not found`

**Solution**: Make sure you've added the custom property to the project in SoapUI.

### Authentication Failed

**Error**: `401 Unauthorized` or `403 Forbidden`

**Solutions**:
1. Verify credentials are correct
2. Check if credentials have expired
3. Ensure you have the necessary permissions
4. Verify the domain name is correct (for Windows auth)

### Environment Variable Not Working

**Error**: Property expands to empty string

**Solutions**:
1. Verify environment variable is set: `echo $SOAPUI_SYSTEM_TOKEN` (Linux/Mac) or `echo %SOAPUI_SYSTEM_TOKEN%` (Windows)
2. Restart SoapUI after setting environment variables
3. Check syntax: `${#Env#VARIABLE_NAME}` (note: case-sensitive)

---

## Getting Credentials

To obtain credentials for testing:

1. **SSO Tokens**: Contact the SSO administrator or use the SSO admin portal
2. **SharePoint**: Request from IT support or Active Directory administrator
3. **Ternair**: Contact Ternair account manager or technical support
4. **External Systems**: Contact the external system administrator

For questions about credential management, contact the QA team lead or security team.

---

**Last Updated**: 2025-12-01
**Document Version**: 1.0
