# Project Structure Documentation

## 📁 Overview

This document provides a detailed explanation of the repository structure, file organization principles, and guidelines for maintaining the project hierarchy.

## 🏗️ Directory Structure

```
JIRA-Projects/
│
├── .git/                          # Git version control directory
├── .gitattributes                 # Git attributes configuration
├── .gitignore                     # Git ignore patterns
│
├── README.md                      # Main repository documentation
├── CONTRIBUTING.md                # Contribution guidelines
│
├── docs/                          # Documentation directory
│   ├── PROJECT_STRUCTURE.md      # This file
│   ├── SECURITY.md               # Security best practices
│   └── [future docs]             # Additional documentation
│
├── soap-projects/                 # SOAP/ESB web service test projects
│   ├── environments/             # Environment-specific projects
│   │   ├── dev/                  # Development environment
│   │   │   └── DEV-ESB-WebService-soapui-project.xml
│   │   ├── test/                 # Test environment
│   │   │   └── TEST-ESB-WebService-soapui-project.xml
│   │   ├── acc/                  # Acceptance environment
│   │   │   └── ACC-ESB-WebService-soapui-project.xml
│   │   ├── vers/                 # Version environment
│   │   │   └── VERS-ESB-WebService-soapui-project.xml
│   │   ├── prd/                  # Production environment
│   │   │   └── PRD-ESB-WebService-soapui-project.xml
│   │   ├── edu/                  # Education environment
│   │   │   └── EDU-ESB-WebService-soapui-project.xml
│   │   ├── ci/                   # Continuous Integration environment
│   │   │   └── CI-ESB-WebService-soapui-project.xml
│   │   └── external/             # External integrations
│   │       ├── Extern-ESB-WebService-soapui-project.xml
│   │       └── External-ESB-TEST-Env-soapui-project.xml
│   │
│   ├── receivers/                # ESB receiver test projects
│   │   ├── devutil-esb-receiver-soapui-project.xml
│   │   ├── TEST_UTIL-receiver-soapui-project.xml
│   │   ├── CI_T001-esb-receiver-soapui-project.xml
│   │   ├── TEST_T002-esb-receiver-soapui-project.xml
│   │   └── ACC_T003-esb-receiver-soapui-project.xml
│   │
│   └── Ternair-soapui-project.xml  # Ternair-specific SOAP project
│
├── rest-projects/                 # REST API test projects
│   ├── sso/                      # Single Sign-On authentication
│   │   ├── REST-SSO-Login.xml
│   │   └── REST-Project-SsoTokenEndpoint-TEST-Env-soapui-project.xml
│   │
│   ├── sharepoint/               # SharePoint integration tests
│   │   ├── SP2013-SharepointQuery-on-PROD-soapui-project.xml
│   │   └── SP2013-SharepointQuery-on-TEST-soapui-project.xml
│   │
│   └── MONO-REST-Project-soapui-project.xml  # Monolithic REST project
│
├── jira-projects/                # JIRA-related automation
│   ├── DTG Mantra Jira.xml      # Main JIRA integration workflows
│   ├── Jira REST BR gathering.xml  # Business requirements gathering
│   └── api/                      # JIRA API examples and templates
│       └── subtask.txt           # Subtask creation template
│
└── utilities/                    # Utility scripts and configurations
    └── prop-preset-looping v2.txt  # Property looping templates

```

## 📂 Directory Descriptions

### Root Level

#### Configuration Files

- **`.gitignore`**: Specifies intentionally untracked files that Git should ignore
  - OS-specific files (Windows, macOS)
  - SoapUI generated files (logs, reports, backups)
  - IDE configuration files
  - Credential files
  - Temporary files

- **`.gitattributes`**: Defines attributes for paths (line endings, diff handling, etc.)

#### Documentation Files

- **`README.md`**: Primary repository documentation
  - Overview and purpose
  - Getting started guide
  - Project structure summary
  - Usage instructions
  - Troubleshooting

- **`CONTRIBUTING.md`**: Guidelines for contributors
  - Contribution process
  - Coding standards
  - Commit message format
  - Pull request process

### `/soap-projects/`

Contains all SOAP-based web service test projects, primarily for ESB (Enterprise Service Bus) testing.

#### `/soap-projects/environments/`

Environment-specific test projects organized by deployment stage.

