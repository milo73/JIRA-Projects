# Contributing to JIRA Projects Test Repository

Thank you for your interest in contributing to our SoapUI test automation repository! This document provides guidelines and best practices for contributing effectively.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Project Standards](#project-standards)
- [Naming Conventions](#naming-conventions)
- [Testing Guidelines](#testing-guidelines)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Pull Request Process](#pull-request-process)
- [Security Guidelines](#security-guidelines)

## 🤝 Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inclusive environment for all contributors. Please:

- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Accept constructive criticism gracefully
- Focus on what is best for the project and team
- Show empathy towards other contributors

## 🚀 Getting Started

### Prerequisites

1. **SoapUI Installation**
   - Install SoapUI 5.2.0 or later
   - Familiarize yourself with SoapUI basics
   - Review the [official documentation](https://www.soapui.org/docs/)

2. **Repository Access**
   - Clone the repository
   - Set up your local development environment
   - Ensure you can run existing tests

3. **Environment Access**
   - Obtain necessary credentials (request from team lead)
   - Verify network access to test environments
   - Test connectivity before making changes

### Development Setup

```bash
# Clone the repository
git clone <repository-url>
cd JIRA-Projects

# Create a new branch for your work
git checkout -b feature/your-feature-name

# Make your changes
# Test thoroughly

# Commit and push
git add .
git commit -m "feat: add description of your changes"
git push origin feature/your-feature-name
```

## 🔧 How to Contribute

### Types of Contributions

We welcome various types of contributions:

1. **New Test Cases**
   - Add test coverage for new features
   - Expand existing test suites
   - Add edge case testing

2. **Bug Fixes**
   - Fix broken test cases
   - Update outdated endpoints
   - Correct assertion logic

3. **Documentation**
   - Improve README files
   - Add inline comments
   - Create tutorials or guides

4. **Refactoring**
   - Improve test organization
   - Optimize test execution
   - Enhance code reusability

5. **Performance Improvements**
   - Reduce test execution time
   - Optimize resource usage
   - Improve test reliability

## 📏 Project Standards

### File Organization

Follow the established directory structure:

```
soap-projects/
├── environments/
│   ├── dev/          # Development environment tests
│   ├── test/         # Test environment tests
│   ├── acc/          # Acceptance environment tests
│   ├── vers/         # Version environment tests
│   ├── prd/          # Production environment tests
│   ├── edu/          # Education environment tests
│   ├── ci/           # CI environment tests
│   └── external/     # External integration tests
└── receivers/        # ESB receiver tests

rest-projects/
├── sso/              # SSO authentication tests
└── sharepoint/       # SharePoint integration tests

jira-projects/
└── api/              # JIRA API templates

utilities/            # Utility scripts and configs

docs/                 # Documentation files
```

### Naming Conventions

#### Project Files

Format: `{ENVIRONMENT}-{SERVICE}-{TYPE}-soapui-project.xml`

Examples:
- `TEST-ESB-WebService-soapui-project.xml`
- `PRD-SSO-REST-soapui-project.xml`
- `DEV-SharePoint-Integration-soapui-project.xml`

#### Test Suites

Format: `{Feature} {Environment} Test Suite`

Examples:
- `User Authentication DEV Test Suite`
- `Message Routing TEST Test Suite`
- `Order Processing PRD Test Suite`

#### Test Cases

Format: `TC_{Number}_{Description}`

Examples:
- `TC_001_Valid_Login_Request`
- `TC_002_Invalid_Credentials_Error`
- `TC_003_Token_Expiration_Handling`

#### Test Steps

Use descriptive names that explain the action:

- ✅ Good: `POST Login Request with Valid Credentials`
- ❌ Bad: `Request 1`

#### Properties

Use camelCase for property names:

- `userName`
- `systemToken`
- `endpointUrl`
- `maxRetryCount`

### SoapUI Best Practices

#### 1. Use Property Expansions

Never hardcode values that might change:

```groovy
// ❌ Bad
def endpoint = "http://server:8080/service"

// ✅ Good
def endpoint = context.expand('${#Project#endpoint}')
```

#### 2. Implement Error Handling

Always handle potential failures:

```groovy
try {
    def response = context.expand('${Response}')
    def slurper = new groovy.json.JsonSlurper()
    def json = slurper.parseText(response)
    // Process response
} catch (Exception e) {
    log.error("Failed to parse response: " + e.message)
    throw e
}
```

#### 3. Use Assertions Effectively

Add multiple assertion types for robust validation:

- **Contains Assertion**: Check for specific content
- **JsonPath Match**: Validate JSON structure
- **XPath Match**: Validate XML structure
- **Response Time**: Ensure performance requirements
- **Valid HTTP Status Codes**: Verify correct response codes

#### 4. Implement Proper Logging

Use logging for debugging and monitoring:

```groovy
log.info("Starting test case: " + testRunner.testCase.name)
log.debug("Request payload: " + request)
log.info("Response status: " + messageExchange.responseStatusCode)
```

#### 5. Parameterize Test Data

Use properties or data sources for test data:

```xml
<!-- Use project properties -->
<userName>${#Project#testUser}</userName>

<!-- Use test suite properties -->
<endpoint>${#TestSuite#baseUrl}</endpoint>

<!-- Use datasource -->
<customerId>${DataSource#users#id}</customerId>
```

## 🧪 Testing Guidelines

### Before Committing

1. **Run All Tests**
   - Execute your new/modified test cases
   - Ensure all assertions pass
   - Verify no regressions in existing tests

2. **Test Across Environments**
   - If applicable, test in DEV environment
   - Verify changes work in TEST environment
   - Document any environment-specific configurations

3. **Validate XML Structure**
   - Ensure project XML is well-formed
   - Check for any corrupted elements
   - Verify all references are intact

### Test Case Requirements

Every test case should include:

1. **Clear Description**
   - Purpose of the test
   - Expected behavior
   - Prerequisites

2. **Proper Setup**
   - Setup scripts if needed
   - Test data preparation
   - Environment configuration

3. **Comprehensive Assertions**
   - Status code validation
   - Response content validation
   - Performance assertions (where applicable)
   - Error handling validation

4. **Cleanup (TearDown)**
   - Resource cleanup
   - Data restoration
   - Connection closing

### Example Test Case Structure

```xml
TestCase: TC_001_User_Login_Success
├── Setup Script
│   └── Initialize test data
├── Request: POST /login
│   ├── Headers
│   ├── Body (parameterized)
│   └── Properties
├── Assertions
│   ├── HTTP Status 200
│   ├── Contains: "token"
│   ├── JsonPath: $.success == true
│   └── Response Time < 2000ms
└── TearDown Script
    └── Clear session data
```

## 💬 Commit Message Guidelines

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature or test case
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting changes (no code logic change)
- `refactor`: Code refactoring
- `test`: Adding or modifying tests
- `chore`: Maintenance tasks

### Examples

```bash
feat(soap): add new test cases for message routing

Added comprehensive test coverage for ESB message routing scenarios:
- Valid message routing
- Invalid endpoint handling
- Timeout scenarios
- Retry logic validation

Closes #123

---

fix(rest): correct SSO token endpoint URL

Updated the SSO token endpoint from dev1 to tst1 environment.
The previous endpoint was deprecated.

---

docs(readme): update installation instructions

Added section on SoapUI Pro features and clarified
version requirements.

---

refactor(jira): reorganize JIRA API templates

Moved templates into dedicated api/ subdirectory for
better organization and discoverability.
```

## 🔀 Pull Request Process

### Before Submitting

1. **Update Documentation**
   - Update README if adding new features
   - Add/update inline comments
   - Document any new dependencies

2. **Test Thoroughly**
   - Run all affected test suites
   - Verify no breaking changes
   - Test in appropriate environment(s)

3. **Clean Up**
   - Remove debug code
   - Remove commented-out code
   - Ensure code follows style guidelines

### PR Description Template

```markdown
## Description
Brief description of the changes

## Type of Change
- [ ] New test case(s)
- [ ] Bug fix
- [ ] Documentation update
- [ ] Refactoring
- [ ] Performance improvement

## Testing Performed
- [ ] Ran all affected test suites
- [ ] Tested in DEV environment
- [ ] Tested in TEST environment
- [ ] All assertions pass

## Screenshots/Evidence
(If applicable, add screenshots or test results)

## Checklist
- [ ] My code follows the project style guidelines
- [ ] I have performed a self-review of my changes
- [ ] I have commented my code where necessary
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
- [ ] No sensitive information is committed

## Related Issues
Closes #(issue number)
```

### Review Process

1. Submit PR with descriptive title and complete description
2. Await review from at least one team member
3. Address any requested changes
4. Obtain approval before merging
5. Squash commits if requested
6. Merge using the appropriate strategy

## 🔒 Security Guidelines

### Critical Rules

1. **NEVER commit credentials**
   - No usernames or passwords
   - No API keys or tokens
   - No system tokens
   - No sensitive URLs

2. **Use Parameterization**
   - Store credentials in project properties
   - Use environment variables
   - Reference external configuration files

3. **Review Before Commit**
   - Double-check all XML files
   - Search for hardcoded credentials
   - Use git diff to review changes

4. **Sensitive Data Handling**
   - Mask sensitive data in logs
   - Avoid printing full request/response in shared reports
   - Use secure vaults for credential storage

### Pre-Commit Checklist

```bash
# Search for potential credentials
grep -r "password" --include="*.xml"
grep -r "token" --include="*.xml"
grep -r "@dtg.nl" --include="*.xml"

# Review your changes
git diff

# Check what will be committed
git status
```

## 📞 Getting Help

If you need assistance:

1. **Check Documentation**
   - Review README.md
   - Check existing test examples
   - Consult SoapUI documentation

2. **Ask the Team**
   - Reach out on team chat
   - Schedule a pairing session
   - Contact the QA lead

3. **Open an Issue**
   - Describe your question/problem
   - Provide context and examples
   - Tag appropriate team members

## 🎯 Quality Standards

We strive for:

- **Reliability**: Tests should be deterministic and repeatable
- **Maintainability**: Code should be clean and well-documented
- **Performance**: Tests should execute efficiently
- **Coverage**: Comprehensive testing of all scenarios
- **Clarity**: Clear naming and documentation

## 📚 Additional Resources

- [SoapUI Documentation](https://www.soapui.org/docs/)
- [Groovy Scripting Guide](http://groovy-lang.org/documentation.html)
- [REST API Testing Best Practices](https://www.soapui.org/docs/rest-testing/)
- [SOAP Testing Tutorial](https://www.soapui.org/docs/soap-and-wsdl/)

## 📝 Questions?

If you have questions about contributing, please:

1. Review this guide thoroughly
2. Check existing issues and PRs
3. Contact the repository maintainers

---

**Thank you for contributing to our test automation efforts!**

Your contributions help ensure the quality and reliability of our services.
