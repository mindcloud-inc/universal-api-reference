# <img src="https://images.mindcloud.co/apps/icons/testlify_1775665881513.png" alt="Testlify logo" width="28" height="28"> Testlify: Universal API

Create assessments, invite candidates, and review hiring results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/testlify/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://testlify.com
- **Vendor API docs:** https://docs.testlify.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assessments](actions/list-assessments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-assessments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (21)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Access Token](actions/create-access-token.md) | create | Creates a new access token in Testlify. |
| [List Access Tokens](actions/list-access-tokens.md) | read | Retrieves Testlify access tokens with optional filters. |

### Assessment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assessment From Template](actions/create-assessment-from-template.md) | create | Creates a Testlify assessment from an existing template. |
| [Create Compose Assessment](actions/create-compose-assessment.md) | create | Creates a custom assessment in Testlify from scratch. |
| [Get Assessment](actions/get-assessment.md) | read | Retrieves a specific assessment from Testlify by ID. |
| [List Assessments](actions/list-assessments.md) | read | Retrieves assessments from Testlify with optional filters and pagination. |
| [List Candidate Assessments](actions/list-candidate-assessments.md) | read | Retrieves assessments associated with a specific Testlify candidate. |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [List Assessment Candidates](actions/list-assessment-candidates.md) | read | Retrieves candidates for a specific Testlify assessment. |
| [List Candidates](actions/list-candidates.md) | read | Retrieves candidates from Testlify with optional filters and pagination. |

### Candidate Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Candidates](actions/invite-candidates.md) | create | Creates candidate invitations in Testlify for an assessment. |

### Candidate Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Candidate Result](actions/get-candidate-result.md) | read | Retrieves a candidate's assessment result from Testlify. |

### Coding Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Coding Languages](actions/list-coding-languages.md) | read | Retrieves available coding languages from Testlify. |

### Industry Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Industry Types](actions/list-industry-types.md) | read | Retrieves available industry types from Testlify. |

### Job Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Roles](actions/list-job-roles.md) | read | Retrieves job roles from the Testlify workspace. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Get Question](actions/get-question.md) | read | Retrieves a specific question from Testlify by ID. |
| [List Questions](actions/list-questions.md) | read | Retrieves Testlify questions with optional filters and pagination. |

### Test Library

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Libraries](actions/list-test-libraries.md) | read | Retrieves Testlify test libraries with optional filters and pagination. |

### Test Library Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Library Types](actions/list-test-library-types.md) | read | Retrieves available test library types from Testlify. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook subscription in Testlify. |

### Workspace User

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Workspace Users](actions/invite-workspace-users.md) | create | Creates workspace user invitations in Testlify. |
| [List Workspace Users](actions/list-workspace-users.md) | read | Retrieves workspace users from Testlify with optional filters and pagination. |

