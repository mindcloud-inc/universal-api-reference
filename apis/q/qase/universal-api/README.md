# <img src="https://images.mindcloud.co/apps/icons/qase_1776179939021.png" alt="Qase logo" width="28" height="28"> Qase: Universal API

Qase is a test management platform for managing projects, suites, cases, runs, plans, defects, milestones, shared steps, attachments, and related testing resources through the Qase TestOps API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qase/latest
- **Actions:** 83
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://qase.io
- **Vendor API docs:** https://developers.qase.io/reference/get-projects

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qase/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (83)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Remove attachment by Hash](actions/delete-attachment.md) | delete | Deletes an attachment from Qase by hash. |
| [Get attachment by Hash](actions/get-attachment.md) | read | Retrieves an attachment from Qase by hash. |
| [Get all attachments](actions/get-attachments.md) | read | Retrieves attachments from Qase. |
| [Upload attachment](actions/upload-attachment.md) | update | Uploads an attachment to Qase. |

### Author

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific author](actions/get-author.md) | read | Retrieves an author from Qase. |
| [Get all authors](actions/get-authors.md) | read | Retrieves authors from Qase. |

### Case

| Action | Operation | Description |
| --- | --- | --- |
| [Create test cases in bulk](actions/bulk.md) | create | Creates multiple test cases in Qase. |
| [Attach the external issues to the test cases](actions/case-attach-external-issue.md) | update | Attaches external issues to test cases in Qase. |
| [Detach the external issues from the test cases](actions/case-detach-external-issue.md) | update | Detaches external issues from test cases in Qase. |
| [Create a new test case](actions/create-case.md) | create | Creates a new test case in Qase. |
| [Delete test case](actions/delete-case.md) | delete | Deletes a test case from Qase. |
| [Get a specific test case](actions/get-case.md) | read | Retrieves a test case from Qase. |
| [Get all test cases](actions/get-cases.md) | read | Retrieves test cases from Qase. |
| [Update test case](actions/update-case.md) | update | Updates an existing test case in Qase. |

### Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new configuration in a particular group](actions/create-configuration.md) | create | Creates a new configuration in a Qase group. |
| [Create a new configuration group](actions/create-configuration-group.md) | create | Creates a new configuration group in Qase. |
| [Get all configuration groups with configurations](actions/get-configurations.md) | read | Retrieves configuration groups and configurations from Qase. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create new Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in Qase. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes a custom field from Qase. |
| [Get Custom Field](actions/get-custom-field.md) | read | Retrieves a custom field from Qase. |
| [Get all Custom Fields](actions/get-custom-fields.md) | read | Retrieves custom fields from Qase. |
| [Update Custom Field](actions/update-custom-field.md) | update | Updates an existing custom field in Qase. |

### Defect

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new defect](actions/create-defect.md) | create | Creates a new defect in Qase. |
| [Delete defect](actions/delete-defect.md) | delete | Deletes a defect from Qase. |
| [Get a specific defect](actions/get-defect.md) | read | Retrieves a defect from Qase. |
| [Get all defects](actions/get-defects.md) | read | Retrieves defects from Qase. |
| [Resolve a specific defect](actions/resolve-defect.md) | update | Resolves a defect in Qase. |
| [Update defect](actions/update-defect.md) | update | Updates an existing defect in Qase. |
| [Update a specific defect status](actions/update-defect-status.md) | update | Updates a defect status in Qase. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new environment](actions/create-environment.md) | create | Creates a new environment in Qase. |
| [Delete environment](actions/delete-environment.md) | delete | Deletes an environment from Qase. |
| [Get a specific environment](actions/get-environment.md) | read | Retrieves an environment from Qase. |
| [Get all environments](actions/get-environments.md) | read | Retrieves environments from Qase. |
| [Update environment](actions/update-environment.md) | update | Updates an existing environment in Qase. |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new milestone](actions/create-milestone.md) | create | Creates a new milestone in Qase. |
| [Delete milestone](actions/delete-milestone.md) | delete | Deletes a milestone from Qase. |
| [Get a specific milestone](actions/get-milestone.md) | read | Retrieves a milestone from Qase. |
| [Get all milestones](actions/get-milestones.md) | read | Retrieves milestones from Qase. |
| [Update milestone](actions/update-milestone.md) | update | Updates an existing milestone in Qase. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new plan](actions/create-plan.md) | create | Creates a new test plan in Qase. |
| [Delete plan](actions/delete-plan.md) | delete | Deletes a test plan from Qase. |
| [Get a specific plan](actions/get-plan.md) | read | Retrieves a test plan from Qase. |
| [Get all plans](actions/get-plans.md) | read | Retrieves test plans from Qase. |
| [Update plan](actions/update-plan.md) | update | Updates an existing test plan in Qase. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create new project](actions/create-project.md) | create | Creates a new project in Qase. |
| [Delete Project by code](actions/delete-project.md) | delete | Deletes a project from Qase by code. |
| [Get Project by code](actions/get-project.md) | read | Retrieves a project from Qase by code. |
| [Grant access to project by code](actions/grant-access-to-project.md) | create | Grants access to a project in Qase. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Qase. |
| [Revoke access to project by code](actions/revoke-access-to-project.md) | delete | Revokes access to a project in Qase. |