**Purpose**: Segregate tests by environment to:
- Prevent accidental testing against wrong environment
- Maintain environment-specific configurations
- Enable parallel testing across environments
- Support environment promotion workflows

**Environments**:

1. **`dev/`** - Development Environment
   - Primary development testing
   - Frequent updates and changes
   - May have unstable features
   - Endpoint pattern: `ams-jbf-d*:8092`

2. **`test/`** - Test Environment
   - Formal testing phase
   - Relatively stable
   - Integration testing
   - Endpoint pattern: `*.tst1.dtg.nl`

3. **`acc/`** - Acceptance Environment
   - User acceptance testing (UAT)
   - Pre-production validation
   - Business stakeholder testing
   - Production-like configuration

4. **`vers/`** - Version Environment
   - Version-specific testing
   - Release candidate validation
   - Version compatibility testing

5. **`prd/`** - Production Environment
   - Live production testing
   - Health checks and monitoring
   - Production validation
   - **⚠️ Use with extreme caution**

6. **`edu/`** - Education Environment
   - Training purposes
   - Demo environment
   - Learning and experimentation
   - Non-critical testing

7. **`ci/`** - Continuous Integration Environment
   - Automated testing
   - Build pipeline validation
   - CI/CD integration tests
   - Rapid feedback loop

8. **`external/`** - External Integrations
   - Third-party integrations
   - External partner testing
   - Cross-organization services
   - External endpoint testing

#### `/soap-projects/receivers/`

ESB receiver test projects that validate message consumption and processing.

**Purpose**: Test the receiving end of ESB integrations:
- Message reception
- Queue processing
- Asynchronous handling
- Consumer validation

**Naming Convention**: `{ENV}_{ID}-esb-receiver-soapui-project.xml`

Examples:
- `devutil-esb-receiver-soapui-project.xml`: Development utility receiver
- `TEST_T002-esb-receiver-soapui-project.xml`: Test environment, instance T002
- `CI_T001-esb-receiver-soapui-project.xml`: CI environment, instance T001

#### Other SOAP Projects

- **`Ternair-soapui-project.xml`**: Ternair marketing automation integration tests

### `/rest-projects/`

Contains all REST API test projects for modern HTTP-based services.

#### `/rest-projects/sso/`

Single Sign-On (SSO) authentication testing.

**Purpose**: Validate authentication flows:
- User login
- Token generation
- Token validation
- Password management
- Session handling

**Files**:
- `REST-SSO-Login.xml`: Basic SSO login operations
- `REST-Project-SsoTokenEndpoint-TEST-Env-soapui-project.xml`: Token endpoint testing

**Endpoints Tested**:
- `POST /login`: User authentication
- `POST /changepassword`: Password change operations
- Token validation and refresh

#### `/rest-projects/sharepoint/`

SharePoint 2013 integration testing.

**Purpose**: Validate SharePoint operations:
- List querying
- Data retrieval
- Cross-environment consistency
- SharePoint API compatibility

**Files**:
- `SP2013-SharepointQuery-on-PROD-soapui-project.xml`: Production SharePoint queries
- `SP2013-SharepointQuery-on-TEST-soapui-project.xml`: Test SharePoint queries

#### Other REST Projects

- **`MONO-REST-Project-soapui-project.xml`**: Monolithic REST project (legacy or consolidated tests)

### `/jira-projects/`

JIRA workflow automation and API testing.

**Purpose**: Automate JIRA operations:
- Issue creation
- Workflow transitions
- Business requirements gathering
- Task management automation

**Files**:
- `DTG Mantra Jira.xml`: Main JIRA integration workflows
- `Jira REST BR gathering.xml`: Business requirements gathering automation

#### `/jira-projects/api/`

JIRA API templates and examples.

**Purpose**: Provide reusable templates for common JIRA operations.

**Files**:
- `subtask.txt`: JSON template for creating JIRA subtasks

**Example Usage**:
```json
{
    "fields": {
        "project": {"key": "DTGESB"},
        "parent": {"key": "DTGESB-3456"},
        "summary": "Sub-task of DTGESB-2936",
        "description": "Task description",
        "issuetype": {"id": "5"}
    }
}
```

### `/utilities/`

Utility scripts, templates, and configuration files.

**Purpose**: Shared resources and helper files:
- Property templates
- Common scripts
- Configuration examples
- Reusable code snippets

