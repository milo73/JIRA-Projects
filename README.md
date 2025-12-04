# JIRA Projects - SoapUI Test Automation Repository

## 📋 Overview

This repository contains a comprehensive collection of SoapUI projects for testing and validating web services across multiple environments. The projects cover SOAP-based ESB (Enterprise Service Bus) services, REST APIs for SSO authentication, SharePoint integrations, and JIRA workflow automation.

## 🎯 Purpose

The primary objectives of this repository are to:

- **Centralize test automation**: Maintain all SoapUI test projects in a single, organized location
- **Support multiple environments**: Provide separate test configurations for DEV, TEST, ACC, VERS, PRD, EDU, and CI environments
- **Enable continuous testing**: Facilitate automated testing of web services and APIs
- **Document API interactions**: Serve as living documentation for ESB web service integrations
- **Ensure quality**: Validate web service functionality across different deployment stages

## 📁 Repository Structure

```
JIRA-Projects/
├── soap-projects/              # SOAP/ESB web service test projects
│   ├── environments/          # Environment-specific test projects
│   │   ├── dev/              # Development environment
│   │   ├── test/             # Test environment
│   │   ├── acc/              # Acceptance environment
│   │   ├── vers/             # Version environment
│   │   ├── prd/              # Production environment
│   │   ├── edu/              # Education environment
│   │   ├── ci/               # Continuous Integration environment
│   │   └── external/         # External integrations
│   └── receivers/            # ESB receiver test projects
│
├── rest-projects/             # REST API test projects
│   ├── sso/                  # Single Sign-On authentication
│   └── sharepoint/           # SharePoint integration tests
│
├── jira-projects/            # JIRA-related automation
│   └── api/                  # JIRA API examples and templates
│
├── utilities/                # Utility scripts and configurations
│
└── docs/                     # Additional documentation

```

## 🚀 Getting Started

### Prerequisites

Before using these test projects, ensure you have:

1. **SoapUI** (version 5.2.0 or later) installed
   - Download from: https://www.soapui.org/downloads/soapui/
   - Both Open Source and Pro versions are supported

2. **Network Access** to the target environments:
   - Development servers (ams-jbf-d*)
   - Test servers (*.tst1.dtg.nl)
   - Production servers (as applicable)

3. **Valid Credentials** for authentication (never commit credentials to the repository)

### Opening Projects

1. Launch SoapUI
2. Go to **File → Import Project**
3. Navigate to the appropriate directory based on your testing needs
4. Select the `.xml` project file
5. Click **Open**

### Configuring Credentials

**IMPORTANT**: All projects use property expansion for credentials. You must configure credentials before running tests.

**Quick Setup:**

1. Open your project in SoapUI
2. Right-click on the project name
3. Select **Custom Properties**
4. Add the required properties for your project:

   For SSO projects:
   - `systemToken` - Your system authentication token
   - `userName` - Your username/email
   - `password` - Your password
   - `userToken` - User authentication token (for change password operations)
   - `newPassword` - New password value (for change password operations)

   For SharePoint projects:
   - `sharepoint_username` - SharePoint service account
   - `sharepoint_password` - SharePoint password
   - `sharepoint_domain` - Windows domain (e.g., DTGLAN)

**Detailed Instructions**: See [docs/credentials-template.md](docs/credentials-template.md) for complete configuration guide including:
- All required properties for each project
- Environment variable configuration
- External properties file setup
- CI/CD integration examples

### Quick Start Example

```bash
# Clone the repository
git clone <repository-url>
cd JIRA-Projects

# Open a specific environment project
# Navigate to: soap-projects/environments/test/
# Open: TEST-ESB-WebService-soapui-project.xml in SoapUI
```

## 📚 Project Categories

### SOAP Projects - ESB Web Services

The ESB (Enterprise Service Bus) web service projects test the core integration layer:

- **Endpoints**: Test the `postEsbMessage` operation
- **Message Format**: XML-based SOAP messages
- **Response Validation**: Checks for `OK` or `ERROR` status codes
- **Environments Covered**: All deployment stages from DEV to PRD

**Key Operations Tested:**
- Message posting and routing
- Error handling and validation
- Response time and performance
- Service availability

### REST Projects

#### SSO (Single Sign-On)
- Authentication endpoint testing
- Token generation and validation
- Password change operations
- Session management

#### SharePoint Integration
- SharePoint 2013 query operations
- List data retrieval
- Cross-environment consistency testing

### JIRA Projects

Automation projects for JIRA workflow management:
- **DTG Mantra Jira**: Main JIRA integration workflows
- **Jira REST BR gathering**: Business requirements gathering automation
- **API Templates**: Reusable templates for JIRA operations (create subtasks, update issues, etc.)

### Receiver Projects

ESB receiver test projects for validating message consumption:
- Development utility receivers (`devutil-esb-receiver`)
- Test environment receivers (`TEST_T002`, `TEST_UTIL`)
- Continuous Integration receivers (`CI_T001`)
- Acceptance receivers (`ACC_T003`)

