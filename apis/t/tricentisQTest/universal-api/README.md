# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-15-as-16_1776283141443.png" alt="Tricentis qTest logo" width="28" height="28"> Tricentis qTest: Universal API

Tricentis qTest is a test management platform for projects, requirements, test cases, test runs, defects, attachments, comments, and execution results.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tricentisQTest/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tricentis.com/products/qtest-test-management
- **Vendor API docs:** https://docs.tricentis.com/qtest-saas/content/apis/overview/how_to_use_interactive_api_documentation.htm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Admin Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Admin Profile](actions/get-current-admin-profile.md) | read | Retrieves the current admin profile from Tricentis qTest. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Search Attachments](actions/search-attachments.md) | read | Finds attachments in Tricentis qTest by object criteria. |

### Authentication System

| Action | Operation | Description |
| --- | --- | --- |
| [List Authentication Systems](actions/list-authentication-systems.md) | read | Retrieves authentication systems from Tricentis qTest. |

### Build

| Action | Operation | Description |
| --- | --- | --- |
| [Get Build](actions/get-build.md) | read | Retrieves a build from Tricentis qTest. |
| [List Builds](actions/list-builds.md) | read | Retrieves available builds from Tricentis qTest. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Query Comments](actions/query-comments.md) | read | Finds comments in Tricentis qTest by query criteria. |

### Defect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Defect](actions/get-defect.md) | read | Retrieves a defect from Tricentis qTest. |
| [List Recently Updated Defects](actions/list-recently-updated-defects.md) | read | Retrieves recently updated defects from Tricentis qTest. |

### Defect Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Defect Comment](actions/get-defect-comment.md) | read | Retrieves a defect comment from Tricentis qTest. |
| [List Defect Comments](actions/list-defect-comments.md) | read | Retrieves defect comments from Tricentis qTest. |

### Field Allowed Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Field Allowed Values](actions/list-field-allowed-values.md) | read | Retrieves allowed field values from Tricentis qTest. |

### Jira Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Jira Connections](actions/list-jira-connections.md) | read | Retrieves Jira connections from Tricentis qTest. |

### Linked Artifact

| Action | Operation | Description |
| --- | --- | --- |
| [List Linked Artifacts](actions/list-linked-artifacts.md) | read | Retrieves linked artifacts from Tricentis qTest. |

### Module

| Action | Operation | Description |
| --- | --- | --- |
| [Get Module](actions/get-module.md) | read | Retrieves a module from Tricentis qTest. |
| [List Modules](actions/list-modules.md) | read | Retrieves available modules from Tricentis qTest. |

### Object Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Object Field](actions/get-object-field.md) | read | Retrieves an object field from Tricentis qTest. |
| [List Object Fields](actions/list-object-fields.md) | read | Retrieves object fields from Tricentis qTest. |

### Object History

| Action | Operation | Description |
| --- | --- | --- |
| [Query Object Histories](actions/query-object-histories.md) | read | Finds object histories in Tricentis qTest by query criteria. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Tricentis qTest. |
| [List Projects](actions/list-projects.md) | read | Retrieves available projects from Tricentis qTest. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in Tricentis qTest by search criteria. |

### Project Object

| Action | Operation | Description |
| --- | --- | --- |
| [Search Project Objects](actions/search-project-objects.md) | read | Finds project objects in Tricentis qTest by query criteria. |

### Release

| Action | Operation | Description |
| --- | --- | --- |
| [Get Release](actions/get-release.md) | read | Retrieves a release from Tricentis qTest. |
| [List Releases](actions/list-releases.md) | read | Retrieves available releases from Tricentis qTest. |

### Requirement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Requirement](actions/get-requirement.md) | read | Retrieves a requirement from Tricentis qTest. |
| [List Requirements](actions/list-requirements.md) | read | Retrieves available requirements from Tricentis qTest. |

### Requirement Defect

| Action | Operation | Description |
| --- | --- | --- |
| [List Requirement Defects](actions/list-requirement-defects.md) | read | Retrieves requirement defects from Tricentis qTest. |

### Requirement Test Run

| Action | Operation | Description |
| --- | --- | --- |
| [List Requirement Test Runs](actions/list-requirement-test-runs.md) | read | Retrieves requirement test runs from Tricentis qTest. |

### Requirement Trace Matrix Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Requirement Trace Matrix Report](actions/get-requirement-trace-matrix-report.md) | read | Retrieves a requirement trace matrix report from Tricentis qTest. |

### Test Case

| Action | Operation | Description |
| --- | --- | --- |
| [Get Test Case](actions/get-test-case.md) | read | Retrieves a test case from Tricentis qTest. |
| [List Test Cases](actions/list-test-cases.md) | read | Retrieves test cases from Tricentis qTest. |

### Test Case Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Case Versions](actions/list-test-case-versions.md) | read | Retrieves test case versions from Tricentis qTest. |

### Test Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Logs](actions/list-test-logs.md) | read | Retrieves test logs from Tricentis qTest. |

### Test Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Test Run](actions/get-test-run.md) | read | Retrieves a test run from Tricentis qTest. |
| [List Test Runs](actions/list-test-runs.md) | read | Retrieves test runs from Tricentis qTest. |

### Test Run Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Run Statuses](actions/list-test-run-statuses.md) | read | Retrieves test run statuses from Tricentis qTest. |

### Test Step

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Steps](actions/list-test-steps.md) | read | Retrieves test steps from Tricentis qTest. |

### Test Suite

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Suites](actions/list-test-suites.md) | read | Retrieves test suites from Tricentis qTest. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Tricentis qTest. |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [List User Groups](actions/list-user-groups.md) | read | Retrieves user groups from Tricentis qTest. |