**Files**:
- `prop-preset-looping v2.txt`: Property looping template for iterative testing

**Contents Example**:
```
Total=
Value=
Count=0
Next=
StopLoop=
rowCount=1
Epics=
```

### `/docs/`

Additional documentation beyond the main README.

**Purpose**: Detailed technical documentation:
- Architecture decisions
- API specifications
- Troubleshooting guides
- Best practices

**Files**:
- `PROJECT_STRUCTURE.md`: This document
- `SECURITY.md`: Security guidelines and best practices
- Future: API documentation, tutorials, runbooks

## 🎯 Organization Principles

### 1. Separation by Type

Projects are organized by technology type (SOAP vs REST) to:
- Simplify navigation
- Enable technology-specific tooling
- Facilitate focused testing strategies
- Support different testing approaches

### 2. Environment Segregation

Environment-specific projects are isolated to:
- Prevent cross-environment contamination
- Enable parallel testing
- Support environment-specific configurations
- Facilitate deployment pipelines

### 3. Functional Grouping

Related functionality is grouped together:
- SSO projects in one directory
- SharePoint projects together
- JIRA projects consolidated
- Receivers in dedicated folder

### 4. Scalability

Structure supports growth:
- Easy to add new environments
- Simple to add new project types
- Room for additional documentation
- Flexible for future needs

## 📝 Naming Conventions

### File Naming

**SOAP Projects**: `{ENV}-{SERVICE}-{TYPE}-soapui-project.xml`
- Example: `TEST-ESB-WebService-soapui-project.xml`

**REST Projects**: `{SERVICE}-{ENV}-{TYPE}-soapui-project.xml`
- Example: `REST-Project-SsoTokenEndpoint-TEST-Env-soapui-project.xml`

**Receivers**: `{ENV}_{ID}-esb-receiver-soapui-project.xml`
- Example: `TEST_T002-esb-receiver-soapui-project.xml`

### Directory Naming

- Lowercase for standard directories
- Kebab-case for multi-word names
- Descriptive and concise
- No spaces in directory names

## 🔄 Maintenance Guidelines

### Adding New Projects

1. **Determine project type** (SOAP, REST, JIRA)
2. **Identify environment** (if applicable)
3. **Place in appropriate directory**
4. **Follow naming conventions**
5. **Update documentation**

### Reorganizing Structure

When reorganizing:
1. Create new directory structure
2. Use `git mv` to move files (preserves history)
3. Update all documentation
4. Test file paths in automation
5. Communicate changes to team

### Deprecated Projects

For deprecated or obsolete projects:
1. Create `/archive/` directory
2. Move deprecated projects there
3. Add `DEPRECATED.md` explaining why
4. Update README to reflect changes
5. Eventually remove after archive period

## 🔍 Finding Projects

### By Environment

```bash
# Find all TEST environment projects
find soap-projects/environments/test -name "*.xml"

# Find all receiver projects
find soap-projects/receivers -name "*.xml"
```

### By Technology

```bash
# All SOAP projects
find soap-projects -name "*.xml"

# All REST projects
find rest-projects -name "*.xml"
```

### By Service

```bash
# ESB Web Service projects
find . -name "*ESB-WebService*.xml"

# SSO projects
find rest-projects/sso -name "*.xml"
```

## 📊 Project Statistics

Current project counts:

- **SOAP Projects**: 18 files
  - Environment-specific: 10 projects
  - Receivers: 5 projects
  - Other: 3 projects

- **REST Projects**: 5 files
  - SSO: 2 projects
  - SharePoint: 2 projects
  - Other: 1 project

- **JIRA Projects**: 3 files

- **Utilities**: 1 file

**Total Test Projects**: 27 files

## 🚀 Future Enhancements

Planned structure improvements:

1. **Mock Services Directory**: `/mocks/` for mock service definitions
2. **Test Data Directory**: `/test-data/` for external test data files
3. **Scripts Directory**: `/scripts/` for automation scripts
4. **Reports Directory**: `/reports/` for generated reports (gitignored)
5. **Templates Directory**: `/templates/` for project templates

## 📞 Questions

For questions about project organization:
- Review this document
- Check CONTRIBUTING.md for guidelines
- Contact the QA team lead
- Open an issue for clarification

---

**Last Updated**: 2025-12-01
**Document Version**: 1.0
**Maintained By**: DTG QA Team