### Result

| Action | Operation | Description |
| --- | --- | --- |
| [Create test run result](actions/create-result.md) | create | Creates a test run result in Qase. |
| [Bulk create test run result](actions/create-result-bulk.md) | create | Creates multiple test run results in Qase. |
| [Delete test run result](actions/delete-result.md) | delete | Deletes a test run result from Qase. |
| [Get test run result by code](actions/get-result.md) | read | Retrieves a test run result from Qase by hash. |
| [Get all test run results](actions/get-results.md) | read | Retrieves test run results from Qase. |
| [Update test run result](actions/update-result.md) | update | Updates an existing test run result in Qase. |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [Complete a specific run](actions/complete-run.md) | update | Completes a test run in Qase. |
| [Create a new run](actions/create-run.md) | create | Creates a new test run in Qase. |
| [Delete run](actions/delete-run.md) | delete | Deletes a test run from Qase. |
| [Get a specific run](actions/get-run.md) | read | Retrieves a test run from Qase. |
| [Get all runs](actions/get-runs.md) | read | Retrieves test runs from Qase. |
| [Update external issues for runs](actions/run-update-external-issue.md) | update | Updates external issue links for test runs in Qase. |
| [Update a specific run](actions/update-run.md) | update | Updates an existing test run in Qase. |
| [Update publicity of a specific run](actions/update-run-publicity.md) | update | Updates test run publicity in Qase. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search entities by Qase Query Language (QQL)](actions/search.md) | read | Finds entities in Qase using Qase Query Language. |

### Shared Parameter

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new shared parameter](actions/create-shared-parameter.md) | create | Creates a new shared parameter in Qase. |
| [Delete shared parameter](actions/delete-shared-parameter.md) | delete | Deletes a shared parameter from Qase. |
| [Get a specific shared parameter](actions/get-shared-parameter.md) | read | Retrieves a shared parameter from Qase. |
| [Get all shared parameters](actions/get-shared-parameters.md) | read | Retrieves shared parameters from Qase. |
| [Update shared parameter](actions/update-shared-parameter.md) | update | Updates an existing shared parameter in Qase. |

### Shared Step

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new shared step](actions/create-shared-step.md) | create | Creates a new shared step in Qase. |
| [Delete shared step](actions/delete-shared-step.md) | delete | Deletes a shared step from Qase. |
| [Get a specific shared step](actions/get-shared-step.md) | read | Retrieves a shared step from Qase. |
| [Get all shared steps](actions/get-shared-steps.md) | read | Retrieves shared steps from Qase. |
| [Update shared step](actions/update-shared-step.md) | update | Updates an existing shared step in Qase. |

### Suite

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new test suite](actions/create-suite.md) | create | Creates a new test suite in Qase. |
| [Delete test suite](actions/delete-suite.md) | delete | Deletes a test suite from Qase. |
| [Get a specific test suite](actions/get-suite.md) | read | Retrieves a test suite from Qase. |
| [Get all test suites](actions/get-suites.md) | read | Retrieves test suites from Qase. |
| [Update test suite](actions/update-suite.md) | update | Updates an existing test suite in Qase. |

### System Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get all System Fields](actions/get-system-fields.md) | read | Retrieves system fields from Qase. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific user](actions/get-user.md) | read | Retrieves a user from Qase. |
| [Get all users](actions/get-users.md) | read | Retrieves users from Qase. |