## 🔒 Security Best Practices

### ⚠️ IMPORTANT: Credential Management

**NEVER commit sensitive information to the repository!**

This includes:
- Passwords
- API keys
- System tokens
- User tokens
- Authentication credentials

### Handling Credentials in SoapUI

1. **Use Project Properties**: Store credentials in project-level custom properties
2. **Use Environment Variables**: Reference `${#Env#VARIABLE_NAME}` in requests
3. **Local Configuration Files**: Create `*-local.xml` files (ignored by `.gitignore`)
4. **SoapUI Vaults**: Use SoapUI Pro's encrypted property vaults

### Example: Parameterizing Credentials

Instead of:
```json
{
    "userName": "user@example.com",
    "password": "MyPassword123"
}
```

Use:
```json
{
    "userName": "${#Project#username}",
    "password": "${#Project#password}"
}
```

## 🔧 Configuration

### Environment-Specific Settings

Each environment has its own project file with pre-configured:
- Endpoint URLs
- Connection timeouts
- Assertion rules
- Mock services (where applicable)

### Customizing Properties

To customize test execution:

1. Open the project in SoapUI
2. Navigate to **Project → Custom Properties**
3. Add/modify properties as needed
4. Reference properties using `${#Project#PropertyName}`

### Property Looping

The `utilities/prop-preset-looping v2.txt` file contains templates for:
- Iterative test execution
- Data-driven testing
- Counter management
- Loop control variables

## 🧪 Running Tests

### Manual Execution

1. Open the project in SoapUI
2. Expand the test suite
3. Right-click on a test case
4. Select **Run TestCase**

### Command Line Execution

```bash
# Basic execution
testrunner.sh -s"TestSuite" -c"TestCase" /path/to/project.xml

# With reporting
testrunner.sh -s"TestSuite" -r -j /path/to/project.xml

# CI/CD integration
testrunner.sh -s"TestSuite" -f/reports -J /path/to/project.xml
```

### Automated Execution

For continuous integration:

```bash
# Example Jenkins/GitLab CI command
/opt/soapui/bin/testrunner.sh \
  -s"TestSuite" \
  -c"TestCase" \
  -f/var/reports \
  -j \
  -R"JUnit-Style Report" \
  soap-projects/environments/test/TEST-ESB-WebService-soapui-project.xml
```

## 📊 Test Reporting

Test results can be exported in multiple formats:
- **JUnit XML**: For CI/CD integration
- **HTML Reports**: Human-readable test summaries
- **PDF Reports**: (SoapUI Pro) Detailed test documentation
- **Excel**: (SoapUI Pro) Data analysis and metrics

## 🛠️ Maintenance and Updates

### Updating WSDL/Service Definitions

When web service definitions change:

1. Open the project in SoapUI
2. Right-click on the service interface
3. Select **Update Definition**
4. Choose the updated WSDL URL or file
5. Review and accept changes
6. Test the updated operations

### Version Control Best Practices

- **Commit frequently**: Track changes to test cases and assertions
- **Use meaningful commit messages**: Describe what tests were added/modified
- **Branch for major changes**: Create feature branches for new test suites
- **Review before merging**: Ensure tests pass before merging to main branch

## 📖 Documentation

Additional documentation available in the `docs/` directory:

- **PROJECT_STRUCTURE.md**: Detailed repository organization
- **CONTRIBUTING.md**: Guidelines for contributing to the repository
- **SECURITY.md**: Security policies and credential management

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for:
- How to add new test projects
- Coding standards and naming conventions
- Pull request process
- Testing requirements

## 🔍 Troubleshooting

### Common Issues

**Connection Timeouts**
- Verify network access to target servers
- Check VPN connection if accessing internal environments
- Increase timeout values in project settings

**Authentication Failures**
- Verify credentials are correct and not expired
- Check that system tokens are valid
- Ensure user has appropriate permissions

**WSDL/Service Definition Not Found**
- Confirm service is running in target environment
- Check firewall rules and network access
- Verify URL is correct and accessible

**XML Parsing Errors**
- Validate XML structure using an XML validator
- Check for special characters that need escaping
- Ensure namespaces are correctly defined

## 📞 Support

For issues, questions, or suggestions:

1. Check the documentation in the `docs/` folder
2. Review existing issues in the repository
3. Contact the QA/Test Automation team
4. Create a new issue with detailed information

## 📝 License

[Specify your license here]

## 🏷️ Tags and Labels

- SoapUI
- Web Services Testing
- SOAP
- REST API
- ESB Testing
- Test Automation
- Integration Testing
- JIRA Automation
- CI/CD

## 📅 Version History

- **Latest**: Repository reorganization and documentation improvements
- See commit history for detailed changes

---

**Last Updated**: 2025-12-01
**Maintained By**: DTG QA Team
**SoapUI Version**: 5.2.0+
